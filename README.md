# distributed-email-archiving

This project archives email newsletters by storing each raw `.eml` message together with a browsable HTML copy.
It also captures the images, files and web pages that each newsletter embeds or links to, so the copy still works after the originals disappear.

Mail is received by Cloudflare Email Routing and stored in a Cloudflare R2 bucket.
A separate service called `dea-capture` then captures everything that each newsletter depends on.
An admin dashboard, a small API and a browser extension are used to manage the archive.

## The repository is split into three directories

Each directory holds one part of the system, and two of them have their own README with more detail.

| Directory                           | Contents                                                                                                   |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `cloudflare/`                       | The ingest Worker, the admin dashboard, the subscription API, the Terraform files and the admin scripts     |
| [`processor/`](processor/README.md) | `dea-capture`, the Python service that stores embeds, follows links and captures pages, files and media     |
| [`extension/`](extension/README.md) | The browser extension for Chrome and Firefox                                                                |

This README covers `cloudflare/` in full and gives a short overview of the other two directories.

## Mail is received, stored and captured today, but publishing is not built yet

The following parts are built and in use:

- Cloudflare Email Routing passes mail to the **ingest Worker**, which stores it in R2 storage that Terraform creates.
- The **admin dashboard**, the admin scripts and the **subscription API** are served by the same Worker.
- The **browser extension** works in Chrome and Firefox. Mozilla has signed the Firefox version as an unlisted add-on, but the Chrome version has not been submitted to the Chrome Web Store yet.
- The **`dea-capture` processor** stores embeds, resolves links, and captures direct files, pages, media and social media posts. It retries failed captures and falls back to the Wayback Machine.

The following parts are planned but are not in this repository:

- A **self-hosted SMTP server** would receive mail as an alternative to Cloudflare.
- A **publishing step** would copy sanitized messages to the public bucket `newsletter-archive-public` after an embargo period. Terraform already creates this bucket, but nothing writes to it yet.
- A **static website** would display the published messages.

## Each message moves from Cloudflare to R2 and then through the processor

The diagram shows the parts that are built today.

```
sender ──► Cloudflare Email Routing ──► ingest Worker ──► R2: incoming/archive/
                                         │    │            R2: incoming/quarantine/
                                         │    └──────────► backup mailbox
                                         │
browser extension ──► subscription API ──┤  same Worker, separate hostnames
admin ──► Cloudflare Access ──► dashboard ┘

R2: incoming/archive/ ──► dea-capture ──► R2: embeds, HTML views, captured pages and media
                              └─────────► R2: dashboard/summary.json, every 5 minutes

R2 ──► mirror.sh ──► second S3-compatible store, such as a NAS
```

A message goes through these steps:

1. A sender mails an address such as `john.smith+ramen_weekly@mail.example.org`.
2. Cloudflare Email Routing passes every message for the zone to the ingest Worker.
3. The Worker checks the recipient address against its list of users and tags. It then rejects the message or stores it in `incoming/archive/` or `incoming/quarantine/`.
4. The Worker forwards a copy of each stored message to a backup mailbox.
5. The processor picks up each new message in `incoming/archive/`. It stores the embedded images, renders a sanitized HTML view and queues each linked page for capture.
6. Every 5 minutes, the processor writes a summary file that the admin dashboard displays.

## The recipient address decides whether a message is archived

Mail is received at a dedicated subdomain such as `mail.example.org`.
Each address names a user and, optionally, a tag that stands for one newsletter subscription.

| Address                                     | Result                                                             |
| ------------------------------------------- | ------------------------------------------------------------------ |
| `john.smith+ramen_weekly@mail.example.org`  | Archived if the tag is approved, quarantined if the tag is pending |
| `john.smith__ramen_weekly@mail.example.org` | Same as above, for sign-up forms that reject the `+` character     |
| `john.smith@mail.example.org`               | Quarantined                                                        |
| An unknown tag                              | Rejected in `strict` mode, quarantined in `quarantine` mode        |
| A blocked tag                               | Rejected                                                           |
| An unregistered or disabled user            | Rejected and never stored                                          |
| Any other domain in the zone                | Rejected, unless the address is listed in `email_forwards`         |

When a tag has a sender domain, mail from any other envelope sender domain is quarantined.
The mode is set by `POLICY_MODE` in `wrangler.toml`, and the admin dashboard can override it.

The Worker rejects any message that is larger than `MAX_RAW_BYTES`.
When a daily cap is reached, the Worker defers new messages with a temporary failure, so the sender tries again later.

Accepted mail is written to the `newsletter-archive` R2 bucket under `incoming/archive/` or `incoming/quarantine/`.
A copy of each accepted message is forwarded to the backup mailbox.
If that forward fails, the message is still archived, and the failure is written to the Worker's log.

## Set up an archive in six steps

The steps below create the Cloudflare resources, deploy the Worker and start the processor.
The admin dashboard and the subscription API are optional, and their setup is described in their own sections.

### 1. Install the tools that setup needs

You need the following accounts and tools:

- You need a **Cloudflare account** that holds your domain. This domain is called the *apex domain*, such as `example.org`.
- You need **Terraform 1.6** or newer.
- You need **Node.js 22** to run `wrangler`. Do not use Bun, because `wrangler dev` returns an error 503 for every request when it runs under Bun.
- You need a **container host** for the processor. Each capture that runs in parallel needs about 2 CPUs, 2 GiB of memory and 3 GiB of free disk space.
- You need **rclone** only if you want to copy the bucket elsewhere with `mirror.sh`.
- You need **uv** and **Python 3.11** or newer only if you want to run the processor's tests.

### 2. Prepare Email Routing in the Cloudflare dashboard

The pinned version of the Terraform provider cannot manage these settings, so they must be made by hand:

1. Enable Email Routing for the apex domain.
2. In the Email Routing settings, add the subdomain that will receive mail, such as `mail.example.org`.
3. Enable subaddressing for that subdomain, so that addresses that contain `+tag` are delivered.
4. Copy your account ID and the zone ID of the apex domain. Both IDs are 32-character hex strings, and both appear on the domain's Overview page.
5. Create an API token that Terraform and `wrangler` can use.

### 3. Create the Cloudflare resources with Terraform

Set `CLOUDFLARE_API_TOKEN` to your API token, and then run these commands:

```sh
cd cloudflare
terraform init
terraform apply -var account_id=<your-account-id> \
  -var zone_id=<the-zone-id-of-the-apex-domain> \
  -var email_domain=mail.example.org \
  -var backup_mailbox=newsletter-backup@your-provider.example
```

Instead of passing `-var` flags each time, you can put the same values in `cloudflare/terraform.tfvars`.
Terraform reads that file automatically, and Git ignores it.

To forward other addresses in the zone to a person instead of to the Worker, add a map of addresses:

```sh
-var 'email_forwards={"me@example.org"="me@personal.example"}'
```

Cloudflare sends a verification email to the backup mailbox and to each forward destination.
Click each verification link, and then run `terraform apply` again.
Finally, run `terraform output kv_namespace_ids` to get the IDs that the next step needs.

Quarantined mail stays in R2 until someone deletes it.
To delete quarantined messages automatically after 30 days, add a lifecycle rule from `cloudflare/`:

```sh
npx wrangler r2 bucket lifecycle add newsletter-archive \
  --name expire-quarantine --prefix incoming/quarantine/ --expire-days 30
```

Terraform cannot create this rule, because the pinned provider version does not support R2 lifecycle rules.
With this rule in place, promote any quarantined message that you want to keep before 30 days pass.

### 4. Deploy the ingest Worker

Create your local configuration file, which Git ignores:

```sh
cd cloudflare
cp wrangler.toml.example wrangler.toml
```

Paste the KV namespace IDs from `terraform output kv_namespace_ids` into `wrangler.toml`.
Then set `BACKUP_MAILBOX` to the backup mailbox and `ARCHIVE_DOMAIN` to the receiving subdomain.
Finally, install the dependencies, run the tests and deploy the Worker:

```sh
npm ci && npm test && npm run deploy
```

### 5. Add a user and approve a tag

Users and tags can be added from the [admin dashboard](#the-admin-dashboard-manages-users-subscriptions-and-captures).
They can also be added with the scripts in `cloudflare/`:

```sh
./userctl.sh add john.smith
./tagctl.sh approve john.smith ramen_weekly mail.ramenweekly.example
```

The optional last argument of `tagctl.sh approve` is the sender domain.
Mail for this tag from any other sender domain is quarantined.

### 6. Run the processor

The processor runs as a long-lived container.
GitHub Actions publishes the image `ghcr.io/<owner>/dea-capture` on every push to `main` that changes `processor/`.

The container needs an R2 API token with read and write access to the `newsletter-archive` bucket.
Pass the token's credentials and the R2 endpoint as environment variables:

| Variable                | Value                                         |
| ----------------------- | --------------------------------------------- |
| `AWS_ACCESS_KEY_ID`     | The access key ID of the R2 API token         |
| `AWS_SECRET_ACCESS_KEY` | The secret access key of the R2 API token     |
| `AWS_ENDPOINT_URL`      | `https://<account-id>.r2.cloudflarestorage.com` |

The service configuration in `processor/deploy/service.yaml` uses the bucket name `newsletter-archive`.
If your bucket has a different name, edit that file and rebuild the image.

Each page capture uses about 2 CPUs and 2 GiB of memory.
Media and social media captures can use up to 3 GiB of disk space in `/tmp`.
Use `dea-capture healthcheck` as the container's liveness probe, because a crashed poller does not stop the process.
The [processor's README](processor/README.md) describes the service, its safety checks and its schedule in detail.

## Back up the files that exist only on your computer

Git ignores the following files, because they contain account IDs and private addresses.
As a result, the copy on the computer that you deploy from is the only copy:

| File                                                          | Why you need it                                                                                     |
| ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `cloudflare/terraform.tfstate` and `terraform.tfstate.backup` | Terraform needs this record to change or delete the live resources. Without it, each resource must be imported again. |
| `cloudflare/terraform.tfvars`                                 | It holds your account ID, zone ID, domain and mailbox addresses.                                     |
| `cloudflare/wrangler.toml`                                    | It holds the KV namespace IDs, routes, addresses and Access settings that the Worker is deployed with. |
| `extension/web-ext-artifacts/*.xpi`                           | These are the signed Firefox add-ons. Mozilla does not sign the same version number twice, so a lost file means releasing a new version. |

Keep copies of these files in an encrypted backup, and never commit them.
Terraform can also store its state in an R2 bucket through its `s3` backend, which removes the need to back up the state file.

## The admin dashboard manages users, subscriptions and captures

The ingest Worker also serves an admin dashboard from `cloudflare/src/admin/`.
The dashboard has the following pages:

- The **Users** page lists users and lets you add, disable or enable them.
- The **Subscriptions** page lets you approve, mark as pending, block or publish tags. It also sets each tag's name, description, sender domain, sign-up link, private note and capture size limit.
- The **Settings** page overrides `POLICY_MODE`, the size limit and the daily caps without a new deploy. These values are stored in the `SETTINGS` KV namespace, and a blank value falls back to `wrangler.toml`.
- The **Quarantine** page shows the 50 most recent quarantined messages. Each message can be viewed as plain-text source, downloaded or promoted to the archive.
- The **Captures** page shows which embedded files and links the processor stored for each message. Its **Retry now** button retries every failed or retrying URL of one kind, or every link of one message.
- The **Messages** page shows each archived message as the processor rendered it, with its headers, MIME parts and storage size. Embedded images come from the stored copies, and links point to their final destinations instead of through trackers.
- The **Storage** page shows how much the bucket holds, by area and by kind of capture. It also lists the 100 largest files, and the processor recounts these figures every hour.
- The **Overview** page shows totals, capture progress, storage by area and today's usage against the daily caps.

A retry request from the Captures page is written to `captures/retry/` in R2, and the processor carries it out within 5 minutes.
Each archived message is displayed in a sandboxed frame. The frame's content security policy blocks all scripts and all content from other origins.

The Overview and Captures pages read `dashboard/summary.json`, which the processor rebuilds every 5 minutes.
Each of these pages shows how old that file is.
The Worker does not list the bucket for these pages, because listing thousands of objects would exceed the CPU limit of the Workers Free plan.
Until the summary file exists, the Worker lists the bucket directly.

[Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/applications/) protects the dashboard, and the Worker also verifies the Access token on every request.
The Worker rejects every dashboard request until `ACCESS_TEAM_DOMAIN` and `ACCESS_AUD` are set.

To set up the dashboard, follow these steps:

1. In the Cloudflare dashboard, open **Zero Trust** once to create your team domain, such as `myteam.cloudflareaccess.com`. Then enable a login method. The one-time PIN by email works well.
2. Create the Access application with Terraform. Add these variables to the ones from setup step 3, and then read the application's audience tag:
   ```sh
   terraform apply ... -var admin_hostname=admin.example.org \
     -var 'admin_emails=["you@example.org"]'
   terraform output access_aud
   ```
3. Edit `wrangler.toml` in three places:
   - Add the `SETTINGS` namespace ID from `terraform output kv_namespace_ids`.
   - Uncomment `routes`, and set it to the same hostname.
   - Set `ACCESS_TEAM_DOMAIN` and `ACCESS_AUD`. You can also set `ADMIN_EMAILS`.
4. Run `npm run deploy`, and then open `https://admin.example.org`.

### The subscription API lets users manage their own subscriptions

The same Worker can serve a small JSON API from `cloudflare/src/api/`.
The browser extension uses this API to add and edit a user's own subscriptions.

The API runs on its own hostname without an Access application.
The Worker uses only one handler for each hostname, so the dashboard can never be reached through the API's hostname.

Each request needs the header `Authorization: Bearer <token>`.
Tokens are created and revoked on each user's page in the dashboard, and each token is shown only once.
The `TOKENS` KV namespace stores only a SHA-256 hash of each token.
All of a user's tokens stop working when the user is disabled.

The API has these endpoints:

- `GET /v1/me` returns the token's user, the archive domain and the user's limits.
- `GET /v1/subscriptions` returns the user's own subscriptions and their addresses, without the admin's notes.
- `POST /v1/subscriptions` adds a subscription from `name`, `description`, `signup_url`, `user_note` and an optional `tag`. Without a `tag`, one is made from the name or the sign-up site, and an existing tag is never overwritten.
- `GET /v1/subscriptions/<tag>` returns one subscription.
- `PATCH /v1/subscriptions/<tag>` changes only the fields that are sent. An empty string or `null` clears a field. If `if_updated_at` does not match the stored copy, the edit is rejected with status 409.
- `GET /v1/subscriptions/lookup?url=` returns the user's subscriptions for a sign-up page or its site. Under `others`, it also lists other users' matching subscriptions, so that a newsletter is not added twice. Each entry shows only the newsletter's name, its status and whether the page or only the site matched.

Users cannot set the status, sender domain, capture limit, publish flag or the admin's note, and an attempt returns status 403.
New subscriptions get the status from the `api_new_tag_status` setting.
This setting is `approved` by default, so that the newsletter's confirmation email gets through.
Each user may add `api_tags_per_day` subscriptions per day and keep `api_tags_max` in total, which default to 10 and 200.
Request and response bodies are JSON with `content-type: application/json`, and errors have the form `{"error", "message"}`.

To enable the API, edit `wrangler.toml` in three places:

- Add the `TOKENS` namespace ID from `terraform output kv_namespace_ids`.
- Add a second custom-domain route, such as `mail-api.example.org`.
- Set `API_HOSTNAME` to that hostname.

To limit the request rate, add `-var api_rate_limit=30` to `terraform apply`.
This creates the Cloudflare rate-limiting rule in `ratelimit.tf`.
The rule blocks an IP address for 10 seconds after it makes more than 30 requests to `/v1/*` within 10 seconds.
The Free plan allows one such rule, and the rule matches only on the path.
As a result, the rule applies to `/v1/` on every hostname in the zone.

The dashboard lists the newest subscriptions from the API under **Subscriptions**, in the section **Added through the API, last 7 days**.
The Overview page links to that section whenever it has entries.

## The browser extension adds newsletters from their sign-up pages

The extension in `extension/` uses the subscription API.
On a newsletter's sign-up page, it adds the newsletter to the archive and types the archive address into the sign-up form.
It also warns the user when someone else has already added a newsletter from the same page or site.
It works in Chrome 121 or newer and in Firefox 140 or newer.

To install the extension, follow these steps:

1. Ask the archive's admin to create a token on your user page in the dashboard. Copy the token right away, because it is shown only once.
2. Install the extension in your browser:
   - In Firefox, get the signed `.xpi` file from the archive's admin. Open `about:addons`, click the gear icon, and choose **Install Add-on From File**.
   - In Chrome, build the extension and load `extension/dist/chrome/` as an unpacked extension from `chrome://extensions` with Developer mode turned on. This step is needed until the Chrome Web Store listing is published.
3. Open the extension's options, and enter the token. If the API address was not built into the extension, enter it as well. Then click **Save and check**.

Unlisted Firefox add-ons do not update automatically.
Each new version must be installed from its `.xpi` file in the same way.
The steps for building, signing and publishing the extension are in [`extension/README.md`](extension/README.md).

## The scripts in `cloudflare/` manage users and tags from the command line

Run these scripts from `cloudflare/`, because `wrangler` reads `wrangler.toml` from the current directory.

| Script           | Purpose                                                                                  |
| ---------------- | ---------------------------------------------------------------------------------------- |
| `userctl.sh`     | Adds or disables users                                                                   |
| `tagctl.sh`      | Approves, publishes, blocks or shows tags                                                |
| `export-tags.sh` | Writes the `TAGS` namespace as JSON, for example with `./export-tags.sh > tags.json`     |
| `mirror.sh`      | Copies one S3 store to another with rclone and verifies the copy, for example from R2 to a NAS |

## Run each part's checks before you commit a change

The Worker's checks run from `cloudflare/`:

```sh
npm ci
npm test
bash test/policy-cli.test.sh
npm run typecheck
terraform fmt -check && terraform init -backend=false && terraform validate
```

The extension's checks run from `extension/`:

```sh
npm ci
npm run typecheck && npm test
npm run package
npm run lint:firefox
```

The processor's checks run from `processor/`:

```sh
uv run pytest
uv run ruff check . && uv run ruff format --check .
uv run mypy src tests
uv run --extra service courier validate deploy/service.yaml
```

To work on the dashboard locally, run `npm run dev:admin` in `cloudflare/`.
This command serves the dashboard at `http://localhost:8787` with simulated KV and R2 storage.
It skips authentication only for requests from localhost.

GitHub Actions runs the same checks for each directory that a push changes.
GitHub Actions does not check the Terraform files, so run the Terraform commands by hand after you change them.

## Page captures, daily caps and the Chrome listing have known gaps

The archive has these known limitations:

- The processor does not fully **verify TLS certificates** for captured pages. The browser that loads each page runs without certificate checks behind the processor's proxy, and the proxy checks each certificate on a separate connection. As a result, an attacker on the network path between the processor and a website could change a captured page. No credentials are sent during captures. The [processor's README](processor/README.md) describes this risk in detail.
- The **daily caps** are approximate, because Cloudflare KV is eventually consistent. A sudden burst of mail can go slightly over a cap.
- The **Chrome version** of the extension has not been submitted to the Chrome Web Store yet.

## The code is licensed under Apache 2.0

The full license text is in [`LICENSE`](LICENSE).

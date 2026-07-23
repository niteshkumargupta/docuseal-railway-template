# Deploy and Host DocuSeal on Railway — Open-Source DocuSign Alternative

Deploy [DocuSeal](https://github.com/docusealco/docuseal) — the open-source document signing platform (a self-hosted alternative to DocuSign, PandaDoc, and Adobe Sign) — on [Railway](https://railway.com) in one click. This template ships a **pinned, production-grade** stack:

- **DocuSeal `3.1.5`** (pinned image, released 2026-07-20 — no surprise `latest` upgrades)
- **PostgreSQL 17** (`ghcr.io/railwayapp-templates/postgres-ssl:17`) instead of the default SQLite — safe for concurrent use and real backups
- **Persistent volume** mounted at DocuSeal's document storage path (`/data/docuseal`) so uploaded PDFs and **signed documents survive redeploys**
- **Private networking** — Postgres is not exposed to the public internet
- **Auto-generated secrets** — `SECRET_KEY_BASE` and the database password are generated per-deploy by Railway
- **Healthcheck** on DocuSeal's built-in `GET /up` endpoint for zero-downtime deploys

## What is DocuSeal?

DocuSeal lets you create PDF forms with fillable fields (signatures, initials, dates, text, checkboxes, and more), send them to recipients for legally-binding e-signature, and collect completed, audit-trailed documents. It includes a WYSIWYG form builder, multi-submitter workflows, email notifications, a REST API, embeddable signing forms, and webhooks. AGPL-licensed, ~10k+ GitHub stars.

## Quickstart: Deploy → Admin → First Signature (about 5 minutes)

1. **Deploy the template.** Click *Deploy on Railway*. Railway provisions two services — `docuseal` and `Postgres` — generates secrets, attaches volumes, and boots the stack. Wait for the `docuseal` service to report **Active** (the healthcheck on `/up` passes once Rails has migrated the database).
2. **Create your admin account.** Open the public URL of the `docuseal` service (shown on the service card, e.g. `https://docuseal-production-xxxx.up.railway.app`). On first visit DocuSeal shows a one-time **setup screen** — enter your name, email, and a strong password. This creates the owner/admin account. Open registration is **disabled** in self-hosted mode (`MULTITENANT` is unset/false), so only users you invite can sign in.
3. **Configure SMTP (recommended before sending).** Without SMTP, DocuSeal cannot email signing invitations — you can still copy signing links manually. Set the `SMTP_*` variables (see [SMTP setup](#smtp-setup) below) on the `docuseal` service and redeploy.
4. **Upload a PDF.** Click **New Template** (or drag-and-drop a PDF/DOCX*). DocuSeal renders the pages in the builder. (*DOCX/HTML conversion requires an optional Gotenberg service via `GOTENBERG_URL`; plain PDFs work out of the box.)
5. **Add fields.** Drag Signature, Date, Text, Initials, Checkbox, etc. onto the page. Assign each field to a submitter role (First Party, Second Party, …) if multiple people sign.
6. **Send for signature.** Click **Send**, enter recipient email(s) (or use **Sign it Yourself** / copy a share link). Recipients get an email link, fill and sign in the browser — no account required — and everyone receives the completed, sealed PDF with an audit log.

## Architecture

| Service | Image | Exposure | Volume |
|---|---|---|---|
| `docuseal` | `docuseal/docuseal:3.1.5` | Public HTTPS (port 3000) | `/data/docuseal` — uploaded + signed documents, generated signing certificates |
| `Postgres` | `ghcr.io/railwayapp-templates/postgres-ssl:17` | **Private only** (IPv6 internal networking, `postgres.railway.internal`) | `/var/lib/postgresql/data` — database |

DocuSeal reaches Postgres via `${{ Postgres.DATABASE_URL }}` over Railway's private network; no database port is exposed publicly.

## Environment Variables

All variables verified against the official docs: [Configuring with environment variables](https://www.docuseal.com/docs/configuring-docuseal-via-environment-variables) and the [DocuSeal source](https://github.com/docusealco/docuseal).

### Set by the template (don't change unless you know why)

| Variable | Value in template | Purpose |
|---|---|---|
| `DATABASE_URL` | `${{ Postgres.DATABASE_URL }}` | Postgres connection string (private network). Using Postgres instead of the default SQLite file makes the DB independently backupable and volume-corruption-safe. |
| `SECRET_KEY_BASE` | `${{ secret(64) }}` | Rails secret for session cookies, encrypted credentials, and token signing. Must be long and random (Rails convention is 128 hex chars; a 64-char random secret provides ample entropy). **Changing it invalidates all sessions.** |
| `HOST` | `${{ RAILWAY_PUBLIC_DOMAIN }}` | The domain DocuSeal uses to build absolute URLs in signing-invitation emails and the app. Update this if you attach a custom domain. |
| `FORCE_SSL` | `true` | Redirects HTTP→HTTPS and marks cookies Secure. Railway terminates TLS at the edge and sets `X-Forwarded-Proto`, so this is safe to enable. |

### Optional — email (strongly recommended)

| Variable | Example | Purpose |
|---|---|---|
| `SMTP_ADDRESS` | `smtp.resend.com` | SMTP server hostname |
| `SMTP_PORT` | `587` | SMTP port (587 STARTTLS typical; Railway blocks outbound port 25) |
| `SMTP_USERNAME` | `resend` | SMTP auth username |
| `SMTP_PASSWORD` | *(your API key/app password)* | SMTP auth password — **your credential, never bundled in the template** |
| `SMTP_FROM` | `sign@yourdomain.com` | From address on invitation/completion emails (must be a verified sender for most providers) |
| `SMTP_DOMAIN` | `yourdomain.com` | HELO domain |
| `SMTP_AUTHENTICATION` | `plain` | `plain` or `login` |
| `SMTP_ENABLE_STARTTLS` | *(default on)* | Set `false` only for servers without STARTTLS |
| `SMTP_SSL_VERIFY` | *(default on)* | Set `false` only for self-signed SMTP certs (not recommended) |

### Optional — advanced

| Variable | Purpose |
|---|---|
| `MULTITENANT` | `true` enables open multi-tenant signup (cloud-style). **Leave unset** for a private, invite-only instance — this is the secure default. |
| `WEB_CONCURRENCY` | Puma worker processes (default `1`). Raise with more RAM. |
| `GOTENBERG_URL` | URL of an optional [Gotenberg](https://gotenberg.dev) service for DOCX/HTML→PDF conversion |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` / `AWS_REGION` / `S3_ATTACHMENTS_BUCKET` / `S3_ENDPOINT` | Store documents in S3-compatible storage instead of the volume |
| `TIMESERVER_URL` | RFC 3161 timestamp server for PDF signature timestamps |
| `SESSION_REMEMBER_DAYS` | Session lifetime (default 730 days — consider lowering, see SECURITY.md) |

## SMTP Setup

DocuSeal sends signing invitations, reminders, and completion emails via SMTP. Pick a provider, set the variables on the `docuseal` service, redeploy, then use **Settings → Email → Send test email** in DocuSeal to verify.

| Provider | `SMTP_ADDRESS` | `SMTP_PORT` | `SMTP_USERNAME` | `SMTP_PASSWORD` | Notes |
|---|---|---|---|---|---|
| Resend | `smtp.resend.com` | `587` | `resend` | Resend API key | Verify your domain in Resend first |
| Postmark | `smtp.postmarkapp.com` | `587` | Server API token | Server API token | Same token for both fields |
| SendGrid | `smtp.sendgrid.net` | `587` | `apikey` (literal) | SendGrid API key | Username is literally `apikey` |
| Mailgun | `smtp.mailgun.org` | `587` | `postmaster@mg.yourdomain.com` | SMTP password | Use your sending domain |
| Amazon SES | `email-smtp.<region>.amazonaws.com` | `587` | SES SMTP username | SES SMTP password | SMTP creds ≠ IAM keys; leave sandbox first |
| Gmail / Workspace | `smtp.gmail.com` | `587` | full Gmail address | 16-char **App Password** | Requires 2FA + App Password; low limits — testing only |
| Brevo (Sendinblue) | `smtp-relay.brevo.com` | `587` | login email | SMTP key | |

Always set `SMTP_FROM` to a sender address your provider has verified, and `SMTP_DOMAIN` to its domain. Port 465 (implicit TLS) also works with most providers if 587 is unavailable.

## FAQ

**Is DocuSeal free to self-host?**
Yes — the core is AGPL-3.0 and fully functional (unlimited templates, submissions, users). Optional Pro features (white-labeling, advanced embedding controls, etc.) require a paid plan from DocuSeal.

**Does it have an API?**
Yes. REST API at `https://<your-domain>/api` — create submissions from templates, list/download signed documents, manage templates programmatically. Get your API token from **Settings → API**. Docs: https://www.docuseal.com/docs/api

**Can I embed signing into my own app?**
Yes — official embedding components for the form builder and signing form via `@docuseal/react`, `@docuseal/vue`, and plain JS web components, pointed at your self-hosted instance. Docs: https://www.docuseal.com/docs/embedded

**Does it support webhooks?**
Yes — configure endpoints in **Settings → Webhooks** to receive `form.completed`, `submission.created`, and related events with the submission payload (including signed-document URLs). Verify events server-side before trusting them.

**Where are my signed documents stored?**
On the Railway volume at `/data/docuseal` (DocuSeal's `WORKDIR`, per the official Dockerfile/compose). They persist across deploys. **Back this volume up** — see SECURITY.md. For off-box durability, switch to S3 via the `S3_*` variables.

**Are the signatures legally binding?**
DocuSeal produces standard electronic signatures with a per-document audit trail and PDF signature certificates — generally the "basic electronic signature" level under eIDAS (EU) and satisfying ESIGN/UETA (US) for most business documents. It is not a Qualified Electronic Signature (QES) provider. See the disclaimer in SECURITY.md; consult a lawyer for regulated use cases.

**How do I add more users?**
**Settings → Users → Invite**. Open self-registration stays off unless you set `MULTITENANT=true`.

**Can I use a custom domain?**
Yes — add it under the `docuseal` service → **Settings → Networking → Custom Domain**, point your CNAME at Railway, then update `HOST` to the new domain (so emailed links use it) and redeploy.

**How do I upgrade DocuSeal?**
This template pins `docuseal/docuseal:3.1.5`. To upgrade: check the [releases](https://github.com/docusealco/docuseal/releases), back up the volume and database, change the image tag, redeploy — Rails migrations run automatically on boot.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Deploy stuck / healthcheck failing | DB not ready or wrong `DATABASE_URL` | Confirm `Postgres` is Active and `DATABASE_URL` = `${{ Postgres.DATABASE_URL }}`; check deploy logs for `PG::ConnectionBad`. Increase healthcheck timeout to 300s — first boot runs migrations. |
| No invitation emails | SMTP unset or rejected | Check deploy logs for `Net::SMTP` errors; verify `SMTP_FROM` is a verified sender; use port 587 (Railway blocks port 25). Test via Settings → Email. |
| Emailed links point to wrong/old domain | `HOST` mismatch | Set `HOST` to your current public/custom domain and redeploy. |
| Documents disappeared after redeploy | Volume not mounted at `/data/docuseal` | Verify the volume mount path on the `docuseal` service is exactly `/data/docuseal`. |
| Redirect loop on HTTP | Proxy header mismatch | Keep `FORCE_SSL=true` and access via the HTTPS Railway domain, not a bare-HTTP proxy in front. |
| `422 Unprocessable Entity` on login after config change | `SECRET_KEY_BASE` rotated | Sessions/cookies invalidated — clear cookies and sign in again. Don't rotate this casually. |
| DOCX upload fails | No Gotenberg | Upload PDFs, or deploy Gotenberg and set `GOTENBERG_URL`. |
| Out-of-memory crashes | Large PDFs / concurrency | Increase service memory; keep `WEB_CONCURRENCY=1` on small plans. |

## Why DocuSeal on Railway (vs. this template's alternatives)

Compared to generic one-service DocuSeal deploys: this template **pins the image version**, uses **Postgres instead of SQLite**, keeps the database **off the public internet**, mounts the **correct documented storage path**, generates **strong secrets automatically**, and documents **SMTP, backups, hardening, and legal considerations** (see `SECURITY.md`).

---
*Sources verified July 2026: [env vars docs](https://www.docuseal.com/docs/configuring-docuseal-via-environment-variables) · [official docker-compose.yml](https://github.com/docusealco/docuseal/blob/master/docker-compose.yml) · [Dockerfile (`WORKDIR /data/docuseal`, `EXPOSE 3000`)](https://github.com/docusealco/docuseal/blob/master/Dockerfile) · [routes (`GET /up` health endpoint)](https://github.com/docusealco/docuseal/blob/master/config/routes.rb) · [Docker Hub tags](https://hub.docker.com/r/docuseal/docuseal/tags)*

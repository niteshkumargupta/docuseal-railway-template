# SECURITY.md — DocuSeal on Railway

Security posture, hardening guidance, and legal notes for this template. Audience: the person operating the deployed instance.

## 1. Template security posture (what's already done)

| Control | Implementation |
|---|---|
| Secrets | `SECRET_KEY_BASE` = `${{ secret(64) }}`, Postgres password = `${{ secret(32) }}` — generated per-deployment by Railway, never shared between deploys, never committed anywhere. |
| Database exposure | Postgres has **no public domain and no TCP proxy**; reachable only via Railway private networking (IPv6, `postgres.railway.internal`). |
| Transport | `FORCE_SSL=true` — HTTP redirects to HTTPS, cookies marked Secure. TLS terminates at Railway's edge. |
| Registration | `MULTITENANT` unset → **no open signup**. The first visitor creates the admin via the one-time `/setup` screen; all other users must be invited. |
| Supply chain | Image pinned to `docuseal/docuseal:3.1.5` and `postgres-ssl:17` — no mutable `latest` tag; upgrades are deliberate. |
| SMTP credentials | Never bundled. Deployer supplies their own; stored as Railway service variables. |

## 2. First 10 minutes after deploy (operator checklist)

1. **Open your instance URL immediately and complete `/setup`.** Until the admin account exists, anyone who discovers the fresh URL could claim the instance. Railway domains are random-but-guessable; do not leave a deployed instance un-setup overnight.
2. Use a **strong, unique admin password** (or a password manager) — DocuSeal core uses email+password (Devise).
3. Set up **SMTP** so password resets work for invited users.
4. If you attach a custom domain, update `HOST` and redeploy (emailed signing links embed this value).
5. Optionally lower `SESSION_REMEMBER_DAYS` (default 730) to something like `30`.

## 3. Signed documents live on the volume — treat them as legal records

**What's on the `docuseal` volume (`/data/docuseal`):** original uploaded PDFs, completed/signed PDFs with audit trails, generated attachments, and the instance's **auto-generated PDF-signing certificate**. **What's in Postgres:** users, templates, submitter data, field values, audit-log metadata, API tokens, webhook configs.

Implications:

- **Legal sensitivity.** Signed agreements are evidence. Loss of the volume = loss of the executed documents *and* the signing certificate used to seal them (new certs won't match previously-sealed PDFs' seals). Loss of the DB = loss of audit metadata that supports enforceability.
- **Confidentiality.** Anyone with Railway project access can attach to the service and read documents. Restrict Railway workspace membership; treat project access as document access. Railway encrypts volumes at rest, but access control is your job.
- **Backups (do both):**
  - *Database:* use Railway's Postgres backup features, or run `pg_dump` on a schedule (e.g., a Railway cron service running `pg_dump "$DATABASE_URL" | gzip` to S3). The `PG*` vars on the Postgres service make this trivial.
  - *Documents:* either (a) periodically `tar` `/data/docuseal` from a one-off service/SSH session to external storage, or (b) — **recommended for production** — move document storage to S3-compatible storage via `S3_ATTACHMENTS_BUCKET` + `AWS_*`/`S3_ENDPOINT`, where versioning + lifecycle + replication handle durability.
  - Test a restore before you need one. Define a retention policy consistent with your jurisdiction's document-retention laws.
- **Deletion is your responsibility.** GDPR/CCPA erasure requests may cover submitter data; DocuSeal supports deleting submissions — ensure backups also age out.

## 4. Hardening beyond defaults

- **Keep `MULTITENANT` unset.** Setting it to `true` opens cloud-style self-signup — only do this if you intend to run a public multi-tenant service.
- **Pin upgrades deliberately.** Watch https://github.com/docusealco/docuseal/releases (weekly cadence); apply patch releases promptly — "security hardening" appears regularly in release notes. Back up DB + volume before every bump.
- **API tokens & webhooks.** Tokens (Settings → API) grant full account access — rotate on staff changes; store them like passwords. Webhook receivers must validate payloads and use HTTPS endpoints; treat webhook URLs as semi-secret.
- **2FA:** verify availability on your DocuSeal version/plan (Settings → Profile); if unavailable in core, compensate with strong passwords and tight user list.
- **SMTP:** never set `SMTP_SSL_VERIFY=false` in production; use provider API keys, not personal mailbox passwords.
- **Optional trusted timestamps:** set `TIMESERVER_URL` to an RFC 3161 TSA to strengthen the evidentiary value of signature timestamps.
- **Custom signing certificate:** for stronger organizational binding of PDF seals, DocuSeal Pro supports uploading your own certificate; core uses an auto-generated one (fine for basic e-signatures).
- **Monitoring:** enable Railway deploy/crash notifications; a silently-down signing service means silently-failing contract workflows.

## 5. Legal validity of signatures (informational — not legal advice)

DocuSeal produces **standard/basic electronic signatures** with an appended audit trail (signer email, IP, timestamps) and cryptographically seals the final PDF with the instance certificate.

- **US (ESIGN Act / UETA):** electronic signatures of this kind are generally enforceable for most commercial agreements, given intent to sign and consent to do business electronically. Certain documents (wills, some family-law and court documents, etc.) are excluded by statute.
- **EU (eIDAS):** this corresponds to a **Simple/Basic Electronic Signature (SES)** — legally admissible and cannot be denied effect solely for being electronic, but it is **not** an Advanced (AdES) or Qualified (QES) signature. Transactions that legally require QES (some jurisdictions' employment, real-estate, or notarial acts) need a qualified trust-service provider, which a self-hosted DocuSeal is not.
- Your **audit trail quality depends on your ops**: accurate server time, a stable `HOST`, preserved volume + database, and untampered backups all support enforceability.

**This section is general information, not legal advice. Consult a qualified lawyer for regulated, high-value, or cross-border signing workflows.**

## 6. Reporting vulnerabilities

- DocuSeal application vulnerabilities: report per https://github.com/docusealco/docuseal/blob/master/SECURITY.md (GitHub security advisories / security@docuseal.com).
- Issues with this Railway template's configuration: open an issue on the template repository.

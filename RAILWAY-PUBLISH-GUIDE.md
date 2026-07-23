# Railway Publish Guide — DocuSeal Template

Click-by-click instructions for composing, testing, and publishing this template on Railway. Written for the Railway template composer as of July 2026.

## 0. Pre-flight

- Railway account with a verified profile (required to publish templates and earn kickbacks).
- Facts baked into this guide (all verified — see README sources):
  - Image: `docuseal/docuseal:3.1.5` (exists on Docker Hub, pushed 2026-07-20)
  - App port: `3000` · Healthcheck: `GET /up`
  - Storage path: `/data/docuseal` · DB: any `DATABASE_URL` Postgres

## 1. Create the template

1. Go to **https://railway.com/compose** (or Dashboard → **Templates** → **Create Template**).
2. Name it (working title): `DocuSeal (Postgres, pinned, production-ready)`.

## 2. Add the Postgres service

1. **+ Add Service** → **Docker Image**.
2. Image: `ghcr.io/railwayapp-templates/postgres-ssl:17`
3. Rename the service to exactly **`Postgres`** (cross-references below use this name — if you rename it, update every `${{ Postgres.* }}` reference).
4. **Variables** — paste:

   ```
   PGDATA=/var/lib/postgresql/data/pgdata
   PGDATABASE=${{ POSTGRES_DB }}
   PGHOST=${{ RAILWAY_PRIVATE_DOMAIN }}
   PGPASSWORD=${{ POSTGRES_PASSWORD }}
   PGPORT=5432
   PGUSER=${{ POSTGRES_USER }}
   POSTGRES_DB=docuseal
   POSTGRES_PASSWORD=${{ secret(32) }}
   POSTGRES_USER=postgres
   SSL_CERT_DAYS=820
   DATABASE_URL=postgresql://${{ POSTGRES_USER }}:${{ POSTGRES_PASSWORD }}@${{ RAILWAY_PRIVATE_DOMAIN }}:5432/${{ POSTGRES_DB }}
   ```

5. **Volume**: click the service → **Add Volume** → mount path: `/var/lib/postgresql/data`
6. **Networking**: do **not** add a public domain and do **not** enable TCP proxy. Private-network only.

## 3. Add the DocuSeal service

1. **+ Add Service** → **Docker Image**.
2. Image: `docuseal/docuseal:3.1.5`
3. Rename the service to **`docuseal`**.
4. **Variables** — paste:

   ```
   DATABASE_URL=${{ Postgres.DATABASE_URL }}
   SECRET_KEY_BASE=${{ secret(64) }}
   HOST=${{ RAILWAY_PUBLIC_DOMAIN }}
   FORCE_SSL=true
   ```

   Optional — add these as **empty/optional template variables** so deployers see an SMTP prompt (mark each "optional" in the composer; add the description text so it shows in the deploy panel):

   ```
   SMTP_ADDRESS=
   SMTP_PORT=587
   SMTP_USERNAME=
   SMTP_PASSWORD=
   SMTP_FROM=
   SMTP_DOMAIN=
   ```

   Suggested descriptions (shown to deployers):
   - `SMTP_ADDRESS` — "SMTP server for signing-invitation emails (e.g. smtp.resend.com). Leave blank to configure later."
   - `SMTP_PASSWORD` — "Your SMTP API key / app password. Never shared; stored as a Railway variable."
   - `SMTP_FROM` — "Verified sender address, e.g. sign@yourdomain.com"

5. **Volume**: **Add Volume** → mount path: `/data/docuseal` (this is DocuSeal's `WORKDIR` where uploaded and signed PDFs are written — verified from the official Dockerfile and docker-compose).
6. **Networking**: **Generate Domain** (public HTTPS). When prompted for the target port, use `3000`.
7. **Settings → Deploy**:
   - **Healthcheck Path**: `/up`
   - **Healthcheck Timeout**: `300` seconds (first boot runs DB migrations; give it headroom)
   - **Restart Policy**: On Failure, max 10 retries
   - **Region**: leave to deployer default.
   - (Optional) **Serverless/App Sleep**: leave **off** — sleeping breaks inbound signing links' latency and scheduled reminder emails.

## 4. Test-deploy before publishing (smoke test)

Deploy the template into a scratch workspace and verify every line below. Do not publish until all pass.

- [ ] `Postgres` goes Active; logs show `database system is ready to accept connections`.
- [ ] `docuseal` goes Active; deploy logs show Rails migrations completing, no `PG::ConnectionBad`, and healthcheck `/up` returns 200.
- [ ] Open the public URL → DocuSeal **setup screen** appears (name/email/password) — confirms fresh DB.
- [ ] Create admin → land on dashboard. Log out, confirm there is **no public "sign up" link** (invite-only, `MULTITENANT` unset).
- [ ] Upload a small PDF → builder renders pages → add a Signature + Date field → **Sign it Yourself** → draw signature → download completed PDF; confirm the audit-trail page is appended.
- [ ] **Redeploy the `docuseal` service** → log back in → the template and signed document are still there (volume persistence proof).
- [ ] If you set SMTP vars: Settings → send a test email → arrives, links use the Railway domain (`HOST` correct).
- [ ] Check `Postgres` service has **no public domain / TCP proxy**.
- [ ] Delete the scratch project when done.

## 5. Publish metadata (paste-ready)

- **Name**: `DocuSeal — Document Signing (Postgres, Pinned)`
- **Category**: `Business` (or `Starters` if unavailable)
- **Tags/keywords**: `docuseal`, `esignature`, `docusign alternative`, `document signing`, `pdf`, `postgres`, `self-hosted`
- **Short description** (≤ ~140 chars):
  > Open-source DocuSign alternative. Pinned DocuSeal 3.1.5 + Postgres 17, persistent document storage, healthchecks, invite-only by default.
- **Overview / long description**: paste the top half of `README.md` (through the env-vars table). Railway renders Markdown.
- **Icon**: use DocuSeal's logo per their brand assets (https://github.com/docusealco/docuseal — confirm license permits; AGPL project, logo use in a deploy template is customary but attribute anyway).
- **Demo/docs link**: your repo hosting this template package, or https://www.docuseal.com/docs
- **README on template page**: include the SMTP table and troubleshooting — deployers churn without email setup.

## 6. Kickback checklist (earn 15–25% of usage)

- [ ] Publish from a verified Railway account and complete the payout/kickback details in **Account → Templates**.
- [ ] Confirm the template appears on your public creator profile.
- [ ] Differentiators to state in the listing (the ~980-deploy incumbent template lacks these): pinned version, Postgres instead of SQLite, private-only DB, documented volume path + backups, SMTP wizard variables, SECURITY.md hardening notes.
- [ ] After publish, deploy your **own published template** once end-to-end (catches metadata/variable typos the composer preview misses).
- [ ] Watch the template's deploy count + failed-deploy rate in the creator dashboard for the first week; a failing healthcheck default is the #1 cause of silent churn.

## 7. Post-publish maintenance

- Weekly: check https://github.com/docusealco/docuseal/releases and Docker Hub; DocuSeal ships weekly patch releases. Bump the pinned tag after testing (edit template → change image tag → save; existing deployments are unaffected until users update).
- On DocuSeal security advisories: bump immediately and note it in the template changelog.
- Keep `postgres-ssl:17` until DocuSeal documents Postgres 18 support in their compose file (their compose currently uses `postgres:18`; 17 is chosen here to match Railway's maintained template image — revisit if `postgres-ssl:18` is published).

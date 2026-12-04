# Quill

Multi-tenant chat backend. Replaces TalkJS for urbancare; designed to be reused by future apps.

See `CLAUDE.md` for the full spec — what it is, why it exists, auth model, data model, API surface, integration shape.

## Quick start

```bash
npm ci
cp .env.example .env       # MONGO_URI, QUILL_DB_NAME, QUILL_MASTER_KEY, QUILL_ADMIN_TOKEN
npm run start:dev
```

Never point a local Quill at the production database. Operations, environments and deploy:
`../CLAUDE.md`.

Quill boots on `:8086` by default. Liveness at `GET /health`; the deploy's health check polls `GET /swagger`.

## Deploy

Since 2026-12-04 GitHub Actions builds Quill and ships it to the urbancare VM
(`.github/workflows/deploy.yml`):

| Push | Deploys to |
|---|---|
| `dev` | dev: unit `quill-dev`, `:8087`, `https://quill-dev.urbancare.ge` |
| `prod` | production: unit `quill`, `:8086`, `https://quill.urbancare.ge` (only with the owner's go-ahead, as a fast-forward of `main`) |
| `main` | nothing |

The workflow builds `dist/` plus the production `node_modules` and sends it over ssh with a key
that the VM pins to the urbancare monolith's `ops/ci-receive.sh quill`. The receiver unpacks it
as a new release in `~/deploy/quill-<env>/releases/<UTC time>-<commit>`, points `current` at it,
restarts the unit, polls `GET /swagger` and goes back to the previous release if Quill does not
come up. What went live when: `~/deploy/quill-<env>/deploy.log`. A push that only touches `*.md`,
`.claude/` or `ops/` deploys nothing.

- **Settings are not part of a release.** The units still run in the old checkouts (`~/quill`,
  `~/quill-dev`) and Quill reads `.env` there. Change it and restart the unit; no deploy needed.
- **The VM no longer builds Quill.** Its watch-deploy cron used to run `ops/deploy.sh` in those
  checkouts; that script is gone. The checkouts stay as the units' working directories and the
  home of `.env` (their source is stale): don't delete them.
- **Redeploy or roll back:** Actions → Deploy → Run workflow on the environment's branch; tick
  "rollback" to switch back to the release before the live one without building (a second
  rollback switches forward again). On the VM:
  `bash ~/ops-scripts/ops/ci-receive.sh quill status prod` (or `rollback prod`, `… dev`).
- **A restart drops every live Socket.IO session**: clients reconnect and backfill, but a send in
  flight can fail.
- Repository secrets: `HETZNER_HOST`, `HETZNER_USER`, `HETZNER_SSH_KEY` (the pinned key's
  private half), `HETZNER_KNOWN_HOSTS`. How the receiver works: `urbancare_monolith/ops/README.md`.

## Auth model (TL;DR)

Two callers, two credential shapes — both backed by the **same** app private key:

- **App backend → Quill** (`/internal/**` endpoints): `Authorization: Bearer <app private key>`
- **App user → Quill** (Socket.IO + user-facing REST): handshake auth `{ appId, userId, signature }` where `signature = HMAC-SHA256(userId, app private key)`

No expiry on signatures. Access is controlled by the `chat_participants` table, not by token validity. See `CLAUDE.md` for the full rationale.

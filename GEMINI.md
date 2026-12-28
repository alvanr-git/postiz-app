# Postiz (`postiz-app`) — Antigravity Workspace Guidelines (`GEMINI.md`)

> **CRITICAL: Postiz is ALREADY SELF-HOSTED on GCP.** Do NOT assume it is unconfigured or not running just because there is no local `.env` or local Docker/Node process. Always inspect or verify against the live GCP VM unless the user explicitly asks for local development.

## 1. Self-Hosted Production Environment (Source of Truth)
- **Live Console URL:** `https://social.136.112.173.189.nip.io`
- **GCP Project:** `chatbotx-503911`
- **VM Instance:** `chatbotx-server` (Zone: `us-central1-a`, External IP: `136.112.173.189`, Machine: `e2-medium`)
- **Compose File on VM:** `/opt/postiz/docker-compose.yml` (shares `chatbotx-postgres-1` DB `postiz` and `chatbotx-redis-1` with ChatbotX)
- **Organization ID:** `e9202e2c-966f-4d97-b726-0669e549fa26`
- **Hourly Token Bridge from ChatbotX:** `/opt/postiz/sync_channels_from_chatbotx.sh` (cron `0 * * * *` in `/etc/cron.d/postiz-chatbotx-sync`) syncs Instagram & Facebook OAuth tokens from ChatbotX (`https://app.136.112.173.189.nip.io`).
- **Connected Brand Channels:**
  - PropertySpy: IG `@propertyspy`, FB `Property Spy`, YouTube `@sgpropertyspy`
  - Assets with Alvan: IG `@alvanrealgram`, FB `Assets with Alvan`, YouTube `@assetswithalvan`

### How to Inspect the Live Server
```bash
gcloud compute ssh chatbotx-server --project=chatbotx-503911 --zone=us-central1-a --command="sudo docker compose -f /opt/postiz/docker-compose.yml ps"
```

## 2. Deployment & Git Workflow
- **Fork Remote (`origin`):** `https://github.com/alvanr-git/postiz-app.git` (`main`)
- **Upstream Remote (`upstream`):** `https://github.com/gitroomhq/postiz-app.git`
- **Automated CI/CD:** Pushing to `origin/main` triggers `.github/workflows/deploy.yml`, which builds `ghcr.io/alvanr-git/postiz-app:latest` and runs `sudo /opt/deploy/zero_downtime_deploy.sh postiz` on `chatbotx-server`.
- **Stagger Deploys with ChatbotX:** Never push `postiz-app` and `ChatbotX` simultaneously. Both share `chatbotx-server` (48 GB disk); push one, wait for its GitHub Actions deploy to finish and prune old images, then push the other so both do not pull multi-GB Docker images at the same time.
- **Always pull first** (`git pull origin main`) before editing and **push immediately** when ready to deploy. Never commit `.env` or secrets.

## 3. Codebase Conventions
- Follow **[CLAUDE.md](./CLAUDE.md)** for full Postiz monorepo rules (`pnpm` only, NestJS backend/Temporal orchestrator/Vite React frontend, Prisma only — no raw SQL, SWR hooks, generic provider interfaces, Temporal workflow versioning, and PR QA templates).
- **Graphify:** Query `graphify-out/graph.json` first and run `graphify update .` after code edits (see `.agents/rules/graphify.md`).
- **Ecosystem reference:** Part of the `PropSpyandCEO` multi-repo ecosystem (`../PropSpyandCEO/contracts/ecosystem.manifest.json`).

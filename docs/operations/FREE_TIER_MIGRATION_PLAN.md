# Free-Tier Migration Plan — Move Off DigitalOcean to $0 Hosting (Plan B)

**Status:** PLAN ONLY. No infrastructure, DNS, env, or application code has been changed by this document. Every execution step below is **owner-gated** — it requires accounts, secrets, DNS changes, and a DO teardown that only the owner can perform. Claude/Codex must not touch DNS/Cloudflare, production env files, or the DO account.

**Goal (owner, 2026-12-18):** DigitalOcean keeps charging the card. Get the app to **$0 / free tier**. Full-Cloudflare is not free for this backend; the realistic $0 path is a mix of free tiers (this is "Plan B").

---

## 1. Why not "all Cloudflare" or "all Vercel"

Both are serverless-first and **cannot run this backend**:
- No persistent FastAPI server, no Celery worker.
- **Video Generator (ffmpeg) cannot run on serverless** (Vercel: 250 MB bundle for the ffmpeg binary, 4.5 MB response cap, no persistent `/tmp` guarantee; CF Workers: no CPython/ffmpeg). ffmpeg needs a real container.
- Neither offers first-party free Postgres/Redis (both just resell Neon/Upstash).

So the backend must live on a **container host**, and the frontend can go on a free static/edge host.

## 2. Target architecture (Plan B) — all free tiers

| Component | Today (DigitalOcean) | New ($0 target) | Free-tier notes |
|---|---|---|---|
| Frontend (Next.js 14) | DO App `bulk-edit-prod-web` | **Cloudflare Workers/Pages** (primary) or Vercel Hobby | CF has no commercial-use restriction; Vercel Hobby's commercial status is ambiguous (ToS) → prefer CF. Both $0. |
| Backend (FastAPI + ffmpeg) | DO App `bulk-edit-prod-api` (2× basic-xs) | **Render** free Web Service (Docker) | Runs the existing `apps/backend/Dockerfile` (ffmpeg works). **Sleeps after 15 min idle → ~30–60 s cold start.** 512 MB RAM. OK for Private Beta. |
| Postgres 16 | DO managed `bulk-edit-prod-db` | **Neon** free | ~0.5 GB storage, autosuspends (adds first-query latency), 1 project. Connect via pooled connection string. |
| Redis/Valkey + Celery | DO managed `bulk-edit-prod-redis` + Celery | **Upstash Redis** free **or drop entirely** | Render free has **no background worker** → Celery worker cannot run free. See §4 (must remove/replace Celery). Redis may become unnecessary. |
| Object storage (S3) | S3/Spaces | **Cloudflare R2** free | 10 GB storage, zero egress fees. S3-compatible → only endpoint/keys change. |
| DNS/CDN | Cloudflare (already) | Cloudflare (unchanged) | Only repoint `app.`→frontend and `api.`→Render target. |
| Cron (retention-cleanup etc.) | DO Scheduled Job | **GitHub Actions scheduled workflow** hitting a protected endpoint, or cron-job.org | Render cron is paid; GitHub Actions cron is free. |

**Honest caveat:** this is "$0" but **not one dashboard** — it's 4–5 free accounts (Cloudflare, Render, Neon, Upstash). Trade-off accepted per the "B planı" choice.

## 3. Cost sanity check (must stay $0)

- Cloudflare Workers/Pages: free (100k req/day). ✔
- Render web service: free (750 instance-hours/mo; one service fits, but it **sleeps** on idle). ✔ — upgrading to always-on is $7/mo (out of scope).
- Neon: free (autosuspend). ✔
- Upstash: free (10k cmд/day) — or $0 if Redis dropped. ✔
- R2: free under 10 GB + no egress fee. ✔
- GitHub Actions cron: free on public/also private within minutes quota. ✔

Watch-outs that could cost money: Neon storage >0.5 GB; R2 >10 GB; Render if upgraded; Vercel if Pro. Document and alert before crossing.

## 4. Required code workstream — remove/replace Celery (BLOCKER)

Render free = web service only; **no free background worker**. Celery cannot run. This is real code work, not config:

1. **Inventory Celery usage** — `grep -rn "celery\|@shared_task\|\.delay(\|apply_async" apps/backend`. Classify each task:
   - request-triggered async (media jobs, apply jobs, video render) → already mostly run inline/`BackgroundTasks`? Confirm. Move any remaining to FastAPI `BackgroundTasks` (same process) or an inline synchronous path.
   - scheduled/periodic (retention-cleanup, rate-limit pacing housekeeping) → move to a **GitHub Actions scheduled workflow** that calls a new protected `POST /api/v1/internal/cron/<job>` endpoint (shared-secret header), or cron-job.org.
2. **Redis decision:**
   - If `RATE_LIMIT_BACKEND=redis` is the only remaining Redis use and the backend runs a single instance, switch to `RATE_LIMIT_BACKEND=memory` (in-process) → **drop Redis + Upstash entirely** (simpler, fewer free accounts). Verify no other Redis dependency (cache, locks) first.
   - If Redis still needed → Upstash free, set `REDIS_URL` to Upstash's `rediss://` URL.
3. **ffmpeg / video renders storage:** Render's disk is **ephemeral** (lost on restart/sleep). `VIDEO_OUTPUT_DIR=/tmp/...` renders will vanish on sleep → **persist completed renders to R2** and stream download/preview from R2 (or regenerate). This is a real change to `video_renderer.py` + download/preview endpoints. Until done, accept that old renders disappear on restart.
4. Keep all existing safety gates unchanged (`MEDIA_DESTRUCTIVE_ACTIONS_ENABLED`, `ETSY_VIDEO_UPLOAD_ENABLED`, Private Beta).

## 5. Data migration

1. **Postgres:** `pg_dump` from DO prod DB → `pg_restore`/`psql` into Neon. Run while DO still live. Verify row counts on key tables (users, listings, apply jobs, media/video renders, audit logs). Re-run a delta dump right before cutover to capture new rows.
2. **Object storage:** `rclone sync` S3/Spaces → R2. Verify object counts + a few checksums.
3. **Alembic:** point `DATABASE_URL` at Neon, run `alembic upgrade head` (current head `0029`). Confirm single head.

## 6. Env/secret mapping (owner sets in each dashboard — never commit secrets)

From `.do/app.production-backend.yaml`, carry over to **Render** service env:
- Static: `ENVIRONMENT=production`, `DEBUG=false`, `LOG_LEVEL=INFO`, `FRONTEND_URL`, `BACKEND_URL`, `BACKEND_CORS_ORIGINS`, `ETSY_REDIRECT_URI`, `*_REDIRECT_URI`, `AI_PROVIDER=mock`, `VIDEO_RENDERER_ENABLED=true`, `EMAIL_PROVIDER=smtp`, `SMTP_*`, `SUPPORT_EMAIL`, `APP_PUBLIC_URL`.
- Rewire: `DATABASE_URL` → Neon pooled URL; `REDIS_URL` → Upstash (or remove + `RATE_LIMIT_BACKEND=memory`); add R2: `S3_ENDPOINT`/`S3_ACCESS_KEY`/`S3_SECRET`/`S3_BUCKET` (confirm real env var names in `config.py`).
- Secrets (owner, encrypted, never in repo): `JWT_SECRET`, `ENCRYPTION_KEY`, `SMTP_PASSWORD`, and the new cron shared-secret. Still intentionally unset (503-gated): Stripe/Etsy/AI live keys.
- Frontend (Cloudflare/Vercel) env: `NEXT_PUBLIC_BACKEND_URL=https://api.bulkeditapp.com`.

## 7. Cutover (owner-executed, low-risk order)

1. Stand up Neon + Upstash(/none) + R2; load data (§5).
2. Deploy backend to Render (new URL e.g. `bulk-edit-api.onrender.com`); smoke-test the 4 health routes against the Render URL directly.
3. Deploy frontend to Cloudflare/Vercel (preview URL); point its `NEXT_PUBLIC_BACKEND_URL` at the Render URL; smoke-test login/dashboard/listings/video-generator/media.
4. **Lower Cloudflare DNS TTL** to 60 s a day before.
5. Repoint DNS: `api.bulkeditapp.com` → Render, `app.bulkeditapp.com` → Cloudflare/Vercel. Keep SSL Full(strict).
6. Verify all 9 safe routes on the real domains; do a read-only owner click-through.
7. **Only after a clean verification window (e.g. 24–48 h): tear down DO** (delete the App + managed Postgres + Redis) to stop billing. Keep a final DO DB dump archived.

## 8. Rollback

- DO stays fully running until step 7. DNS revert (TTL 60 s) flips back to DO in ~1 min.
- Do not delete the DO managed Postgres until Neon has been the live DB for a few days with its own backups confirmed.

## 9. CI/CD

- Replace DO `deploy_on_push` with Render's GitHub auto-deploy (build from `apps/backend/Dockerfile`) + Cloudflare/Vercel auto-deploy for the frontend.
- Alembic migrations: Render "pre-deploy command" `alembic upgrade head` (paid feature on Render free? verify) OR a GitHub Actions job that runs migrations against Neon on push to `main`.
- Keep the 6 existing CI checks.

## 10. Risk register

| Risk | Mitigation |
|---|---|
| Render cold start (30–60 s) hurts UX | Accept for Private Beta; optional cheap keep-warm later; or $7/mo always-on when revenue justifies. |
| Render ephemeral disk loses video renders | Persist renders to R2 (§4.3) before relying on it. |
| Celery removal breaks background/scheduled jobs | Full inventory + tests before cutover; GH Actions cron for periodic jobs. |
| Neon autosuspend first-query latency | Acceptable; pooled connection; optional warm ping. |
| Neon 0.5 GB cap | Monitor DB size; prune audit logs / old renders. |
| DNS/SSL misconfig during cutover | Low TTL, verify on Render/preview URLs first, Full(strict) retained. |
| Free-tier ToS (Vercel commercial) | Prefer Cloudflare for frontend to avoid ambiguity. |

## 11. Owner-action checklist (Claude cannot do these)

- [ ] Create accounts: Cloudflare (have), Render, Neon, Upstash (if used).
- [ ] Set all secrets in Render/frontend dashboards.
- [ ] Run data migration (§5) and verify.
- [ ] Repoint Cloudflare DNS (§7).
- [ ] Tear down DO resources after verification (§7.7).

## 12. What Claude can do next (code-only, safe, no infra)

- Celery inventory + removal/replacement PR (§4), behind tests, no deploy.
- R2-persistence for video renders PR (§4.3).
- `render.yaml` blueprint + Cloudflare/Vercel build config committed to the repo (no secrets).
- GitHub Actions cron workflow for the periodic jobs.

None of these change production until the owner executes the cutover.

# Phase 7 — Deployment

**Goal:** the app runs somewhere other than your laptop, and ships automatically on push.

## Steps

### 1. Containerize each app
- A `Dockerfile` for `api`, `web`, and `worker`.
- Use **multi-stage builds** (build stage → slim runtime stage) to keep images small.
- Run as a **non-root** user. Add a `HEALTHCHECK`.
- **Why containers:** identical artifact in dev and prod; no "works on my machine".

### 2. Compose the full stack
- Extend `infra/docker-compose.yml` from just Postgres+Redis to the whole system: api,
  web, worker, postgres, redis, on a shared network.
- The **worker needs access to the Docker daemon** to spawn sandbox containers — understand
  the security implications (docker-out-of-docker vs docker-in-docker) and isolate the
  worker host if you can.

### 3. Managed data services
- In real deployment, use **managed Postgres and Redis** (not containers you babysit) —
  they handle backups, failover, upgrades.
- Point `DATABASE_URL` / `REDIS_URL` at them via secrets.

### 4. Migrations in the pipeline
- Run `prisma migrate deploy` (not `dev`) as a release step before the new API starts.
- **Why:** applies committed migrations non-interactively; never generates new ones in
  prod.

### 5. CI/CD with GitHub Actions
- On PR / push: install → lint → typecheck → test → build.
- On merge to main: build + push images → deploy.
- **Why CI:** every change is proven green before it ships; the pipeline is your safety
  net.

### 6. Configuration & secrets
- All secrets via the platform's secret store / env — never in the repo.
- Separate config per environment (dev / prod).

### 7. Observability basics
- Health endpoints for api + worker.
- Centralized structured logs (you already emit pino JSON).
- Know how to see: is the API up? is the queue backing up? are workers alive?

## Hosting options (pick per budget/goal)
- **Simplest:** a single VPS running `docker compose` (great for learning the full
  operational picture).
- **PaaS:** Render / Railway / Fly.io for api + worker; Vercel for the Next.js frontend;
  managed Postgres + Redis.
- The **worker is the tricky one to host** because it needs Docker — a VPS or a service
  that allows privileged/nested containers. Plan for this.

## Definition of done
- [ ] All three apps have working Dockerfiles
- [ ] Migrations apply automatically on deploy
- [ ] CI runs lint + test + build on every push
- [ ] A public URL serves the app; someone else can solve a problem
- [ ] Health checks + logs let you tell if it's healthy

## What to learn here
- Multi-stage Docker builds and image hygiene.
- The dev/prod parity principle.
- Running DB migrations safely in a release pipeline.
- The operational reality of hosting a service that runs untrusted code.

## Pitfalls
- Running `prisma migrate dev` in prod — use `migrate deploy`.
- Baking secrets into images — inject at runtime.
- Ignoring the worker's Docker-access security surface.
- No health checks → you find out it's down from users.

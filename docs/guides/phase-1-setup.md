# Phase 1 — Repo & Tooling Setup

**Goal:** a running skeleton. No features yet — just prove every piece boots.

## Steps & reasoning

### 1. Initialize the monorepo
- `git init`, add a Node `.gitignore`.
- Create the folder skeleton from [doc 04](../04-project-structure.md): `apps/`,
  `packages/`, `infra/`, `docs/`.
- Set up workspaces (pnpm `pnpm-workspace.yaml` or npm workspaces in root `package.json`).
- **Why a monorepo:** one place for FE, BE, worker, shared types — atomic commits, one
  install, one dev command.

### 2. Scaffold the three apps
- `apps/api`: `npm init`, add Express + TypeScript, a single `GET /health` returning
  `{ status: "ok" }`.
- `apps/web`: `npx create-next-app` (TypeScript, App Router).
- `apps/worker`: minimal entry that logs "worker up" (real logic in Phase 5–6).

### 3. Local infrastructure with Docker Compose
`infra/docker-compose.yml` with two services: `postgres` and `redis`. This means you
never install DBs on your host — `docker compose up` gives you a clean, disposable stack.
- Expose Postgres on `5432`, Redis on `6379`.
- Set a healthcheck so you know when Postgres is ready.

### 4. Environment config
- `.env.example` documenting every variable: `DATABASE_URL`, `REDIS_URL`, `JWT_SECRET`,
  `PORT`, `NEXT_PUBLIC_API_URL`.
- Real `.env` is git-ignored. **Never commit secrets.**
- **Why:** config-as-env is 12-factor practice; makes deploy trivial later.

### 5. Quality tooling
- ESLint + Prettier + a shared `tsconfig`.
- A root script that runs both apps in dev (e.g. `concurrently`).

## Definition of done
- [ ] `docker compose up` → Postgres + Redis healthy
- [ ] API responds on `GET /health`
- [ ] Next.js starter loads in the browser
- [ ] `.env.example` committed, real `.env` ignored
- [ ] Lint runs clean

## What to learn here
- What a workspace/monorepo actually does under the hood.
- Why infra runs in containers even in dev (parity + disposability).
- The 12-factor "config in the environment" principle.

## Common pitfalls
- Committing `.env` — check `.gitignore` *before* your first commit.
- Port clashes (Postgres already installed locally on 5432). Change the host port mapping.

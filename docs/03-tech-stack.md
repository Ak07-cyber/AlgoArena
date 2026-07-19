# 03 — Tech Stack & Rationale

Every choice below has a *why*. Understanding the reasoning matters more than the choice.

| Layer | Technology | Why this choice |
|-------|-----------|-----------------|
| Frontend | **Next.js (React)** | SSR/SSG for fast problem pages + SEO, file-based routing, API routes if needed, huge ecosystem |
| Code editor | **Monaco Editor** | The editor that powers VS Code; syntax highlighting, multiple languages, familiar |
| Backend | **Express.js** | Minimal, unopinionated — you learn the patterns (routing, middleware, layering) instead of a framework hiding them |
| ORM | **Prisma** | Type-safe queries, great migrations, readable schema DSL; teaches relational modeling without raw SQL fatigue |
| Database | **PostgreSQL** | Robust relational DB, strong constraints, JSON when needed, great indexing & `EXPLAIN` tooling |
| Queue | **Redis + BullMQ** | Redis is fast and simple; BullMQ adds retries, delays, concurrency, and a dashboard on top |
| Worker | **Go** *or* **Node.js** | See decision below |
| Sandbox | **Docker** | Process/filesystem/network isolation + resource limits for untrusted code |
| Validation | **Zod** | Runtime schema validation that infers TypeScript types — one source of truth |
| Auth | **JWT + bcrypt/argon2** | Stateless sessions; industry-standard password hashing |
| Language | **TypeScript** (API + FE) | Types catch bugs early and document intent; worth it for a learning project |

---

## Worker language: Go vs Node.js

You flagged this as an open choice. Here's the trade-off:

| | Go | Node.js |
|---|-----|---------|
| Concurrency | ✅ Goroutines — cheap parallelism, great for many simultaneous jobs | Event loop; fine but single-threaded per process |
| Performance | ✅ Compiled, low memory | Slower, higher memory |
| Docker control | Excellent SDK (`docker/docker/client`) | Good SDK (`dockerode`) |
| Code reuse | New language to learn | ✅ Share types/utils with your API |
| Learning value | ✅ Learn Go + concurrency patterns | Stay in one language, ship faster |

**Recommendation:**
- If a **primary goal is learning** and stretching yourself → **Go**. The worker is a
  self-contained, well-scoped service — an ideal first Go project, and its concurrency
  model genuinely fits the "run many sandboxes in parallel" job.
- If you want to **finish the vertical slice faster** and reduce moving parts → start with
  a **Node worker**, get the whole pipeline green, then rewrite the worker in Go as a
  focused learning exercise. The queue contract (job in, verdict out) stays identical, so
  swapping worker implementations is low-risk.

Either way: **the worker is a separate process** talking to the API only through Redis and
Postgres — never imported into the API. That boundary is the important part.

---

## Supporting tools

| Purpose | Tool | Note |
|---------|------|------|
| Package/monorepo | **pnpm** (workspaces) or **npm workspaces** | One repo, multiple packages; pnpm is fast & disk-efficient |
| Logging | **pino** | Structured JSON logs, fast |
| Testing (JS) | **Vitest** or **Jest** | Unit + integration |
| API testing | **Supertest** | Hit Express routes in tests |
| Lint/format | **ESLint + Prettier** | Consistency from day one |
| Local infra | **Docker Compose** | Spin up Postgres + Redis with one command |
| Migrations | **Prisma Migrate** | Versioned, reviewable schema changes |
| CI | **GitHub Actions** | Lint + test + build on every push |

---

## Versions & setup notes
- Use the current LTS of Node (20+).
- Pin versions in `package.json`; commit the lockfile.
- Keep **all** config in `.env` files (never commit real secrets); commit a
  `.env.example` documenting every variable.

See the [Phase 1 Setup guide](./guides/phase-1-setup.md) to put this together.

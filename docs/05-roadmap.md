# 05 — Roadmap, Milestones & Timeline

The build order you described is exactly right: **repo → folders → DB/Prisma → routes/CRUD
→ frontend → queue → workers → sandbox → deployment.** This roadmap formalizes it into
phases with milestones, time estimates, and a "definition of done" per phase.

> **Timeline caveat:** estimates assume ~1–2 focused hours/day for someone learning as they
> go. Adjust to your pace — the *order* matters more than the *dates*. Total ≈ 8–10 weeks
> part-time.

---

## The guiding strategy: thin vertical slice first

Before widening, get **one** thing working end-to-end:

> A logged-in user opens **one** hardcoded problem, writes Python, clicks submit, and sees
> **Accepted** — with the code actually executed in a sandbox.

Everything in Phases 1–6 is really in service of lighting up that one path. Once it's
green, adding more problems, languages, and polish is repetition, not risk.

---

## Phase 0 — Foundations & design (Week 0) ✅ *(these docs)*
**Goal:** understand the system before writing code.
- [x] Read all `docs/` files
- [ ] Hand-draw the ER diagram and the submission sequence diagram
- [ ] Decide worker language (Go vs Node) — see [tech stack](./03-tech-stack.md)
- **Done when:** you can explain the submission flow out loud without notes.

---

## Phase 1 — Repo & tooling (Week 1, ~3–5 days)
**Goal:** a running skeleton you can build on.
- [ ] Init monorepo (workspaces), `.gitignore`, `.env.example`
- [ ] `apps/api` boots an Express "hello world" on a port
- [ ] `apps/web` boots the Next.js starter
- [ ] `infra/docker-compose.yml` brings up Postgres + Redis
- [ ] ESLint + Prettier + TypeScript configured
- **Milestone 🏁:** `pnpm dev` starts API + web; `docker compose up` gives you a DB.
- **Guide:** [Phase 1 — Setup](./guides/phase-1-setup.md)

---

## Phase 2 — Database & Prisma (Week 2, ~4–6 days)
**Goal:** schema is real, migrated, and seeded.
- [ ] Write `schema.prisma` from [doc 02](./02-database-schema.md) — *understand each model*
- [ ] Run first migration; inspect tables in Prisma Studio
- [ ] Write `seed.ts`: a few users, 3–5 problems with test cases and tags
- [ ] Practice queries: "problems by tag", "user's accepted submissions"
- **Milestone 🏁:** DB has seeded data you can query through Prisma.
- **Guide:** [Phase 2 — Database](./guides/phase-2-database.md)

---

## Phase 3 — Backend API / CRUD + auth (Weeks 3–4, ~1.5 weeks)
**Goal:** a real API. **Stub the judge** — a submission just gets saved as `PENDING` and
then faked to `ACCEPTED` (no execution yet). This keeps the frontend unblocked.
- [ ] Auth: register, login, hashing, JWT, `auth` middleware
- [ ] Problems: list (with filters/pagination), get by slug
- [ ] Submissions: create (saves + *stub* verdict), get by id, list mine
- [ ] Central error handling + Zod validation on every route
- **Milestone 🏁:** you can register, log in, list problems, and submit via `curl`/Postman
  and get a (faked) verdict back.
- **Guide:** [Phase 3 — Backend API](./guides/phase-3-backend-api.md)

---

## Phase 4 — Frontend (Weeks 5–6, ~1.5 weeks)
**Goal:** a usable UI over the real API.
- [ ] Auth pages + token handling
- [ ] Problem list page (difficulty/tag filters)
- [ ] Problem detail with Monaco editor + language selector
- [ ] Submit button → shows submission status (polling the stubbed verdict)
- [ ] Leaderboard page
- **Milestone 🏁:** click through the whole app in a browser end-to-end (verdict still
  stubbed). **This completes the vertical slice minus real execution.**
- **Guide:** [Phase 4 — Frontend](./guides/phase-4-frontend.md)

---

## Phase 5 — Queue (Week 7, ~4–5 days)
**Goal:** move submission processing off the request path.
- [ ] Add BullMQ; API enqueues a `judge` job instead of faking the verdict inline
- [ ] Submission API now returns `202` immediately with `PENDING`
- [ ] A temporary in-repo processor consumes the job and sets a fake verdict (still no
      Docker) — proves the async plumbing before adding sandbox complexity
- [ ] Frontend already polls, so it "just works"
- **Milestone 🏁:** submit → job flows through Redis → verdict appears asynchronously.
- **Guide:** [Phase 5 — Queue](./guides/phase-5-queue.md)

---

## Phase 6 — Workers & sandbox (Weeks 8–9, ~1.5–2 weeks) — the hard, fun part
**Goal:** actually execute untrusted code, safely.
- [ ] Build the sandbox Docker image(s) (a Python runtime to start)
- [ ] Worker: pull job → fetch code + test cases → run in container with limits
      (no network, CPU/mem/time caps, read-only FS, non-root)
- [ ] Compare stdout to expected; classify AC / WA / TLE / RE / CE
- [ ] Write real verdict + runtime/memory back to DB
- [ ] Harden: kill runaway containers, handle compile errors, retries
- **Milestone 🏁:** submit real Python → it runs in Docker → correct verdict. **The
  vertical slice is now fully real.** 🎉
- **Guide:** [Phase 6 — Workers & Sandbox](./guides/phase-6-workers-sandbox.md)

---

## Phase 7 — Deployment (Week 10, ~4–6 days)
**Goal:** it runs somewhere other than your laptop.
- [ ] Dockerfiles for api / web / worker
- [ ] `docker-compose` for the full stack (or deploy to a host/PaaS)
- [ ] GitHub Actions: lint + test + build on push
- [ ] Managed Postgres + Redis; env/secrets configured
- [ ] Basic logging/health checks
- **Milestone 🏁:** a public URL where someone else can solve a problem.
- **Guide:** [Phase 7 — Deployment](./guides/phase-7-deployment.md)

---

## After v1 — widen the slice
Now repeat patterns to add breadth (each is low-risk once the pipeline exists):
- More languages (JS, C++, Java, Go) — each is a sandbox image + a runner branch
- Per-test-case result breakdown
- Real leaderboard scoring rules
- Search, pagination polish, rate limiting
- Contests (new module) — the natural microservices-extraction candidate

---

## Progress tracker

| Phase | Milestone | Target | Status |
|-------|-----------|--------|--------|
| 0 | Design understood | Wk 0 | 🔄 in progress |
| 1 | Skeleton runs | Wk 1 | ⬜ |
| 2 | DB seeded | Wk 2 | ⬜ |
| 3 | API + stubbed judge | Wk 3–4 | ⬜ |
| 4 | UI end-to-end | Wk 5–6 | ⬜ |
| 5 | Async queue | Wk 7 | ⬜ |
| 6 | Real sandbox execution | Wk 8–9 | ⬜ |
| 7 | Deployed | Wk 10 | ⬜ |

Update this table as you go — it's your at-a-glance status.

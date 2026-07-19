# 04 — Project Structure

## Repo strategy: monorepo

Use a **monorepo** (one git repo, multiple packages via workspaces). For a solo learning
project this beats juggling several repos: atomic commits across FE/BE, shared types, one
`docker-compose` for everything.

```
AlgoArena/
├── docs/                      # ← you are here
├── apps/
│   ├── api/                   # Express + Prisma backend (the monolith)
│   ├── web/                   # Next.js frontend
│   └── worker/                # Judge worker (Go or Node)
├── packages/
│   └── shared/                # Shared TS types, enums, constants (FE+BE)
├── infra/
│   ├── docker-compose.yml     # Postgres + Redis (+ services) for local dev
│   └── sandbox/               # Dockerfile(s) for the code-execution sandbox
├── .env.example
├── package.json               # workspace root
├── pnpm-workspace.yaml        # (or npm workspaces config)
└── README.md
```

> If the monorepo tooling feels like a distraction early on, it's fine to start with three
> top-level folders (`api/`, `web/`, `worker/`) and introduce workspaces later. Don't let
> tooling block you from writing the first route.

---

## `apps/api` — layered backend

Organize by **feature module**, and within each module keep the **layers** separate. This
is the "modular monolith" from the [architecture doc](./01-architecture.md).

```
apps/api/
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts
├── src/
│   ├── index.ts               # app entry: create server, mount routes, listen
│   ├── app.ts                 # express app: middleware wiring
│   ├── config/                # env parsing, constants
│   ├── lib/
│   │   ├── prisma.ts          # single PrismaClient instance
│   │   ├── redis.ts           # queue connection
│   │   └── logger.ts
│   ├── middleware/
│   │   ├── auth.ts            # verify JWT, attach req.user
│   │   ├── error.ts          # central error handler
│   │   └── validate.ts       # zod validation helper
│   └── modules/
│       ├── auth/
│       │   ├── auth.routes.ts
│       │   ├── auth.controller.ts
│       │   ├── auth.service.ts
│       │   └── auth.schema.ts     # zod schemas
│       ├── users/
│       ├── problems/
│       │   ├── problems.routes.ts
│       │   ├── problems.controller.ts
│       │   ├── problems.service.ts
│       │   └── problems.schema.ts
│       └── submissions/
│           ├── submissions.routes.ts
│           ├── submissions.controller.ts
│           ├── submissions.service.ts   # enqueues the judge job
│           └── submissions.schema.ts
└── package.json
```

### The layering, and why

| Layer | Responsibility | Must NOT |
|-------|----------------|----------|
| **routes** | Map HTTP verb+path → controller; attach middleware | Contain business logic |
| **controller** | Parse/validate request, call service, shape HTTP response | Talk to the DB directly |
| **service** | Business logic, orchestration, transactions | Know about `req`/`res` |
| **data (Prisma)** | Actual DB access | — |

**Why bother?** This separation means your business logic (services) is testable without
HTTP, swappable at the edges, and readable. When a bug appears you know which layer to
look in. It's the single most useful backend habit to build.

---

## `apps/web` — Next.js frontend

```
apps/web/
├── src/
│   ├── app/                   # App Router
│   │   ├── layout.tsx
│   │   ├── page.tsx           # landing
│   │   ├── (auth)/login, register/
│   │   ├── problems/
│   │   │   ├── page.tsx       # problem list
│   │   │   └── [slug]/page.tsx# problem detail + editor
│   │   └── leaderboard/page.tsx
│   ├── components/
│   │   ├── CodeEditor.tsx     # wraps Monaco
│   │   ├── ProblemList.tsx
│   │   └── SubmissionResult.tsx
│   ├── lib/
│   │   └── api.ts             # typed fetch wrapper to the backend
│   └── hooks/
│       └── useSubmission.ts   # poll submission status
└── package.json
```

---

## `apps/worker` — judge

**If Node:**
```
apps/worker/
├── src/
│   ├── index.ts               # connect to queue, register processor
│   ├── judge.ts               # orchestrate: fetch → run → compare → verdict
│   ├── runner/
│   │   └── dockerRunner.ts    # spawn container, feed stdin, capture stdout
│   └── verdict.ts             # compare outputs, classify result
└── package.json
```

**If Go:**
```
apps/worker/
├── cmd/worker/main.go
├── internal/
│   ├── queue/                 # redis consumer
│   ├── judge/                 # orchestration
│   ├── sandbox/               # docker exec + limits
│   └── verdict/
└── go.mod
```

---

## `packages/shared`

Types/enums used by both API and web (and Node worker): `SubmissionStatus`, `Language`,
DTO shapes, API route constants. One definition, no drift. (A Go worker can't import TS —
mirror the few enums it needs, or share via the DB/queue JSON contract.)

---

## Conventions
- **File naming:** `feature.layer.ts` (`problems.service.ts`) makes files greppable.
- **Barrel exports** sparingly — they hurt tree-shaking and create import cycles.
- **One responsibility per file.** If a file does two jobs, split it.
- Keep `index.ts` thin — wiring only, no logic.

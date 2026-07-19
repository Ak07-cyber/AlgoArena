# AlgoArena — Documentation & Development Plan

A LeetCode-style coding practice platform, built as a **learning project** to sharpen
coding and system-architecture skills. These docs are your **map and reasoning trail** —
they explain *what* to build, *why*, and in *what order*. You write the code by hand;
this folder gives you the architecture, schema, and step-by-step guidance.

> **Learning contract:** No AI-generated application code. These docs give you designs,
> reasoning, schemas, checklists, and "here's what to figure out next" prompts.
> You implement each piece and understand it before moving on.

---

## How to read these docs

Read them roughly in order. The numbered files are reference/design; the `guides/`
folder is the hands-on, phase-by-phase build path.

| # | Document | What it answers |
|---|----------|-----------------|
| 00 | [Project Overview](./00-project-overview.md) | Goals, scope, what's in / out |
| 01 | [Architecture](./01-architecture.md) | Monolith vs microservices, system design, request flows |
| 02 | [Database Schema](./02-database-schema.md) | Entities, relationships, Prisma models, indexing |
| 03 | [Tech Stack](./03-tech-stack.md) | Every technology and *why* it was chosen |
| 04 | [Project Structure](./04-project-structure.md) | Repo layout & folder organization |
| 05 | [Roadmap](./05-roadmap.md) | Phases, milestones, timelines, build order |
| — | [Best Practices](./best-practices.md) | Code org, testing, git, security |

### Phase guides (the build path)

| Phase | Guide | Focus |
|-------|-------|-------|
| 1 | [Setup](./guides/phase-1-setup.md) | Monorepo, tooling, folder skeleton |
| 2 | [Database & Prisma](./guides/phase-2-database.md) | Schema, migrations, seeding |
| 3 | [Backend API](./guides/phase-3-backend-api.md) | Express, auth, CRUD, validation |
| 4 | [Frontend](./guides/phase-4-frontend.md) | Next.js, editor, problem UI |
| 5 | [Queue](./guides/phase-5-queue.md) | Redis + BullMQ, submission pipeline |
| 6 | [Workers & Sandbox](./guides/phase-6-workers-sandbox.md) | Docker sandbox, code execution |
| 7 | [Deployment](./guides/phase-7-deployment.md) | Containers, CI/CD, hosting |

---

## The 30-second architecture

```
┌──────────┐     HTTP      ┌──────────────┐   enqueue   ┌─────────┐
│ Next.js  │ ────────────► │  Express API │ ──────────► │  Redis  │
│ frontend │ ◄──────────── │  + Prisma    │             │ (queue) │
└──────────┘   JSON/SSE    └──────┬───────┘             └────┬────┘
                                  │                          │ dequeue
                            ┌─────▼──────┐            ┌───────▼────────┐
                            │ PostgreSQL │            │ Worker (Go/Node)│
                            └────────────┘            │ Docker sandbox  │
                                  ▲                   └───────┬────────┘
                                  └───────── result ──────────┘
```

A user submits code → API validates & enqueues a job → a worker pulls the job, runs the
code inside an isolated Docker container against test cases → writes the verdict back →
frontend polls/streams the result.

---

## Build order (TL;DR)

1. **Repo + tooling** — monorepo skeleton, linting, env config
2. **Database** — Prisma schema, migrations, seed data
3. **Backend CRUD** — auth, users, problems, submissions (stub the judge)
4. **Frontend** — problem list, problem detail, code editor, submit
5. **Queue** — move submission processing off the request path
6. **Workers + sandbox** — real code execution in Docker
7. **Deployment** — containerize, CI/CD, ship

Full detail with milestones and time estimates in the [Roadmap](./05-roadmap.md).

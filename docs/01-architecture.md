# 01 — Architecture & System Design

## The big question: monolith or microservices?

You asked which is better for this project. Here is the honest answer with trade-offs.

### The two options

**Monolith** — one deployable backend (the Express app) owns all HTTP concerns: auth,
users, problems, submissions. It talks to Postgres and pushes jobs to a queue.

**Microservices** — split into independently deployable services: `auth-service`,
`problem-service`, `submission-service`, etc., each with (ideally) its own database,
communicating over the network.

### Comparison

| Dimension | Monolith | Microservices |
|-----------|----------|---------------|
| Initial speed | ✅ Fast — one repo, one deploy | ❌ Slow — infra overhead per service |
| Local dev | ✅ Run one process | ❌ Run many + service discovery |
| Debugging | ✅ One stack trace | ❌ Distributed tracing needed |
| Scaling | Scale the whole app | ✅ Scale hot services only |
| Team size fit | ✅ 1–small team | Large teams, separate ownership |
| Failure isolation | ❌ One bug can take it down | ✅ Contained per service |
| Data consistency | ✅ ACID, one DB | ❌ Eventual consistency, sagas |
| Learning value | Core patterns | Distributed-systems patterns |

### Recommendation for AlgoArena

**Start with a "modular monolith."** Reasons:

1. You're one developer learning end-to-end — microservices' operational tax (service
   discovery, network failures, distributed transactions) would drown the learning
   you're actually after.
2. This app is **not** a natural microservice fit yet — auth, problems, and submissions
   share a lot of data and would need chatty cross-service calls.
3. The one part that *genuinely benefits* from being separate — **the code-execution
   worker** — you're already splitting out. That's the right instinct.

So the pragmatic architecture is:

```
Modular monolith (Express)  +  Separate worker fleet  +  Redis between them
```

The API is a monolith internally organized into **modules** (auth, users, problems,
submissions) with clear boundaries. The **worker is a separate process/service** because
it has fundamentally different concerns (untrusted code, CPU-bound, needs Docker) and
different scaling needs. This gives you a taste of service separation *where it earns its
keep* without paying the full microservices tax.

> **Migration path:** because modules have clean boundaries, if you later want to extract
> `submission-service` into its own deployable, the seams are already there. Design for
> that; don't build it yet.

---

## System components

| Component | Tech | Responsibility |
|-----------|------|----------------|
| Frontend | Next.js (React) | UI, code editor, calls API |
| API | Express + Prisma | HTTP, auth, business logic, DB access, enqueue jobs |
| Database | PostgreSQL | Source of truth |
| Queue | Redis + BullMQ | Decouple submission from execution |
| Worker | Go **or** Node | Pull jobs, run code in sandbox, write results |
| Sandbox | Docker | Isolated, resource-limited code execution |

---

## Key flow: a code submission (the heart of the system)

This is the flow worth understanding deeply.

```
1. User clicks "Submit" in the Next.js editor.
2. POST /api/submissions  { problemId, language, sourceCode }
3. API:
     a. Authn/authz check (valid JWT?)
     b. Validate payload (language allowed? problem exists?)
     c. INSERT submission row  → status = PENDING
     d. Enqueue job { submissionId } to Redis
     e. Respond 202 Accepted { submissionId }   ← returns immediately
4. Frontend starts polling GET /api/submissions/:id  (or subscribes via SSE).
5. Worker:
     a. BRPOP / BullMQ picks up the job
     b. Loads submission + problem's test cases from DB
     c. Spins a Docker container with strict limits (CPU, mem, time, no network)
     d. Runs code against each test case, compares output
     e. Computes verdict (AC / WA / TLE / RE / CE)
     f. UPDATE submission  → status = <verdict>, runtime, memory
6. Frontend's next poll sees the final verdict → renders it.
```

### Why async (why not just run the code in the request)?

- **Security:** you never want untrusted code executing inside your API process.
- **Latency:** compiling + running against N test cases can take seconds; an HTTP request
  shouldn't block that long.
- **Scalability:** submissions are bursty (contest spikes). A queue absorbs bursts; you
  scale workers independently of the API.
- **Resilience:** if a worker crashes mid-job, the job can be retried; the API stays up.

This producer/consumer decoupling is one of the most valuable patterns in the project.

---

## C4-ish container diagram

```
                         ┌─────────────────────────────────────────┐
                         │                Browser                   │
                         │        Next.js app (SSR + client)        │
                         └───────────────────┬─────────────────────┘
                                             │ HTTPS (JSON)
                         ┌───────────────────▼─────────────────────┐
                         │           Express API (monolith)         │
                         │  ┌────────┐ ┌────────┐ ┌──────────────┐  │
                         │  │  auth  │ │problems│ │ submissions  │  │
                         │  └────────┘ └────────┘ └──────┬───────┘  │
                         │            Prisma ORM         │ enqueue  │
                         └──────┬────────────────────────┼──────────┘
                                │ SQL                     │
                       ┌────────▼────────┐        ┌───────▼────────┐
                       │   PostgreSQL    │        │     Redis      │
                       └────────▲────────┘        │  (BullMQ)      │
                                │ write verdict   └───────┬────────┘
                                │                         │ consume
                                │                 ┌───────▼────────────┐
                                └─────────────────┤  Worker (Go/Node)  │
                                                  │  ┌──────────────┐  │
                                                  │  │ Docker sandbox│ │
                                                  │  └──────────────┘  │
                                                  └────────────────────┘
```

---

## Cross-cutting concerns to design for from day one

- **Auth:** stateless JWT in an httpOnly cookie (see backend guide).
- **Validation:** every inbound payload validated at the edge (Zod).
- **Error handling:** one central error middleware; consistent error shape.
- **Config:** all secrets/URLs via env vars, never hardcoded.
- **Logging:** structured logs (pino) with a request id you can trace into workers.
- **Idempotency & retries:** worker jobs must be safe to retry.

See [Best Practices](./best-practices.md) for how to implement these cleanly.

# Phase 5 — Queue (Redis + BullMQ)

**Goal:** move submission processing off the HTTP request path. This phase adds the async
plumbing **without** Docker yet — the consumer still fakes the verdict. Proving the queue
mechanics separately from the sandbox keeps each hard thing isolated.

## Why a queue at all
See [architecture](../01-architecture.md#why-async-why-not-just-run-the-code-in-the-request).
Short version: security, latency, burst absorption, independent scaling, retries.

## Concepts to internalize
- **Producer** — the API. On submit, it *enqueues* a job `{ submissionId }` and returns
  immediately.
- **Consumer/Worker** — a separate process that *dequeues* jobs and processes them.
- **The job payload should be minimal** — just the `submissionId`. The worker loads
  everything else from the DB (source of truth). Don't stuff source code into the queue.
- **Idempotency** — a job may run more than once (retry after crash). Processing must be
  safe to repeat: e.g. only transition `PENDING → RUNNING → <verdict>`, and re-judging
  should overwrite, not duplicate.

## Steps

### 1. Add BullMQ + a queue connection
- `src/lib/redis.ts` (or a `queue.ts`) creates a BullMQ `Queue` named e.g. `judge` bound
  to `REDIS_URL`.

### 2. Producer: change the submission service
- Replace the Phase-3 stub. Now:
  1. INSERT submission `PENDING`
  2. `queue.add('judge', { submissionId })`
  3. return `202 { submissionId, status: 'PENDING' }`

### 3. Consumer: a temporary processor
- In `apps/worker` (or a temporary script), a BullMQ `Worker` on the `judge` queue that:
  1. loads the submission
  2. sets `RUNNING`
  3. **[still stubbed]** waits a moment, sets `ACCEPTED`
- This proves: submit → Redis → worker → DB update → frontend poll sees it change.

### 4. Configure retries & concurrency
- Set `attempts` + backoff on the job, and `concurrency` on the worker.
- **Why:** transient failures shouldn't lose a submission; concurrency lets one worker
  handle several jobs (and you'll cap it based on sandbox resources in Phase 6).

### 5. Observe it
- Add BullMQ's board or just structured logs. Watch a job move `waiting → active →
  completed`. Kill the worker mid-job and watch the retry.

## Definition of done
- [ ] Submitting enqueues a job and returns instantly (no inline verdict)
- [ ] A separate worker process consumes jobs and updates status async
- [ ] Frontend (unchanged — it already polls) shows the async transition
- [ ] Retries work: a thrown error re-runs the job
- [ ] You can see jobs flowing (logs or board)

## What to learn here
- Producer/consumer decoupling and why the API stays responsive.
- Job design: minimal payload, DB as source of truth.
- Idempotency and retry semantics.
- Concurrency as a tunable knob.

## Pitfalls
- Putting large data (source code, test cases) in the job payload — reference by id.
- Non-idempotent processing that double-counts on retry.
- Sharing one Redis connection incorrectly — follow BullMQ's connection guidance.
- Forgetting to handle the "submission not found" case in the worker.

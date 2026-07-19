# Best Practices

Cross-cutting habits to apply throughout. None of these are optional busywork — each pays
off within a week of adopting it.

## Code organization
- **Layer your backend** (routes → controller → service → data). Business logic lives in
  services, independent of HTTP. See [doc 04](./04-project-structure.md).
- **One responsibility per file/function.** If you struggle to name it, it does too much.
- **Feature modules** over technical folders: group by `problems/`, `submissions/`, not
  `controllers/`, `services/` at the top level.
- **Shared types in one place** (`packages/shared`) so FE/BE never drift.
- **Keep entry files thin** — wiring only.

## Validation & error handling
- Validate every inbound payload at the edge (Zod). Never trust the client.
- One central error middleware; one consistent error shape `{ error: { code, message } }`.
- Fail loud in dev (stack traces), fail safe in prod (no internal leakage).

## Security (this app runs untrusted code — take it seriously)
- Hash passwords (bcrypt/argon2). Never store or log plaintext or hashes.
- JWT in an **httpOnly** cookie; short-ish expiry.
- Authorize, don't just authenticate — check the user is allowed to do *this* action.
- **Rate-limit** auth and submission endpoints (submissions are expensive).
- Sandbox all code execution with every limit in [Phase 6](./guides/phase-6-workers-sandbox.md).
- Secrets only via env; commit a `.env.example`, never a real `.env`.
- Keep dependencies patched.

## Database
- Migrations for every schema change — versioned and committed. Never hand-edit prod.
- Index where you query; measure with `EXPLAIN ANALYZE` before adding speculative indexes.
- Normalize first; denormalize only with a measured reason, and document it.
- Use transactions where multiple writes must succeed together (e.g. accept a submission +
  bump the leaderboard).
- One shared Prisma client instance.

## Testing
- **Unit-test services** (pure logic, no HTTP) — highest value per effort.
- **Integration-test routes** with Supertest against a test database.
- **Test the judge hard:** correct → AC, wrong → WA, infinite loop → TLE, crash → RE. These
  are the behaviors users depend on.
- Aim for meaningful coverage of the submission path, not a coverage percentage.
- Run tests in CI on every push.

## Git & workflow
- Small, focused commits with clear messages (imperative mood: "add submission service").
- Feature branches → PR → CI green → merge. Even solo, PRs make you review your own diff.
- Never commit secrets or `node_modules`. Check `.gitignore` before the first commit.
- Write a real `README` per app: how to run it, env vars, scripts.

## Async & queue
- Minimal job payloads (ids, not blobs); DB is the source of truth.
- Make job processing idempotent — jobs can retry.
- Cap worker concurrency to your host's real capacity.
- Handle poison messages (a job that always fails) — max attempts, then a dead-letter path.

## Observability
- Structured logs (pino) with a **request/correlation id** you can follow from API into the
  worker — so you can trace one submission end to end.
- Health endpoints on api + worker.
- Watch queue depth — a growing backlog means workers can't keep up.

## Learning discipline (your stated goal)
- **Understand before you type.** For each doc/model/route, be able to explain *why*.
- **One vertical slice first**, then widen ([roadmap](./05-roadmap.md)).
- After each phase, write a short note: what you built, what surprised you, what you'd do
  differently. That reflection is where the skill actually sticks.
- When stuck, form a hypothesis and test it — don't paste-and-pray.

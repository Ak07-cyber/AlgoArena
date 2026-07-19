# Phase 3 — Backend API (CRUD + Auth)

**Goal:** a real REST API with auth, validation, and clean layering. **The judge is
stubbed** this phase — a submission is saved `PENDING` and immediately faked to
`ACCEPTED`. Real execution comes in Phase 6.

## Build order within the phase

### 1. App skeleton & middleware
- `app.ts`: JSON body parsing, CORS, request logging (pino), and — mounted **last** — a
  central error handler.
- **Why central error handling:** controllers `throw`, one middleware turns errors into a
  consistent JSON shape (`{ error: { code, message } }`). No `try/catch` sprawl.

### 2. Validation helper (Zod)
- A `validate(schema)` middleware that parses `req.body`/`params`/`query` and 400s on
  failure. Each module defines its schemas in `*.schema.ts`.
- **Why validate at the edge:** never let unvalidated data reach services or the DB. One
  Zod schema also gives you the TypeScript type for free.

### 3. Auth module (do this first — everything else needs `req.user`)
- **Register:** validate → check email/username unique → **hash password** with
  bcrypt/argon2 (never store plaintext) → create user → return safe fields (no hash).
- **Login:** find user → `compare` password → issue a **JWT** (store in an httpOnly
  cookie; it can't be read by JS → mitigates XSS token theft).
- **`auth` middleware:** verify JWT → attach `req.user` → reject with 401 if missing/bad.
- **Why hashing + JWT:** passwords must be irreversible; JWTs let the API stay stateless
  (no server session store) — each request carries its own proof of identity.

### 4. Problems module (mostly reads)
- `GET /problems` — list with filters (`difficulty`, `tag`) + pagination (`take`/`skip` or
  cursor). **Always paginate list endpoints** — never return an unbounded set.
- `GET /problems/:slug` — detail incl. **sample** test cases only (hide the rest).
- (Admin) `POST /problems` — create; guard with a role check. Optional for v1.

### 5. Submissions module (the important one)
- `POST /submissions` — the flow:
  1. `auth` (must be logged in)
  2. validate `{ problemId, language, sourceCode }`
  3. confirm the problem exists & language is allowed
  4. `INSERT` submission `status = PENDING`
  5. **[stub]** set it to `ACCEPTED` right away (Phase 5 replaces this with an enqueue)
  6. respond `202` with `{ submissionId, status }`
- `GET /submissions/:id` — status + result (this is what the frontend polls).
- `GET /submissions?mine=true` — the user's history, paginated.

### 6. Wire the layers
Keep the [layering](../04-project-structure.md#the-layering-and-why) strict:
`routes → controller → service → prisma`. Services never touch `req`/`res`; controllers
never touch Prisma.

## Definition of done
- [ ] Register + login return/set a working token
- [ ] Protected routes reject unauthenticated requests (401)
- [ ] Problem list filters + paginates
- [ ] Submitting saves a row and returns a (stubbed) verdict
- [ ] Every route validates input; errors come back in one consistent shape
- [ ] You tested the happy + sad paths in Postman/curl

## What to learn here
- Password hashing, JWT, httpOnly cookies, and *why* each.
- Middleware composition and the request lifecycle.
- Separation of concerns across route/controller/service.
- Pagination and not-trusting-input as defaults.

## Pitfalls
- Returning `passwordHash` in any response — strip it (Prisma `select`).
- Doing auth logic in controllers — keep it in middleware + service.
- Putting business logic in routes — routes only wire.
- Skipping validation "for now" — it never gets added later. Do it from route one.

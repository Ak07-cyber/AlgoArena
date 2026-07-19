# Phase 2 — Database & Prisma

**Goal:** the schema from [doc 02](../02-database-schema.md) is migrated and seeded, and
you can query it.

## Steps & reasoning

### 1. Install & init Prisma
- Add `prisma` (dev) + `@prisma/client` in `apps/api`.
- `npx prisma init` creates `prisma/schema.prisma` and wires `DATABASE_URL`.

### 2. Write the schema — deliberately
- Type out the models from [doc 02](../02-database-schema.md) **one at a time**, and for
  each, say aloud what it represents and why each field/index exists.
- Start smaller if you like: `User`, `Problem`, `TestCase`, `Submission`. Add `Tag`,
  `ProblemTag`, `LeaderboardEntry` next.

### 3. First migration
- `npx prisma migrate dev --name init`.
- Open **Prisma Studio** (`npx prisma studio`) and look at your empty tables — seeing them
  makes the schema concrete.
- **Why migrations (not `db push`)?** Migrations are versioned, reviewable SQL you commit.
  They're how schema changes ship safely to prod. `db push` is fine for throwaway
  prototyping only.

### 4. A single Prisma client instance
- `src/lib/prisma.ts` exports one `PrismaClient`. **Why:** each client opens a connection
  pool; creating many exhausts DB connections. One shared instance is the norm.

### 5. Seed data
- `prisma/seed.ts`: create 2 users, 3–5 classic problems (Two Sum, FizzBuzz, Reverse
  String…), each with 2–4 test cases and a couple of tags.
- Wire it via `prisma.seed` in `package.json` so `npx prisma db seed` works.
- **Why seed:** you need realistic data to build the API and UI against, and to practice
  queries.

### 6. Practice queries (the actual learning)
Write throwaway scripts using Prisma to answer:
- "All EASY problems tagged `arrays`, paginated." (relations + filtering + `take/skip`)
- "Has user X solved problem Y?" (uses your `(userId, problemId)` index)
- "Top 10 users by score." (uses the `totalScore` index)
- Run `EXPLAIN ANALYZE` on the leaderboard query in `psql`; add/remove the index and
  compare plans.

## Definition of done
- [ ] Migration applied; tables exist
- [ ] Seed populates users, problems, test cases, tags
- [ ] You can run 3+ non-trivial queries through Prisma
- [ ] You've looked at one `EXPLAIN ANALYZE` output

## What to learn here
- Migrations vs push; why versioned schema matters.
- Connection pooling and why one client instance.
- How Prisma models relations and M:N join tables.
- Reading a query plan and what an index does to it.

## Pitfalls
- Editing the DB by hand and drifting from migrations — always change the schema + migrate.
- Forgetting `onDelete` behavior — deleting a problem may orphan or cascade; decide on
  purpose (see [doc 02](../02-database-schema.md#6-ondelete-cascade)).

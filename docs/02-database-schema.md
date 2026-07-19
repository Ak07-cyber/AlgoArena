# 02 — Database Schema

This is the **centerpiece** of the project. Spend real time here — a good schema makes the
backend easy and a bad one makes it miserable. This doc gives you the entities, the
relationships, the reasoning, and a Prisma schema you can type out and understand.

> The Prisma schema below is a **design to understand and re-type**, not to paste blindly.
> Read the reasoning for each decision before you commit it.

---

## Entities & relationships (the mental model)

```
User ──1:N── Submission ──N:1── Problem ──1:N── TestCase
 │                                  │
 │                                  └──M:N── Tag        (via ProblemTag)
 └──1:1── LeaderboardEntry (or derived via aggregation)
```

Core nouns:

- **User** — someone who solves problems.
- **Problem** — a coding challenge (title, statement, difficulty, constraints).
- **TestCase** — input/expected-output pairs for a problem (some hidden, some sample).
- **Tag** — category/topic ("arrays", "dp", "graphs"). Many-to-many with Problem.
- **Submission** — one attempt by a user on a problem, with a verdict.
- **LeaderboardEntry** — ranking data (may be a table or a materialized view).

---

## Relationship reasoning

| Relationship | Type | Why |
|--------------|------|-----|
| User → Submission | 1:N | A user makes many submissions; each submission has one author |
| Problem → Submission | 1:N | A problem receives many submissions |
| Problem → TestCase | 1:N | A problem has many test cases; a test case belongs to one problem |
| Problem ↔ Tag | M:N | A problem has many tags; a tag applies to many problems → needs a **join table** (`ProblemTag`) |
| User → LeaderboardEntry | 1:1 | One aggregate ranking row per user (or compute on the fly) |

**Why a join table for Problem↔Tag?** Relational DBs can't store a list in a column
cleanly. The M:N is modeled as two 1:N relationships through a `ProblemTag` bridge table.
Prisma can do this implicitly, but modeling it explicitly teaches you what's really
happening and lets you add columns later (e.g. `addedAt`).

---

## Enums

Model these as enums so bad values can't enter the DB:

- `Difficulty`: `EASY | MEDIUM | HARD`
- `SubmissionStatus`: `PENDING | RUNNING | ACCEPTED | WRONG_ANSWER | TIME_LIMIT_EXCEEDED | MEMORY_LIMIT_EXCEEDED | RUNTIME_ERROR | COMPILATION_ERROR`
- `Language`: `PYTHON | JAVASCRIPT | CPP | JAVA | GO` (start with one, e.g. `PYTHON`)

---

## Prisma schema (design reference)

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ─────────────────────────── Enums ───────────────────────────
enum Difficulty {
  EASY
  MEDIUM
  HARD
}

enum SubmissionStatus {
  PENDING
  RUNNING
  ACCEPTED
  WRONG_ANSWER
  TIME_LIMIT_EXCEEDED
  MEMORY_LIMIT_EXCEEDED
  RUNTIME_ERROR
  COMPILATION_ERROR
}

enum Language {
  PYTHON
  JAVASCRIPT
  CPP
  JAVA
  GO
}

// ─────────────────────────── User ───────────────────────────
model User {
  id           String       @id @default(cuid())
  email        String       @unique
  username     String       @unique
  passwordHash String                              // NEVER store plaintext
  role         String       @default("USER")       // USER | ADMIN (enum later)
  createdAt    DateTime     @default(now())
  updatedAt    DateTime     @updatedAt

  submissions  Submission[]
  leaderboard  LeaderboardEntry?

  @@index([username])
}

// ─────────────────────────── Problem ─────────────────────────
model Problem {
  id           String       @id @default(cuid())
  slug         String       @unique               // url-friendly: "two-sum"
  title        String
  description  String                              // markdown statement
  difficulty   Difficulty
  timeLimitMs  Int          @default(2000)         // per-test-case time budget
  memLimitMb   Int          @default(256)
  createdAt    DateTime     @default(now())
  updatedAt    DateTime     @updatedAt

  testCases    TestCase[]
  submissions  Submission[]
  tags         ProblemTag[]

  @@index([difficulty])
}

// ─────────────────────────── TestCase ────────────────────────
model TestCase {
  id             String   @id @default(cuid())
  problemId      String
  input          String                             // stdin fed to the program
  expectedOutput String
  isSample       Boolean  @default(false)           // sample = shown to user
  orderIndex     Int      @default(0)

  problem        Problem  @relation(fields: [problemId], references: [id], onDelete: Cascade)

  @@index([problemId])
}

// ─────────────────────────── Tag / ProblemTag (M:N) ──────────
model Tag {
  id       String       @id @default(cuid())
  name     String       @unique                     // "arrays", "dynamic-programming"
  problems ProblemTag[]
}

model ProblemTag {
  problemId String
  tagId     String

  problem   Problem @relation(fields: [problemId], references: [id], onDelete: Cascade)
  tag       Tag     @relation(fields: [tagId], references: [id], onDelete: Cascade)

  @@id([problemId, tagId])                           // composite PK prevents dupes
  @@index([tagId])
}

// ─────────────────────────── Submission ──────────────────────
model Submission {
  id         String           @id @default(cuid())
  userId     String
  problemId  String
  language   Language
  sourceCode String
  status     SubmissionStatus @default(PENDING)
  runtimeMs  Int?                                    // null until judged
  memoryKb   Int?
  createdAt  DateTime         @default(now())

  user       User             @relation(fields: [userId], references: [id], onDelete: Cascade)
  problem    Problem          @relation(fields: [problemId], references: [id], onDelete: Cascade)

  @@index([userId])
  @@index([problemId])
  @@index([status])                                  // workers query PENDING quickly
  @@index([userId, problemId])                       // "has this user solved X?"
}

// ─────────────────────────── Leaderboard ─────────────────────
model LeaderboardEntry {
  id            String   @id @default(cuid())
  userId        String   @unique
  problemsSolved Int     @default(0)
  totalScore    Int      @default(0)
  updatedAt     DateTime @updatedAt

  user          User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([totalScore])                              // ORDER BY totalScore DESC
}
```

---

## Design decisions worth understanding

### 1. Why `cuid()` ids instead of auto-increment ints?
Sequential integer ids leak information (how many users you have) and are guessable in
URLs. `cuid()`/`uuid` are collision-resistant and safe to expose. Trade-off: slightly
larger, not sortable by creation time — that's why we keep `createdAt`.

### 2. Why store `passwordHash`, never a password?
You **hash** passwords with bcrypt/argon2 (see backend guide). The DB should never be able
to reveal a user's password even if leaked. This is non-negotiable.

### 3. Why a separate `TestCase` table (not JSON on Problem)?
Separate rows let you: paginate/stream test cases, mark some as `isSample`, and add
per-case metadata later. A JSON blob is convenient but opaque to queries and grows
unwieldy. Relational-first teaches you more here.

### 4. Indexing strategy — the part people skip
Indexes speed up reads at the cost of slower writes and disk. Add them where you actually
query:
- `Submission.status` — the worker constantly asks "any PENDING work?"
- `Submission(userId, problemId)` — "has this user solved this problem?" (leaderboard,
  UI "solved" checkmark).
- `LeaderboardEntry.totalScore` — the leaderboard is `ORDER BY totalScore DESC`.
- Unique constraints (`email`, `username`, `slug`) are indexes *and* correctness guards.

**Exercise:** after seeding, run `EXPLAIN ANALYZE` on your leaderboard query with and
without the `totalScore` index and watch the plan change. That's the lesson.

### 5. Normalize first, denormalize deliberately
`LeaderboardEntry.problemsSolved` is **denormalized** — you *could* compute it by counting
distinct accepted submissions every time, but that's expensive on every page load. So you
cache it and update it when a submission is accepted. Rule: normalize by default;
denormalize only when you've measured a real read cost, and document why (like this).

### 6. `onDelete: Cascade`
If a problem is deleted, its test cases and submissions go with it. Decide these delete
semantics *on purpose* — cascading is right for owned children, but you might prefer to
**soft-delete** problems (an `isArchived` flag) so historical submissions survive. Think
about it.

---

## Things to extend later (don't build now)
- `Submission` → per-test-case results table (which case failed, its runtime).
- `Contest`, `ContestProblem`, `ContestParticipant` for timed competitions.
- Soft deletes / audit columns.
- Full-text search on problem descriptions (Postgres `tsvector`).

---

## Your exercises for this doc
1. Draw the ER diagram by hand before typing the schema.
2. For each `@@index`, write the query it accelerates.
3. Decide: is `LeaderboardEntry` a table or a materialized view? Justify it.
4. Run a migration, seed 3 problems + test cases, and query them via Prisma Studio.

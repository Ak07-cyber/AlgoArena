# 00 — Project Overview

## What we're building

**AlgoArena** — a coding-practice platform in the spirit of LeetCode. Users register,
browse categorized problems, write solutions in an in-browser editor, submit them, and
get back a verdict (Accepted / Wrong Answer / TLE / Runtime Error) after their code runs
against hidden test cases in a sandbox. A leaderboard tracks progress.

## Why we're building it

This is a **skills project**, not a startup. The goal is to understand the *end-to-end*
lifecycle of a non-trivial system:

- Designing a **relational schema** that is efficient and scalable (the centerpiece).
- Building a clean **REST API** with auth, validation, and clear boundaries.
- A **responsive frontend** that talks to that API.
- An **asynchronous job pipeline** (queue + workers) — because running untrusted code
  synchronously inside your API is both slow and dangerous.
- A **secure sandbox** for executing untrusted user code.
- Real **deployment**, testing, and code-organization practice.

## Learning objectives (concrete)

By the end you should be able to explain and implement:

- [ ] Normalized schema design + when to denormalize (e.g. cached submission counts)
- [ ] Indexing strategy and how to reason about query cost
- [ ] JWT/session auth and password hashing done correctly
- [ ] Layered backend architecture (routes → controllers → services → data)
- [ ] Input validation and error handling as first-class concerns
- [ ] Producer/consumer decoupling with a message queue
- [ ] Process isolation & resource limits for untrusted code
- [ ] Containerization and a basic CI/CD pipeline

## Scope

### In scope (v1)
- Email/password auth (JWT), user profiles
- Problems with difficulty, tags/categories, and test cases
- In-browser code editor + submission flow
- Async judging pipeline with a real sandbox
- Submission history per user
- A leaderboard

### Out of scope (v1 — note for later)
- Contests / timed competitions
- Real-time collaborative editing
- Discussion forums, editorials, comments
- Payment / premium tiers
- Multi-region scaling

Keeping v1 tight is deliberate — you learn more by finishing a small vertical slice than
by half-building a large one.

## Guiding principle

> Build **one thin vertical slice** end-to-end first (one problem, one language, one
> submission path), then widen it. Don't build the whole database, then the whole
> backend, then the whole frontend — you won't see it work until the very end, and
> integration bugs pile up. See the [Roadmap](./05-roadmap.md).

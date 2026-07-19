# Phase 4 — Frontend (Next.js)

**Goal:** a usable UI over the real API. Verdicts are still stubbed (Phase 3) — that's
fine, the UI treats the flow as if it were real (submit → poll → show verdict).

## Build order

### 1. API client layer
- `src/lib/api.ts` — one typed `fetch` wrapper: base URL from env, sends credentials
  (cookie), throws on non-2xx with a parsed error. **Why:** all network logic in one place;
  components never call `fetch` raw.
- Import shared types from `packages/shared` so FE and BE agree on shapes.

### 2. Auth pages & session
- `login` / `register` forms → call the API → cookie is set by the server.
- A way to know "am I logged in?" (e.g. a `GET /me` call, or read a lightweight user
  context). Redirect guests away from protected pages.

### 3. Problem list (`/problems`)
- Server-fetch the list (Next.js Server Component or `fetch` in a server context) for a
  fast first paint + SEO.
- Filters for difficulty and tag; pagination controls.

### 4. Problem detail + editor (`/problems/[slug]`)
- Render the markdown statement and sample test cases.
- **Monaco editor** for code input + a language selector.
- A **Submit** button → `POST /submissions` → get `submissionId`.

### 5. Submission result flow
- `useSubmission(id)` hook: poll `GET /submissions/:id` every ~1s until status is terminal
  (ACCEPTED/WA/…). Show a spinner while `PENDING/RUNNING`.
- **Why polling first:** simplest correct approach. You can upgrade to Server-Sent Events
  or WebSockets later for push updates — note it, don't build it yet.

### 6. Leaderboard (`/leaderboard`)
- Fetch top users by score; simple table. Server-rendered.

## Definition of done
- [ ] Register/login works against the real API; session persists
- [ ] Problem list renders with filters + pagination
- [ ] Problem page shows statement + working Monaco editor
- [ ] Submitting shows a live-updating status that lands on a verdict
- [ ] Leaderboard renders
- [ ] You can demo the whole app in a browser

## What to learn here
- Server vs client components; where data fetching belongs in Next.js.
- Managing async UI state (loading / success / error) cleanly.
- Keeping one typed API boundary instead of scattered fetches.
- Why polling is a fine v1 and when you'd reach for SSE/WebSockets.

## Pitfalls
- Storing JWT in `localStorage` — prefer the httpOnly cookie from the backend (XSS-safer).
- Fetching in client components when a server component would be faster + simpler.
- Polling forever — stop once the status is terminal.
- Hardcoding the API URL — use `NEXT_PUBLIC_API_URL`.

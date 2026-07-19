# Phase 6 — Workers & Sandbox (the hard, fun part)

**Goal:** actually execute untrusted user code, safely, and produce a real verdict. This is
the most security-sensitive and most educational part of the project.

> **Threat model:** the code you run is *hostile by assumption*. It may try to fork-bomb,
> read the filesystem, exfiltrate data over the network, run forever, or exhaust memory.
> Your sandbox must make all of that harmless.

## The judging algorithm (conceptually)
```
for the submission:
  fetch source code + the problem's test cases + limits
  for each test case:
    run the code in an isolated container, feeding `input` as stdin
    capture stdout, exit code, wall time, memory
    if it exceeded time      → TIME_LIMIT_EXCEEDED (stop)
    if it exceeded memory    → MEMORY_LIMIT_EXCEEDED (stop)
    if it crashed (exit ≠ 0) → RUNTIME_ERROR (stop)
    if stdout != expected    → WRONG_ANSWER (stop)
  if all test cases passed   → ACCEPTED
write status + max runtime + max memory back to the DB
```
(Compilation errors for compiled languages → `COMPILATION_ERROR` before running any case.)

## Sandbox: how to isolate with Docker

Run each submission in a throwaway container built from a minimal language image. Apply
**every** limit below — each closes a specific attack:

| Control | Docker mechanism | Stops |
|---------|------------------|-------|
| No network | `--network none` | Data exfiltration, calling home |
| Memory cap | `--memory 256m --memory-swap 256m` | Memory exhaustion |
| CPU cap | `--cpus 1` | CPU hogging |
| Wall-clock timeout | your own timer → `docker kill` | Infinite loops (TLE) |
| Process cap | `--pids-limit 64` | Fork bombs |
| Read-only FS | `--read-only` + a small `tmpfs` for scratch | Persisting/altering files |
| Non-root user | `--user` a non-root uid (also in the image) | Privilege escalation |
| Drop capabilities | `--cap-drop ALL` | Kernel-level tricks |
| No new privileges | `--security-opt no-new-privileges` | setuid escalation |
| Auto-remove | `--rm` | Leftover containers |

**Two container strategies** (pick one):
1. **One container per test case** — simplest, cleanest isolation, more overhead. Good to
   start.
2. **One container per submission**, loop test cases inside — faster, but you manage
   per-case timing yourself. Optimize toward this later.

> **Do not** mount the Docker socket into anything user-facing, and **never** run user
> code as root or on the host network. If you outgrow Docker's isolation, the next step up
> is a stronger runtime like **gVisor** or **Firecracker** microVMs — note it as a future
> upgrade; Docker with the flags above is a solid learning baseline.

## Steps

### 1. Build sandbox image(s)
- Start with **one language** (Python). A minimal image with the interpreter, a non-root
  user, and no extras. Keep it small.

### 2. The runner
- A function `run(sourceCode, input, limits) → { stdout, exitCode, timedOut, memory }`.
- It writes the code to a temp file, starts the container with the flags above, pipes
  `input` to stdin, enforces a wall-clock timeout in your own code (kill the container if
  exceeded), and captures output.
- Node: use `dockerode` or spawn the `docker` CLI. Go: the official Docker SDK or
  `os/exec`.

### 3. The verdict comparator
- Normalize output (trim trailing whitespace/newlines — decide your rule and be
  consistent) and compare to `expectedOutput`.
- Map the run result to a `SubmissionStatus`.

### 4. Wire into the Phase-5 worker
- Replace the stubbed processor: `PENDING → RUNNING → run all cases → real verdict`.
- Record max runtime and memory across cases.

### 5. Harden
- Timeouts actually kill containers (test with a `while True: pass` submission).
- Fork bomb test (`--pids-limit` holds).
- Compile-error path for when you add compiled languages.
- Concurrency: cap worker concurrency to what your host's CPU/RAM can safely run in
  parallel (each job spins a container).

## Definition of done
- [ ] A correct Python solution → **ACCEPTED**
- [ ] A wrong solution → **WRONG_ANSWER**
- [ ] `while True: pass` → **TIME_LIMIT_EXCEEDED** (container is killed, worker survives)
- [ ] Code that crashes → **RUNTIME_ERROR**
- [ ] A fork bomb / big allocation does **not** take down your machine
- [ ] Real runtime/memory stored on the submission
- [ ] **The full vertical slice is now real** 🎉

## What to learn here
- OS-level isolation: namespaces, cgroups, capabilities — what Docker actually gives you.
- Resource limiting and enforcing timeouts on child processes.
- Designing around a hostile threat model.
- Why untrusted execution is a *separate service*, never inside your API.

## Pitfalls
- Trusting Docker's defaults — the *default* container is **not** locked down; you must add
  the flags.
- Timeout in code but not killing the container → zombie containers pile up.
- Comparing output without normalizing whitespace → spurious WAs.
- Running the worker itself as root with socket access — minimize its privileges too.
- Unbounded concurrency → your host OOMs. Cap it.

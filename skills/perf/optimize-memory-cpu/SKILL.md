---
name: optimize-memory-cpu
description: >
  Lowers application RAM and CPU: isolates the busy layer, profiles hot code,
  optimizes prefork CoW and lazy imports, sizes workers and threads, separates
  allocator fragmentation from true leaks via heap diffs and PSS curves, and
  replaces slow subsystems parity-first. Use for "high memory usage", "memory
  leak", "RAM keeps growing", "high CPU", "slow startup", or "how many workers
  should we run". Not for frontend jank (use optimize-frontend) or queue
  settings (use optimize-background-jobs).
license: MIT
metadata:
  author: Ajaneeshwar
  version: "1.0.0"
---

# Optimize memory and CPU

**Minimum measurement rule (if `perf-baseline` is not installed):** run ≥ 3 A/A repeats on the unchanged commit to set the noise floor `max(spread %, 5%)`, interleave base vs head runs on the same host and data, and cite the exact command + committed results file (write `not measured` if skipped).

## 1. Find the busy layer first

Under load, read CPU per service alongside a trace before profiling app code:
- Database saturated while app CPU sits low → `optimize-database`.
- Requests blocked on outbound third-party HTTP APIs → `optimize-api` (Outbound calls).
- Requests blocked on LLM providers → `optimize-llm-cost`.

Profile the app process only once you confirm the app itself is burning CPU:

| Runtime | CPU profilers |
|---|---|
| Python | `py-spy record`, `cProfile` |
| Node | `--cpu-prof`, Chrome DevTools / `0x` |
| Go | `pprof`, `go test -bench -benchmem` + `benchstat` |
| JVM | JFR (built-in, try first), `async-profiler` |
| Ruby | `rbspy`, `vernier`, `stackprof` |
| .NET / Native | `dotnet-trace`, `perf` / eBPF |

Common CPU sinks: regex compiled inside loops, heavy JSON/log formatting, allocation and GC churn, high password-hash cost on hot paths, per-request subprocess spawns (move in-process parity-first), and blocking calls on an async event loop.

## 2. Startup, prefork CoW, and lazy imports

1. Measure cold **PSS** (total across workers) and time-to-ready.
2. Profile boot imports (`python -X importtime -c "import app"`, Node `--cpu-prof` on boot).
3. Lazy-load heavy modules used only by rare routes (PDF, media, large schemas, ML SDKs) — **except under prefork servers** (`gunicorn --preload`, Puma `preload_app!`, Unicorn), where modules loaded before fork are shared copy-on-write and lazy-loading duplicates them in every worker.
   - For prefork Python apps, test `--preload` + `gc.freeze()` before fork and measure **total PSS across all workers** (never sum `VmRSS`, which double-counts shared pages).

Lazy loading moves allocation to first use, so RAM climbs after start — that is **warm-up**, not a leak.

## 3. Concurrency and worker sizing

- Size workers and threads from measured CPU and I/O wait (gunicorn workers × threads, uvicorn, Puma, Node cluster).
- Set worker counts explicitly against container CPU quotas (not host CPUs); on Go < 1.25, set `GOMAXPROCS`.
- Size each process's DB pool for the concurrent workers/requests holding a DB connection, staying within the DB `max_connections` budget (`optimize-database`).
- Enforce timeouts and concurrency limits on outbound calls (`optimize-api`) so slow upstreams cannot pile up memory and threads.

## 4. Allocator fragmentation vs real leaks

Before chasing a leak, check **allocator fragmentation** — the #1 phantom "leak" in Python and Ruby where heap diffs stay flat while RSS/PSS climbs:
- Test `MALLOC_ARENA_MAX=2` or switching to `jemalloc` (Linux glibc arenas retain freed memory per thread).

If heap objects themselves grow, inspect for:
- module-level maps/dicts keyed by call, session, or user;
- caches missing max size (LRU) or TTL;
- event listeners registered without cleanup;
- untracked background tasks holding references.

Diff two heap snapshots taken hours apart under steady traffic:

| Runtime | Heap snapshot tool |
|---|---|
| Python | `tracemalloc`, `memray` |
| Node | V8 heap snapshots (`--heap-prof` / `.heapsnapshot`) |
| Go | `go tool pprof -base` |
| JVM | JFR / `jmap` + Eclipse MAT |

Use `--max-requests` (+ jitter) or `--max-tasks-per-child` only as temporary containment while fixing the root cause.

## 5. Prove stability at matched uptime

Use existing cluster/APM metrics or `perf-baseline` **long-run mode** (sampling PSS on Linux via `/proc/<pid>/smaps_rollup` across all worker PIDs, or container working set, every 10 min for ≥ 24 h).

- Compare releases at **matched uptime (1 h, 6 h, 24 h)** — never right after a restart.
- **Leak verdict rule:** compute memory slope per 1,000 requests after the warm-up plateau across the **6 h → 24 h** window at comparable traffic. A fix without a before → after curve is still a hypothesis.

## 6. Parity-first subsystem replacement

When replacing a slow subprocess or legacy module:
1. Capture legacy outputs as golden fixtures across a wide input grid.
2. Implement the replacement and diff outputs across the full grid.
3. Mutate one fixture to prove the parity test fails on regressions.
4. Delete the old code only after parity is green.

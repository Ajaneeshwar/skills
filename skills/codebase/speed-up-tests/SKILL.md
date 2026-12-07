---
name: speed-up-tests
description: >
  Makes a test suite green, fast, and trustworthy without cutting coverage:
  profiles slowest tests, root-causes flaky tests, speeds up fixtures and
  auth/DB setup, parallelizes runs with per-worker databases, and tunes
  throwaway test DBs. Use for "tests are slow", "flaky tests", "CI takes too
  long", "parallelize pytest/jest/vitest", or "make the branch green".
license: MIT
metadata:
  author: Ajaneeshwar
  version: "1.0.0"
---

# Speed up tests

Speed up the suite without deleting or weakening coverage.

## 1. Green first, then profile the slowest tests

1. Fix failing tests on the integration branch first (could be a stale expectation, real bug, or environment/infra failure). Never skip, delete, or weaken tests to reach green — removing any test requires a named human approver.
2. **Profile slowest tests before guessing:**
   - Python: `pytest --durations=25`
   - Go: `go test -json ./...` (sort by elapsed)
   - JS/TS: Jest/Vitest slow-test reporter or `--reporter=verbose`
   - Ruby: `rspec --profile 25`

## 2. Treat flaky tests as bug reports

Triage in order of frequency before adding retries:
1. **Order dependence & shared state:** run in random order (`pytest-randomly`, RSpec `--order random`, Go `-shuffle=on`) to expose leaking globals, caches, or DB rows.
2. **Fixed sleeps:** replace `sleep(...)` with deterministic polling/wait conditions and explicit timeouts.
3. **Wall-clock dependence:** inject a controllable clock so tests stop breaking across time-zone midnights, month boundaries, or DST.
4. **Slow query plans under contention:** inspect query plans behind timing-out tests and reproduce under a DB CPU cap or 20× loop.
5. **Untracked background tasks:** hold references to spawned tasks and await them before teardown to prevent deadlocks and cross-test writes.

## 3. High-leverage speedups (before adding hardware)

- **Per-test transaction rollback:** wrap tests in a rolled-back DB transaction instead of truncating tables after every test.
- **Session/module-scoped fixtures:** build expensive immutable seed fixtures once per worker instead of per test.
- **Fast password hashing in tests:** lower bcrypt/argon2/PBKDF2 work factor (or use a fast test hasher) in test config — auth-heavy suites often spend 30%+ of CPU hashing test passwords.
- **Fast schema setup:** squash ancient migrations or clone from a pre-migrated template DB.

## 4. Parallelize and shard safely

- **Use built-in per-worker DBs first:** `pytest-django` (`gw0`..`gwN`), Rails `parallelize`, etc. If rolling your own on PostgreSQL, clone a migrated template (`CREATE DATABASE worker_n TEMPLATE base_test`, requiring zero open connections to `base_test`) and drop on exit.
- **Runners & timing-based sharding:** Python `pytest-xdist` (`--dist loadfile`) or `pytest-split`; Vitest (default `forks` pool since v2) / Jest `--maxWorkers`; Go `t.Parallel()`; CI `--shard` balanced by historical timing.
- **Guard parallel traps:** lock/serialize tests mutating cluster-wide state (roles, extensions, shared ports); keep parametrized test IDs deterministic; disable wall-clock property-test deadlines (e.g. Hypothesis `deadline=None`) under CPU contention; raise test DB CPU and `max_connections` before judging speed-up.

## 5. Tune throwaway test databases

Only on ephemeral databases dropped after the suite finishes:
- PostgreSQL: `ALTER DATABASE ... SET synchronous_commit = off`
- MySQL: `innodb_flush_log_at_trx_commit = 2`
- `fsync = off` is server-wide and safe **only** on a disposable container/server instance.

Never enable these on production, staging, or benchmark databases (they hide real write latency).

## 6. Report honestly

Always report **total test count** alongside **wall-clock runtime** (before → after), citing the exact test command and output. Faster runtime from fewer tests is not a speed-up; write **`not measured`** if not run.

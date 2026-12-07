---
name: perf-baseline
description: >
  Builds a reproducible performance baseline, A/A noise floor, regression gate,
  and matched-uptime memory sampler inside the target codebase using existing
  tooling or generated native harnesses. Use before and after any optimization
  to "benchmark this", "is it actually faster", "measure before and after", or
  set up a perf regression check.
license: MIT
metadata:
  author: Ajaneeshwar
  version: "1.0.0"
---

# Performance baseline

**No baseline, no claim.** A baseline is the same measurement on the unchanged commit, with the same data, on the same host.

## 1. Use the codebase's tooling first

Check what the repo already has before generating anything:
- existing load/benchmark suites (k6, Locust, `wrk2`, `hey`, hyperfine, `go test -bench`, `pytest-benchmark`, Vitest/Jest bench, JMH, CI perf jobs);
- existing seeders, factories, observability metrics, and request-timing middleware.

Extend those first so harnesses stay native to the team's stack, auth, and CI. Only when no repeatable harness exists, generate a small, self-contained one inside the target repository in the project's own language.

## 2. Pin start state

Record the base commit SHA and full test counts, including pre-existing failures so they are never hidden or attributed to later changes.

## 3. Seed realistic data at three sizes

Seed **small** (new tenant), **typical**, and **large** (≥ 10× largest tenant or 10× production hot-table rows).
- Estimate required disk space before generating 10× production scale.
- Bulk-load with `COPY`, `generate_series`, or `INSERT ... SELECT` (avoid ORM factory loops).
- Mirror production **skew, cardinality, and NULL rates** on hot columns — uniform random data produces misleading query plans.
- Run `ANALYZE` after seeding, and match key planner settings (`shared_buffers`, `work_mem`, `effective_cache_size`, `random_page_cost`) to production.
- Guard the seeder to refuse any database not marked disposable (`_test` suffix or explicit env flag). Never copy or use customer data. Confirm achieved row counts after seeding.

## 4. Request manifest & per-request counters

Commit a versioned manifest listing realistic session paths (page loads, polls, heavy reads, key writes), optional headers/bodies, test-only role credentials via env vars, and counter header names (`X-DB-Queries`, `X-Cache-Calls`).

Add a test/benchmark-only hook (disabled in production) scoped per request (`ContextVar` / `AsyncLocalStorage` / thread-local — never a global counter that bleeds across concurrent async requests):

| Stack | Per-request counter hook |
|---|---|
| Django | `connection.execute_wrapper` middleware (`CaptureQueriesContext` is test-only) |
| SQLAlchemy | `before_cursor_execute` event |
| Rails | `ActiveSupport::Notifications` (`sql.active_record`) |
| Prisma | `$on("query")` with `log: [{ emit: "event", level: "query" }]` or client extension |
| Node (`pg`/Knex/Drizzle) | query event or client wrapper |
| Go | `pgx.QueryTracer` or `database/sql` wrapper |
| JVM / Hibernate | `datasource-proxy` or `p6spy` (`Statistics` is SessionFactory-wide) |
| Laravel / EF Core | `DB::listen` / `DbCommandInterceptor` |
| MongoDB / DynamoDB / Firestore | driver command monitor / SDK middleware / client wrapper |
| Redis | client command hook / interceptor |

Server-wide stats (`pg_stat_statements`, `performance_schema`, `INFO commandstats`) mix in other sessions; use only as a cross-check with background workers stopped.

## 5. Run passes & A/A noise floor

Benchmark with **production durability settings** (`synchronous_commit=on`, `fsync=on`). Check free RAM/disk, isolate directories/DBs/ports per run, clean up on exit, and warn/abort on noisy-neighbor hosts or high per-run load average. Never load-test production.

- **Warm serial pass:** warmup (≥ 5 calls), then **≥ 100 samples** per request if gating on `p95` (with fewer, e.g. `n=30`, gate on `p50` and report `p95` as informational). Report `p99` only at ≥ 300 samples; otherwise label it `max`. Fail on unexpected HTTP ≥ 400.
- **Open-model concurrency pass:** prefer open-model arrival-rate tools (k6 `constant-arrival-rate`, `wrk2`) over fixed-VU closed loops to avoid coordinated omission. Run the load generator on separate CPUs from the server.
- **A/A noise floor:** run the unchanged base commit **≥ 3 times** back-to-back. Compute per-request floor on the gated statistic (`p50` or `p95`) as `max(observed A/A spread %, 5%)`. Any delta below the noise floor is **unconfirmed**.

## 6. Compare base vs head (schema & regression gate)

Check out base in a temporary `git worktree`. Clone a fresh DB per commit from a seeded template and apply each commit's migrations so schema changes do not skew base vs head. **Interleave runs (`A B A B A B`) by default** to cancel warm-cache and host drift.

Standard results JSON schema:
```json
{
  "manifest_sha256": "<sha256>", "commit": "<sha>", "host": "<id>", "data_size": "large",
  "requests": [
    {"name": "orders_list", "n": 100, "samples_ms": [], "p50_ms": 0, "p95_ms": 0,
     "bytes_median": 0, "counters": {"queries": 0}, "errors": 0}
  ]
}
```

Comparator contract (exit codes: `0` pass, `1` regression, `2` bad/empty input):
1. Print a before → after Markdown table (`request`, `p50`, `p95`, each exact counter, `% change`).
2. Fail (`1`) if `manifest_sha256` differs, any base request disappeared, any exact counter present in base is **missing** in head or exceeds `max(base_val × exact_pct/100, exact_abs)`, or gated latency rises above `threshold_ms = max(base_stat × pct/100, abs_ms)` (with `pct` set above the A/A noise floor).
3. List requests present only in head as `new` without failing.

## 7. Long-run mode (matched-uptime memory sampler)

Use existing time-series metrics first (Prometheus/Grafana, Datadog, CloudWatch, APM). If none exist, generate a small read-only sampler in the repo/host logging `utc_time, target, uptime_seconds, restarts, mem_bytes, note` every 10 min for ≥ 24 h (log failed samples as `ERROR` rows and continue):
- **Docker:** `docker stats --no-stream` (working set) + `docker inspect` (`StartedAt`, `RestartCount`).
- **Kubernetes:** `kubectl top pod --containers` + pod `containerStatuses` (`startedAt`, `restartCount`).
- **VM / forked processes:** sum **PSS** from `/proc/<pid>/smaps_rollup` on Linux (avoids `VmRSS` double-counting shared pages; use `ps -o rss=` on macOS) across **all** matching worker PIDs, explicitly excluding the sampler's own PID.

Compare releases at **matched uptime (1 h, 6 h, 24 h)** — never right after a restart.

## 8. Prove every generated harness works

Before trusting any generated harness, run a quick acceptance check:
- **Comparator:** verify it exits `1` on a mutated fixture with doubled latency and on a fixture with a missing counter, and `2` on empty/invalid JSON.
- **Query counter:** verify `> 0` on a known DB-hitting route and resets cleanly across concurrent requests.
- **Memory sampler:** run a 3-sample smoke check confirming `> 0` target PIDs/containers and non-zero bytes.

## Evidence & anti-fabrication rules

- Every reported number must cite its **exact command**, **data size**, **unit**, **committed results-file path**, and label (`measured`, `estimated`, or `mocked`).
- If a step did not run, write **`not measured`** — never substitute an estimate for a measurement.

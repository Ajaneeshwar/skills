---
name: optimize-background-jobs
description: >
  Cuts idle cost and pickup delay in background workers, queues, and
  schedulers: Postgres FOR UPDATE SKIP LOCKED queues, LISTEN/NOTIFY wake-ups,
  Redis BLMOVE/Streams, SQS long polling, Celery and Sidekiq tuning,
  leader-elected schedulers, and job table retention. Use for "worker is slow to pick
  up jobs", "idle database load", "queue is backing up", or "Celery/Sidekiq
  tuning". Not for general app memory leaks or CPU profiling (use
  optimize-memory-cpu).
license: MIT
metadata:
  author: Ajaneeshwar
  version: "1.0.0"
---

# Optimize background jobs

**Minimum measurement rule (if `perf-baseline` is not installed):** run ≥ 3 A/A repeats on the unchanged commit to set the noise floor `max(spread %, 5%)`, interleave base vs head runs on the same host and disposable DB, and cite the exact command + committed results file (write `not measured` if skipped).

## 1. Measure idle cost and pickup delay

Benchmark against a disposable database with statement stats enabled:
1. Drain any backlog so the queue starts empty.
2. Run `N` idle worker cycles in one process matching production config.
3. Record per cycle: transactions, SQL statements, table scans, and repeated lookups (tenant, settings, config).
4. Enqueue jobs and measure pickup delay (median and max across ≥ 20 samples).

In production, steady reads on job or settings tables while no users are active represent idle cost.

## 2. Queue mechanics by backend

**PostgreSQL table queues**
- Prefer a battle-tested queue library for your stack first (Oban, GoodJob, Solid Queue, River, `graphile-worker`, `pg-boss`) over hand-rolling locking.
- Claim work with `SELECT ... FROM jobs WHERE status = 'pending' ORDER BY run_at LIMIT 1 FOR UPDATE SKIP LOCKED`, backed by a **partial index** on pending rows (`WHERE status = 'pending'`).
- High-churn queue tables bloat fast: tune per-table `autovacuum_vacuum_scale_factor` aggressively and set `fillfactor` (< 100, e.g. 70–85) to encourage HOT updates.
- **Wake on `LISTEN/NOTIFY` with a fallback timer (PG 10+):**
  - Use a statement trigger (`AFTER INSERT ... REFERENCING NEW TABLE AS new_rows FOR EACH STATEMENT`) calling `pg_notify('work', tenant_id)` once per distinct tenant (or a row trigger; PostgreSQL deduplicates identical `(channel, payload)` payloads within one transaction).
  - `LISTEN` on a dedicated **session-mode** connection, debounce (~500 ms), and drain only the notified tenant. Keep a kill-switch flag.
  - **Limits:** `LISTEN` does **not** work through PgBouncer in transaction mode; notifications sent while disconnected are lost (run a full sweep on reconnect + keep a slower fallback timer); `NOTIFY` serializes on a database-wide commit lock, so measure write throughput at peak insert rate.

**Redis**
- Use `BLMOVE` into a processing list (with a stuck-job reaper) or Redis Streams with consumer groups (`XREADGROUP` + `XACK`). Plain `BLPOP` loses jobs if a worker crashes after popping.

**Cloud & message brokers**
- **SQS is pull-based, not push:** enable long polling (`WaitTimeSeconds=20`) — empty short-poll receives are billed. Tune `VisibilityTimeout` > max task runtime.
- **RabbitMQ / Pub/Sub:** RabbitMQ pushes (tune prefetch count); Pub/Sub supports both push and pull. Configure dead-letter queues and explicit ack deadlines on every broker.

## 3. Cut repeated work and queue bloat

- Load tenant/config once per pass, expire on exit, and isolate worker caches from API request state.
- Write healthy heartbeats roughly once a minute, not every loop tick; skip writes when state is unchanged.
- Prune finished job rows on a retention window in indexed batches (or partition drops).
- Enforce **one** active scheduler via leader election or a database advisory lock; remove duplicate cron replicas.
- Set connect, acquire, and execution timeouts on webhook-triggered or external-API jobs.

## 4. Celery, Sidekiq, and worker pools

- **Celery:** default concurrency tracks **host** CPU count rather than the container CPU quota — set concurrency explicitly. Use prefetch `1` with `acks_late` for long/uneven idempotent tasks, and **always set broker `visibility_timeout` above your longest task** (Redis defaults to 1 h; tasks exceeding it get redelivered and run twice!). Expire unread results.
- **Sidekiq:** defaults to a fixed thread count (5 in Sidekiq 7), not host CPU. Ensure the ActiveRecord DB connection pool is at least as large as Sidekiq concurrency.
- Use `--max-tasks-per-child` (or equivalent worker recycle) only as temporary containment while isolating leaks.
- Split slow and fast tasks into separate queues; monitor depth and runtime per queue.

## 5. Report honestly

Only ship a "skip pass if nothing is due" shortcut if you can prove equivalence to the full pass. Report exact measured numbers with command + results file (for example: `pickup 24.4 s → 0.55 s median (n=20), idle transactions −9%`).

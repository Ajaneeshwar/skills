---
name: optimize-database
description: >
  Finds and fixes SQL and NoSQL database bottlenecks (PostgreSQL, MySQL,
  SQLite, MongoDB, DynamoDB, Redis, Firestore): slow query plans, ORM N+1
  queries, collection/table scans, keyset pagination, safe index adds/drops,
  lock timeouts, retention, and connection pools. Use for "slow query", "too
  many queries", "database CPU is high", "N+1", "MongoDB/DynamoDB is slow",
  "add an index", "drop unused indexes", or "this table/collection keeps
  growing". Not for HTTP payload shapes or outbound API calls (use
  optimize-api).
license: MIT
metadata:
  author: Ajaneeshwar
  version: "1.0.0"
---

# Optimize the database

Measure every change on the **large** synthetic data size, running as the application database role so row-level security (RLS) and permission costs are included.

**Minimum measurement rule (if `perf-baseline` is not installed):** run ≥ 3 A/A repeats on the unchanged commit to set the noise floor `max(spread %, 5%)`, interleave base vs head runs on cloned per-commit DBs with production durability settings, and cite the exact command + committed results file (write `not measured` if skipped).

## 1. Find the cost (SQL)

1. **Rank tables** from production stats (read-only):
   ```sql
   SELECT relname, seq_scan, seq_tup_read, idx_scan, n_live_tup,
          pg_size_pretty(pg_total_relation_size(relid)) AS size
   FROM pg_stat_user_tables
   ORDER BY seq_tup_read DESC LIMIT 20;
   ```
   MySQL: `sys.schema_table_statistics`.
   - A small table scanned millions of times points to a per-row lookup.
   - A huge table dominated by one event type points to write amplification.
2. **Rank statements & lock waits:** PostgreSQL `pg_stat_statements` (requires `shared_preload_libraries`; do not enable on production without approval) and `pg_stat_activity.wait_event`; MySQL `sys.statement_analysis` and slow query log.
3. **Inspect plans on the test host:** PostgreSQL `EXPLAIN (ANALYZE, BUFFERS)` (BUFFERS timing needs `track_io_timing`), MySQL 8.0.18+ `EXPLAIN ANALYZE`, MariaDB `ANALYZE FORMAT=JSON`, SQLite `EXPLAIN QUERY PLAN`. Look for sequential scans on large tables, high `loops`, window functions rescanned per row, disk-spilling sorts (tune `work_mem` or eliminate the sort), and JIT overhead on short queries.
   - In production, run plain `EXPLAIN` only — never `ANALYZE`, which executes the statement.
4. **Catch slow plans in tests** with PostgreSQL `auto_explain` or the test DB slow log.

## 2. Fix query patterns (SQL)

- **ORM N+1:** eager-load relations and lock with a query-count test:
  - Django: `select_related` / `prefetch_related` + `assertNumQueries`
  - Rails: `includes` + `strict_loading` + `assert_queries_count` (Rails 7.2+)
  - SQLAlchemy: `selectinload` + `raiseload`
  - Laravel: eager `with(...)` + `Model::preventLazyLoading()`
  - GORM: `Preload`; Prisma: `include` / `select`
  - Hibernate: `JOIN FETCH`, `@EntityGraph`, or `@BatchSize` / `default_batch_fetch_size`
  - EF Core: `Include` / `AsSplitQuery`
- **Keyset pagination over deep `OFFSET`:** seek by `(sort_col, id) > (?, ?)` instead of scanning and discarding thousands of rows.
- **Page first, enrich after:** filter, sort, and `LIMIT` IDs first, then join display columns for those rows only.
- **Once per set, not per row:** use grouped queries, `LATERAL` joins, a CTE over eligible rows, `FILTER` aggregates, or a single window function.
- **Write only on change:** skip `UPDATE`s and audit/event inserts when values did not change.
- **Batch reads:** load permissions, settings, and recipients for a batch in one query.
- **Planner & JIT tuning:** add `CREATE STATISTICS` for correlated columns causing bad row estimates; test `jit = off` for short-query tail spikes; set a per-role `statement_timeout`.

## 3. Add and drop indexes safely

- **Always set `lock_timeout` on DDL:** even a fast migration queues behind a long transaction and blocks all incoming queries. Set `SET lock_timeout = '2s'` and retry in a loop.
- **Adding:** add an index only after a large-seed plan proves the win. Match composite index column order (equality columns first, range/sort last), use partial indexes (`WHERE ...`) for hot subsets, and covering `INCLUDE` columns for index-only scans.
  - PostgreSQL: `CREATE INDEX CONCURRENTLY` outside a transaction (`disable_ddl_transaction!` in Rails, `atomic = False` in Django); drop any `INVALID` index left by a failed build.
  - MySQL: `ALGORITHM=INPLACE, LOCK=NONE`, or `gh-ost` / `pt-online-schema-change` on large tables.
  - Ship a rollback file alongside the migration.
- **Foreign keys:** PostgreSQL does not auto-index foreign keys (parent deletes scan the child); InnoDB indexes them automatically.
- **Dropping:** zero scans only *nominates* an index.
  - Check PG16+ `pg_stat_user_indexes.last_idx_scan` alongside `pg_stat_database.stats_reset` (note: pre-PG15 stats reset on crash), **every read replica**, and a full business cycle (month-end, billing, annual jobs).
  - Keep indexes backing unique/PK constraints, foreign keys, search (GIN, trigram, vector), or seasonal reports.
  - Verify plan impact first: PostgreSQL `hypopg_hide_index` tests plans inside your session; MySQL 8.0+ `ALTER TABLE t ALTER INDEX i INVISIBLE` hides cluster-wide while still maintaining it (note: invisible indexes still enforce uniqueness, and primary keys cannot be hidden).
  - Drop online (`DROP INDEX CONCURRENTLY`) and keep the exact `CREATE INDEX` in a rollback file.

## 4. Table growth and retention

- Ship retention jobs **off by default** with a dry-run count mode run in production first.
- For time-series or append-only tables, **partition and `DETACH` / `DROP PARTITION`** instead of deleting rows.
- When deleting rows: PostgreSQL lacks `DELETE ... LIMIT` — delete via a PK subquery in indexed batches (~1,000 rows) and throttle on replication lag.
- Preserve referenced rows (idempotency keys, audit records, billing/analytics sources).
- Plain `VACUUM` makes space reusable without shrinking files; `VACUUM FULL` locks exclusively; use `pg_repack` to reclaim disk online.

## 5. Connection pools

- Size pools from measured checkout wait, keeping `pool_size × total_processes < max_connections - admin_headroom`.
- Above a few dozen app processes, place PgBouncer or ProxySQL in front of the database. Know PgBouncer transaction-mode limits: no session `SET`, advisory locks, `LISTEN`, or (before PgBouncer 1.21) protocol-level prepared statements.
- Set `idle_in_transaction_session_timeout` so abandoned transactions cannot hold locks or block `VACUUM`.
- **SQLite / Turso:** enable `PRAGMA journal_mode = WAL` and `busy_timeout`; keep write transactions short to avoid single-writer lock contention, and add covering indexes for hot reads.

## 6. NoSQL (MongoDB, DynamoDB, Redis, Firestore)

Apply the same rule — measure at large scale, eliminate scans, project narrow fields, and verify read/write unit cost:

- **MongoDB:**
  - Inspect plans on test data with `.explain("executionStats")` (check `totalDocsExamined` vs `nReturned`; eliminate `COLLSCAN` and in-memory sorts hitting the 32 MB cap).
  - Order compound indexes by **ESR** (**Equality → Sort → Range**); project only needed fields; avoid unbounded growing arrays inside documents.
  - Before dropping an index, check `$indexStats` across all replica-set members, hide it first (`collMod` with `hidden: true`), then drop. Use **TTL indexes** for expiration instead of batch delete loops.
- **DynamoDB:**
  - Replace `Scan` calls with `Query` on partition + sort keys or a GSI; monitor `ConsumedReadCapacityUnits` / `ConsumedWriteCapacityUnits`.
  - Prevent **hot partitions** with high-cardinality partition keys (or write sharding for hot aggregates); narrow reads with `ProjectionExpression` and keep GSI projections minimal (`KEYS_ONLY` / `INCLUDE` over `ALL`).
  - Use native **DynamoDB TTL** (free deletes) for retention, and benchmark On-Demand vs Provisioned + Auto Scaling against traffic shape.
- **Redis:**
  - Inspect `SLOWLOG GET`, `MEMORY USAGE`, and `redis-cli --bigkeys` / `--memkeys` (on a replica if busy).
  - Never run `KEYS *` in production (use `SCAN`); avoid `O(N)` commands on large hashes/sets/lists; pipeline chatty round trips; set explicit TTLs and `maxmemory-policy`.
- **Firestore:**
  - Eliminate whole-collection reads and unbounded realtime listeners; paginate with cursors (`startAfter`), never `offset`.
  - Remember every write bills per indexed field (exempt large unqueried fields/maps from indexing); shard hot counters exceeding ~1 write/sec per document.

## 7. Verification rules

- **Race rewrites:** alternate original and candidate queries in rolled-back transactions with warmup, and verify **identical result sets**.
- **Report latency and load separately:** a lower query count without a latency drop is a capacity/cost win, not a speed-up — label it accurately.
- **Backups:** take a backup with a tested restore before running schema migrations in production.

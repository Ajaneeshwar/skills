---
name: optimize-product
description: >
  Plans and runs a product-wide optimization program: agrees goals and
  boundaries, reads production evidence, ranks real costs, routes each area to
  its specialist skill, and proves every win with labeled before → after
  numbers. Use for "optimize the whole product", "make everything faster and
  cheaper", "where are we wasting time, memory or money", or an optimization
  roadmap. Not for a single slow endpoint, query, or page (go straight to the
  area skill).
license: MIT
metadata:
  author: Ajaneeshwar
  version: "1.0.0"
---

# Optimize a product

This skill is the coordinator. It decides **what** to optimize and in **which order**; the area skills execute:

| Cost found in | Skill |
|---|---|
| Measuring before/after, noise floor, long-run memory | `perf-baseline` (run first) |
| Queries, indexes, ORM N+1, retention, pools | `optimize-database` |
| Payloads, polling, caching, CDN, outbound HTTP calls | `optimize-api` |
| Workers, queues, schedulers | `optimize-background-jobs` |
| Images, containers, Kubernetes limits & throttling | `optimize-containers` |
| RAM, leaks, startup, CPU, concurrency | `optimize-memory-cpu` |
| Bundles, page load, Core Web Vitals | `optimize-frontend` |
| LLM tokens, tools, caching, reasoning cost | `optimize-llm-cost` |
| Cloud bill and infrastructure spend | `optimize-cloud-cost` |
| Dead code, feature flags, duplicates, dependencies | `reduce-codebase` |
| Slow or flaky test suites | `speed-up-tests` |

If a needed specialist skill is not installed, tell the user which skill to install or apply its core read-only audit inline. For a single slow endpoint, page, job, or prompt, skip this skill and go straight to the area skill.

## 1. Agree target and boundaries

Write down before touching code:
- the goal in the owner's words, and any numeric target;
- invariants that must hold: business behavior, auth, tenant isolation, money, audit trails, external contracts;
- every external caller (webhooks, partner APIs, public forms, mobile apps);
- where heavy work may run (production stays read-only until release).

Treat targets like "100× faster" or "cut half the code" as hypotheses, and report the measured ceiling.

## 2. Read production evidence (read-only)

Use the product's existing observability and billing tools first:
- **Traces / APM:** rank endpoints and jobs by **total** time and identify which layer owns it.
- **Database:** largest tables, row counts, sequential scans, slowest and most frequent statements.
- **Caches and queues:** hit ratio, queue depth, task runtime.
- **Compute:** memory and CPU per service over time, plus restart counts.
- **Volume and bill:** last 30 days of requests, jobs, LLM usage, and cloud spend by service.

Run read-only transactions with a short `statement_timeout` and plain `EXPLAIN` (never `ANALYZE` on production). Never load-test production. If traces do not exist, make request timing and per-request query-count logging the first plan item.

## 3. Rank and plan

Rank candidates by total waste:
- total request or job time;
- queries × polls;
- sequential scans × table size;
- memory × replicas;
- tokens × calls;
- monthly cloud spend.

Name the **bottleneck** layer before writing code. Time-box read-only audits to the top 3–5 suspected cost centers rather than auditing all 11 areas blindly. Each audit produces rows of:

> item · root cause · callers · evidence (command + output) · change · expected gain · risk · how to verify

Merge rows into one plan ordered by measured cost, then low risk. Hold any change that removes a feature, persisted data, or a test for explicit owner approval.

## 4. Execute

1. Ship one change per PR, merged serially into one integration branch.
2. Measure every change with `perf-baseline` (or if unavailable, run ≥ 3 A/A repeats on the unchanged commit to set the noise floor `max(spread %, 5%)`, then interleave base vs head runs on the same host and data).
3. Keep only changes that beat the noise floor with tests green — or prove a genuine capacity/cost win (e.g., lower DB CPU or cloud bill) even when p50 latency is flat.
4. Record negative results so nobody repeats failed experiments.

Stop when the target is met or the next candidate's expected gain sits below the noise floor. Move remaining items to backlog.

## 5. Verify and release

Completion requires all five:
1. Full test suites and full benchmark run on the final integration commit.
2. Scorecard (`metric · baseline · after · delta · label · command & results file`) including a **"what did not improve"** section.
3. If shipping schema/data migrations: database backup with a tested restore plus a written rollback plan.
4. Post-deploy memory and latency compared against the previous release at **matched uptime (1 h, 6 h, 24 h)** — never right after a restart.
5. Labelled before → after table included in the release notes.

## Rules

- **Correctness first.** A faster wrong answer is a regression.
- **Judge by the real goal.** Fewer queries or smaller payloads do not count as a speed-up unless end-to-end latency moved; report them honestly as capacity or cost wins when latency stays flat.
- **Anti-fabrication:** every number cites its exact command, data size, unit, results-file path, and label (`measured`, `estimated`, or `mocked`). If unmeasured, write **`not measured`**.
- **Test assumptions.** Treat "reuse what we have", "add a cache", and "switch frameworks" as hypotheses until measured.

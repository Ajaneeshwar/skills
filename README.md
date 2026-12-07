<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.png" />
    <img src="./assets/banner-dark.png" alt="Ajaneeshwar/skills — Agent skills that prove every fix. Engineering skills your codebase loves. No baseline, no claim." width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://skills.sh/Ajaneeshwar/skills"><img src="https://skills.sh/b/Ajaneeshwar/skills" alt="skills.sh installs" /></a>
  &nbsp;
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-181816?style=flat" alt="MIT License" /></a>
</p>

---

**Engineering skills your codebase loves — built around one rule: no baseline, no claim.**

Most coding agents already know indexes, caching, and lazy loading. Their weak point is experimental discipline: benchmarking toy data, calling host noise a speedup, breaking production with unsafe migrations, or letting stale prose pile up in `AGENTS.md`.

These [Agent Skills](https://agentskills.io) by [Ajaneeshwar](https://github.com/Ajaneeshwar) encode senior-engineer measurement, safety gates, and empirical verification for performance, cost, and codebase health — using your repo's own tooling instead of brittle bundled scripts.

## Quick Start

Works with **Claude Code, Codex, Cursor, Devin, Kiro, Windsurf, GitHub Copilot, Gemini CLI, OpenCode**, and any Agent Skills-compatible agent.

### Option A — `npx skills` (recommended)

```sh
# Pick skills interactively
npx skills add Ajaneeshwar/skills

# Install a focused pair (pair any area skill with perf-baseline)
npx skills add Ajaneeshwar/skills --skill perf-baseline optimize-database

# Install all skills
npx skills add Ajaneeshwar/skills --skill '*'

# Preview available skills without installing
npx skills add Ajaneeshwar/skills --list
```

### Option B — `git clone` (no Node or CLI required)

```sh
# Clone once
git clone https://github.com/Ajaneeshwar/skills.git ~/agent-skills

# Install every skill into your agent's skills directory
cp -r ~/agent-skills/skills/*/* ~/.agents/skills/

# ...or install just one skill
cp -r ~/agent-skills/skills/perf/perf-baseline ~/.agents/skills/

# Update later
cd ~/agent-skills && git pull
```

If your agent doesn't read the shared `~/.agents/skills/` folder, use its own directory instead (for example `~/.claude/skills/` for Claude Code, `~/.codex/skills/` for Codex, or `~/.config/opencode/skills/` for OpenCode).

<details>
<summary><strong>Global install, specific agent &amp; updates</strong></summary>

```sh
# Install globally across all repos
npx skills add Ajaneeshwar/skills -g

# Target a specific agent (claude-code, codex, cursor, devin, kiro-cli, windsurf, opencode, ...)
npx skills add Ajaneeshwar/skills -a claude-code

# Update installed skills
npx skills update
```

</details>

## How to Use

Skills activate automatically from plain language — only the matching skill loads into context:

| What you ask | Skill(s) that activate |
|---|---|
| *"This `/orders` endpoint is slow — benchmark and fix it"* | `perf-baseline` + `optimize-database` / `optimize-api` |
| *"Production RAM keeps climbing — leak or warm-up?"* | `perf-baseline` + `optimize-memory-cpu` |
| *"Our Docker image is huge and K8s pods are throttling"* | `optimize-containers` |
| *"Cut our LLM and AWS bill without hurting accuracy"* | `optimize-llm-cost` + `optimize-cloud-cost` |
| *"Our `AGENTS.md` and docs are bloated — prune what doesn't help"* | `prune-agent-context` |
| *"Optimize the whole product end to end"* | `optimize-product` |

## Skills

Organized by category under `skills/`. Every area skill works standalone (with a built-in minimal A/A measurement fallback) and pairs with `perf-baseline` for full regression gating.

### Performance (`skills/perf/`)

| Skill | Focus |
|---|---|
| [`perf-baseline`](./skills/perf/perf-baseline/SKILL.md) | **Proof protocol:** 3-size skewed synthetic seeds, async-safe per-request query counters, ≥3× A/A noise floor, interleaved base-vs-head gate, open-model load, and matched-uptime PSS memory sampler |
| [`optimize-product`](./skills/perf/optimize-product/SKILL.md) | **Whole-product coordinator:** goals, read-only production evidence, cost ranking, time-boxed specialist audits, and release scorecard |
| [`optimize-database`](./skills/perf/optimize-database/SKILL.md) | **SQL &amp; NoSQL** (PostgreSQL, MySQL, SQLite/Turso, MongoDB, DynamoDB, Redis, Firestore): query plans, ORM N+1, scans, keyset pagination, safe index adds/drops (`lock_timeout`, `CONCURRENTLY`, `INVISIBLE`, ESR), retention, and pools |
| [`optimize-api`](./skills/perf/optimize-api/SKILL.md) | Payload shapes, polling loops, conditional `304`s, HTTP/CDN/app caching (`Vary`, tenant keys), serialization, and outbound HTTP pooling &amp; timeouts |
| [`optimize-background-jobs`](./skills/perf/optimize-background-jobs/SKILL.md) | Postgres `FOR UPDATE SKIP LOCKED` &amp; `LISTEN/NOTIFY` limits, Redis `BLMOVE`/Streams, SQS long polling, Celery `visibility_timeout`, Sidekiq pools, and leader-elected schedulers |
| [`optimize-containers`](./skills/perf/optimize-containers/SKILL.md) | Image size, layer cache, BuildKit remote caches, build secrets, memory/PID limits, Node/JVM/Go heap flags, and Kubernetes QoS &amp; CFS throttling |
| [`optimize-memory-cpu`](./skills/perf/optimize-memory-cpu/SKILL.md) | Busy-layer isolation, CPU profilers, prefork CoW &amp; `gc.freeze()`, total **PSS** vs RSS, glibc allocator fragmentation (`MALLOC_ARENA_MAX`/jemalloc) vs leaks, and parity-first rewrites |
| [`optimize-frontend`](./skills/perf/optimize-frontend/SKILL.md) | Production bundle analysis, lazy loading, third-party scripts, boot waterfalls, LCP `fetchpriority`, font metric overrides, and field/scripted INP |

### Cost (`skills/cost/`)

| Skill | Focus |
|---|---|
| [`optimize-llm-cost`](./skills/cost/optimize-llm-cost/SKILL.md) | Provider usage inventory, redacted eval sets with A/A variance &amp; paired tests, reasoning effort, prompt caching vs tool-set tradeoffs, model routing, output caps, and batch APIs |
| [`optimize-cloud-cost`](./skills/cost/optimize-cloud-cost/SKILL.md) | Billing-first waste ranking with mandatory approval gates: rightsizing, Graviton/ARM, NAT/VPC endpoints, `gp2`→`gp3`, log retention, idle non-prod, and commitments after rightsizing |

### Codebase &amp; Context (`skills/codebase/`)

| Skill | Focus |
|---|---|
| [`prune-agent-context`](./skills/codebase/prune-agent-context/SKILL.md) | Audits `AGENTS.md`, `CLAUDE.md`, rules, and docs; moves enforceable rules to lints/types/tests, then runs a blinded pre-registered A/B/C ablation eval to delete prose that doesn't earn its context window |
| [`reduce-codebase`](./skills/codebase/reduce-codebase/SKILL.md) | Retired feature flags, production route-hit logs, dead code/deps, and duplicate consolidation with per-item proof and wave-batched PRs |
| [`speed-up-tests`](./skills/codebase/speed-up-tests/SKILL.md) | Slowest-test profiling, order-randomization flaky triage, fast test password hashing &amp; fixtures, per-worker DBs, and throwaway DB tuning without cutting coverage |

## How It Works

```text
  01. EVIDENCE        02. BASELINE        03. NOISE FLOOR      04. ONE-PR FIX       05. INTERLEAVED A/B     06. PROOF GATE
 ┌────────────┐      ┌────────────┐      ┌───────────────┐    ┌──────────────┐     ┌───────────────────┐   ┌──────────────┐
 │ Read-only  │ ───▶ │ 10× skewed │ ───▶ │ ≥3× A/A runs  │ ─▶ │ One change,  │ ──▶ │ A B A B on cloned │ ─▶│ Command, file│
 │ APM & bill │      │ native run │      │ set the floor │    │ tests green  │     │ per-commit DBs    │   │ & label only │
 └────────────┘      └────────────┘      └───────────────┘    └──────────────┘     └───────────────────┘   └──────────────┘
```

### Design Principles

- **Your repo's tooling first.** No brittle generic scripts that break on cookie auth, GraphQL, gRPC, or your OS. Skills reuse your existing benchmark, profiling, and observability tools first — and generate small native harnesses in your codebase (with mutation/smoke checks) only when needed.
- **No fabricated numbers.** Every figure cites its exact command, data size, committed results file, and label (`measured`, `estimated`, `mocked`, or `not measured`). Lower query, bundle, or token counts without a latency drop are labeled honestly as capacity or cost wins.
- **Hard production guardrails.** No load tests or `EXPLAIN ANALYZE` against production, no customer data in benchmarks or evals, no deleted tests to speed CI, no caches without tenant-safe keys and TTLs, and no cloud stops/deletions without read-only verification and explicit human approval.

## Proof in Practice

Real run of [`prune-agent-context`](./skills/codebase/prune-agent-context/SKILL.md) on a production monorepo with ~1.6 MB of agent-facing text across 97 files (2 real tasks, 3 isolated replicates per condition, pre-registered +2.0-point margin, blinded cross-family judge):

| Condition | Median composite (of 100) | Outcome |
|---|---:|---|
| A — full text (97 files) | 77.5 | Pruned (did not beat B) |
| **B — domain-only** | **82.0** | **Winner (+3.5 over C)** |
| C — minimal root only | 78.5 | Baseline |

Transcript audits confirmed workers rarely opened the extra prose on purpose — moving enforceable rules into lints/tests and deleting the rest improved scores while cutting context overhead.

## License

[MIT](LICENSE) — built by [Ajaneeshwar](https://github.com/Ajaneeshwar).

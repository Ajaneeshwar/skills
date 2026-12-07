---
name: optimize-llm-cost
description: >
  Cuts LLM tokens, latency, and spend without losing accuracy: call-site
  inventory, redacted eval set with A/A noise floor and budgeted live runs,
  prompt caching vs tool-set tradeoffs, reasoning-effort tuning, compact tool
  results, model routing, output caps, retrieval tuning, and history trimming.
  Use for "LLM bill is too high", "the agent is slow", "too many tokens",
  "reduce tool calls", or "is a cheaper model good enough". Not for general
  third-party HTTP APIs (use optimize-api).
license: MIT
metadata:
  author: Ajaneeshwar
  version: "1.0.0"
---

# Optimize LLM cost and latency

## 1. Inventory and usage

1. List every LLM call site in the codebase: trigger/caller, model ID, reasoning/thinking settings, tools/schemas offered, calls per user action, retries, and timeouts.
2. Read the last 30 days of production usage from **provider-reported `usage` logs** (or the provider's count-tokens API): runs, input/cache-write/cache-read/output/reasoning tokens, latency, and billed cost. Treat any local tokenizer estimate (e.g. `tiktoken` on non-OpenAI models) as **`estimated`**. At low volume, optimize latency and accuracy before chasing pennies.

## 2. Build an evaluation set with a noise floor

Build 100–150 cases from real tasks (or extend the repo's eval suite). Each case needs the input, context, expected tool call or answer, and a pass rule.

- **Privacy:** redact all PII and customer secrets before real logs become eval fixtures.
- **Production parity:** run fixtures through the **exact production prompt-shaping, truncation, and tool-formatting code**.
- **Compare three modes:** baseline, candidate, and an oracle (always picks the ideal tool subset) to show the ceiling.
- **Mock vs live runs:** use a mock provider only to validate payloads/schemas. Run live evaluations with a hard spend cap, rate limit below provider quotas, test keys only, and **3 repeats**.
- **Eval noise floor & grading:** run baseline against itself (A/A) to measure eval variance, compare baseline vs candidate with a **paired per-case test** (McNemar or bootstrap), and state the minimum detectable pass-rate shift for your sample size. Validate any LLM-as-judge grader against human-labeled cases.
- **Report:** pass rate, first-tool accuracy, p50/p95 latency (plus TTFT when streaming), token breakdown, and billed cost — tagged `live` or `mocked`, with command + committed results file (discard runs that hit rate limits; write `not measured` if skipped).

## 3. High-leverage levers

- **Reasoning effort / thinking budget:** often the single biggest cost and latency lever on reasoning models. Benchmark lower effort levels on the eval set before changing models.
- **Prompt caching vs dynamic tool subsets (do not let them fight):**
  - Tool definitions sit inside the cached prefix — **changing tools per page breaks prompt caching**. Either keep a **stable tool superset** (so the prefix stays byte-identical and caches cleanly) or use a small fixed core + deferred discovery tool when uncached tool tokens dominate. Measure both on normal traffic!
  - Provider specifics: Anthropic uses explicit cache breakpoints, minimum cacheable lengths, and 5-min / 1-hour TTLs (with a cache-write premium); OpenAI caches prefixes automatically at ≥ 1,024 tokens; Gemini supports implicit and explicit caching. Keep volatile values (timestamps, user names, request IDs) **out** of the cached prefix.
- **Compact tool results:** return only task-relevant fields in one concise block (no duplicated JSON + prose), and paginate long lists.
- **Model routing:** route simpler turns to a cheaper/faster model only after proving accuracy parity on the eval set.
- **Output caps:** set `max_tokens` to observed p99 output + margin. **Warning:** on reasoning models, `max_tokens` often includes reasoning tokens — setting it too low returns truncated or empty answers; never cap below the reasoning budget.
- **Retrieval tuning:** tune `top-k`, chunk size, and reranking against the eval set.
- **History trimming:** summarize or prune stale turns and stop repeating unchanged context every step.
- **Streaming & Batch APIs:** stream interactive turns (TTFT is what users feel); move offline jobs to asynchronous batch APIs (~50% discount on major providers).
- **Drop unused calls:** remove embeddings, classifications, or summaries whose outputs are never consumed.

Full cost formula (use provider pricing dated the day you measure):
```text
cost = uncached_input × input_price
     + cache_write_tokens × cache_write_price
     + cache_read_tokens × cache_read_price
     + (output_tokens + reasoning_tokens) × output_price
```

## 4. Guardrails

- Treat "turn on the router we already have" as a hypothesis — weak routers often hurt accuracy and add latency.
- Fewer tokens per call can add extra round trips; judge by **total turn latency and total cost**.
- Never merge prompt, schema, or reasoning changes without a live-model eval run.
- Only retry timeouts on idempotent calls; require idempotency keys on tool calls with side effects.

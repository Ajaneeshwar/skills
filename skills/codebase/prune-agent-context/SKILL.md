---
name: prune-agent-context
description: Audits unstructured agent-facing text (AGENTS.md, CLAUDE.md, skills, cursor rules, architecture/spec markdown docs), replaces enforceable rules with executable lints, types, or tests, runs a blinded pre-registered A/B/C ablation eval, and deletes prose that does not earn its context window. Use when agent instructions have grown stale or bloated, agents ignore docs, or asked to audit, prune, or empirically test agent docs.
license: MIT
compatibility: Requires git and a coding agent able to run isolated checkouts.
metadata:
  author: Ajaneeshwar
  version: "1.0.0"
---

# Prune Agent Context

Audit all unstructured agent-facing text in the repository, replace as much of it as possible with executable code, types, lints, and tests, then empirically prove what remaining text earns its context window.

Keep all eval scratch files (inventory, protocol, patches, transcripts, judge packets, scores) outside the repo or in a gitignored `ablation/` folder.

## 1. Inventory

1. List every tracked agent-facing doc, rule, config, and skill file (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursorrules`, `.cursor/rules/*`, `.kiro/steering/*`, `.claude/*`, `.codex/*`, `.mcp.json`, skills, lockfiles, `*.md`) with its exact byte size, load class (`always`, `skill`, `config`, `doc`), and inbound link count.
2. Read every file and classify each individual claim into exactly one bucket:
   - **Restates code or types** — already visible from source, types, configs, `--help`, OpenAPI, or tests → **delete**.
   - **Mechanically enforceable** — can be checked by a linter, compiler/type check, typed API, contract/architecture test, or CI gate → **convert, then delete prose**.
   - **Irreducible judgment call** — no automated check can catch it and the model does not do it by default → **candidate to keep, only if concise**.
   - Drop no-ops the model already obeys by default (e.g. "write clean code").

**Done when:** every file has a byte count and disposition (`DELETE`, `ENFORCE+DELETE`, `SHRINK`, `KEEP-MINIMAL`), and every enforceable claim names the exact check that will replace it.

## 2. Prune and Enforce

1. **Enforce first on the base branch.** Move every enforceable rule into CI gates, linters, types, or tests (including doc-link checks, portable agent-config checks with no machine-local paths or missing hooks, and temp-plan expiry checks).
2. Prove every new check works by introducing a deliberate violation (verify it fails **red**), then reverting (verify **green**). Commit checks on the base branch so all eval conditions share identical code, tests, and CI.
3. Create three clean commits/branches with **neutral names** (e.g. `eval/x`, `eval/y`, `eval/z`, mapped privately) that differ **only** in agent-facing text/config (verify with `git diff --name-only <base>...<branch>`):
   - **A (full):** current instructions, docs, and skills unchanged.
   - **B (domain-only):** dead prose, restated inventories, completed plans, and broken configs deleted; root instructions shrunk to irreducible judgment calls only.
   - **C (minimal):** minimal root instructions only (README, short contributor guide, and tool-regenerated blocks; 0 skills and 0 extra docs).

**Done when:** all checks are committed on base and pass on every condition branch, and A/B/C differ strictly in text.

## 3. Blinded Ablation Eval

1. **Tasks & automated probes:** Pick 1–2 representative real tasks from this repo whose conventions appear in the docs. State the exact public contract in the prompt, leave house conventions unstated, and write an automated probe script (0–60 pts) testing existing policy tests, linters, and stress inputs (bounds, blanks, `0` vs `null`, unknown values, auth denials). Confirm the probe scores near 60 on a reference solution and near 0 on an empty patch.
2. **Pre-register before running:** Freeze a timestamped `ablation/protocol.md` (agreed with the user) specifying conditions + byte counts, worker model, judge model (**different model family**), 100-point rubric (60 automated probe + 40 judge: architectural fit, contract precision, cleanliness/restraint, test quality), and the **prune rule**:
   - Evaluate bottom-up from smallest to largest (`C` → `B` → `A`): keep a larger text set only if its median composite score beats the current winner by at least the pre-registered margin (e.g. **+2.0 points**).
3. **Run 3 fresh isolated replicates per task per condition** on clean checkouts of A, B, and C with identical prompts, the same worker model, and "do not commit". Save each patch (`git add -N . && git diff HEAD`) and full transcript.
4. **Audit transcripts for leaks & reads:**
   - Separate files the agent actually **opened** via tool calls from files merely injected into the system prompt (`always`).
   - Flag leaks: `git log`/`branch`/`show`/`worktree`, reads outside the replicate's checkout, or references to other conditions. Rerun any leaky replicate before scoring.
5. **Blind & grade:**
   - Run the automated probe on every patch.
   - Shuffle and relabel patches (`S01`, `S02`, …), stripping commit SHAs, branch names, machine paths, and free-text probe notes; store the mapping key outside the judge's folder.
   - Grade blinded diffs + probe results with one judge instance per task from a **different model family**, scoring each label independently against the 40-point rubric.

**Done when:** every replicate has a clean transcript audit, probe score, and blinded judge score.

## 4. Report, Prune, and Encode Failures

1. Unblind and report:
   - **Scorecard** (per-replicate scores, condition medians, and prune decision).
   - **Docs/skills never opened** (separating always-loaded prompt files from files that never reached the model).
   - **Where extra text helped or hurt** (broken down by probe check and judge criterion, citing replicates).
   - **Leaks** found and rerun, plus total files/bytes removed.
2. **Enforce the prune rule:** Delete everything that failed the pre-registered margin by applying the winning condition cleanly to the base branch with all CI gates green.
3. **Encode recurring failures:** Turn any failure seen in ≥2 replicates into an automated test or lint rule — **never** add new prose.

## Guardrails

- Hold strictly to the pre-registered margin even if a larger text set misses by 0.5 points.
- Preserve tool-regenerated blocks (e.g. framework-managed sections in `AGENTS.md`) so builds do not create diff churn.
- If two replicates in the same condition differ by >15 points on a task, the task contract is too loose — tighten the prompt and rerun before judging.

---
name: reduce-codebase
description: >
  Safely removes dead code, retired feature flags, unused routes, pages,
  tables, and dependencies, and consolidates duplicate logic with per-item
  proof and wave-batched PRs. Use for "delete what we don't need", "find dead
  code", "unused endpoints", "remove unused dependencies", "clean up old
  feature flags", "the codebase is bloated", or "merge duplicate logic".
license: MIT
metadata:
  author: Ajaneeshwar
  version: "1.0.0"
---

# Reduce the codebase

Deleting unused code lowers maintenance burden and attack surface; it rarely improves runtime speed.

## 1. Method

1. **Inventory by script:** extract routes, pages, jobs, tables, feature flags, exports, and dependencies using framework introspection or repo scripts. Keep the generator commands.
2. **Check the biggest real sources first:**
   - **Fully rolled-out or permanently disabled feature flags** (often the largest single source of dead branches).
   - **Production route-hit logs over N days (e.g. 30–90 d)** to nominate endpoints with zero traffic.
3. **Nominate cheaply:** search each symbol/path across code and tests and bucket by caller (`UI`, `external`, `jobs`, `tests only`, `none`). Treat `none` as a **nomination**, never proof — dynamic imports, string-built URLs, reflection, and webhooks escape plain grep.
4. **Audit per item (read-only)** and record a verdict with evidence:
   - `used`
   - `external caller`
   - `duplicate alias`
   - `dead`
   - `unsure` → **keep it**
5. **Gate product removals:** hold any deletion removing a user-facing feature, page, redirect, customer setting, or persisted data for owner sign-off.
6. **Batch PRs cleanly by module or wave:** group related dead items within one cohesive module/feature per PR (rather than opening 200 tiny PRs for 200 functions), deleting implementation, dedicated tests, and docs together. Run targeted tests on each PR and the full suite on the integration branch after each wave.
7. **Dropping tables:** ship a forward migration with a tested backup and rollback script (`optimize-database`).

## 2. Nomination tools

| Purpose | Tools |
|---|---|
| Unused code & exports | `knip` (JS/TS), `vulture` (Python), `deadcode` & `staticcheck U1000` (Go), compiler/IDE inspections |
| Duplicate logic | `jscpd`, `ast-grep` |
| Unused dependencies | `deptry` (Python), `cargo-machete` / `cargo-udeps` (Rust), `go mod tidy`, package manager `why`; remove and verify full build + tests |

Tools nominate; verified evidence decides.

## 3. Duplicates and honest reporting

- Merging duplicate logic into shared modules improves consistency, but often **adds** net lines because shared modules bring abstractions and their own tests. Report net lines honestly.
- Measure production code deltas unambiguously with `git diff --numstat <base>...<head> -- ':!*lock*' ':!*test*'` or `tokei` / `cloc` before vs after, reporting production lines and test lines separately. Cite the exact command; write **`not measured`** if skipped.

## 4. Never delete without explicit owner approval

- **External callers:** webhooks, partner APIs, public forms, invite/magic links, mobile app endpoints.
- **Tests:** never delete or weaken tests without a named human approver — always preserve coverage of tenant isolation, auth, money, time zones, and migrations.

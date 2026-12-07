---
name: optimize-frontend
description: >
  Speeds up web front ends: per-route bundle size, lazy loading, boot
  waterfalls, preflight calls, third-party scripts, client caches, polling,
  images/fonts, and Core Web Vitals (LCP, INP, CLS). Use for "page loads
  slowly", "bundle too big", "too many requests on load", "improve Lighthouse
  or web vitals", or "UI feels sluggish". Not for backend CPU/RAM leaks (use
  optimize-memory-cpu) or API SQL queries (use optimize-database).
license: MIT
metadata:
  author: Ajaneeshwar
  version: "1.0.0"
---

# Optimize the frontend

Always measure the **production** build, never the dev server.

**Minimum measurement rule (if `perf-baseline` is not installed):** run ≥ 3 A/A repeats on the unchanged commit to set the noise floor `max(spread %, 5%)`, interleave base vs head runs on the same host/profile, and cite the exact command + committed results file (write `not measured` if skipped).

## 1. Measure

- **Bundle per route:** inspect the production bundle with your bundler's analyzer (`@next/bundle-analyzer`, Vite/Rollup `rollup-plugin-visualizer`, `webpack-bundle-analyzer`). Record both raw and gzip bytes per route and shared chunks.
- **Load metrics (lab):** run Playwright/Lighthouse against the production build with cache disabled and an **explicit throttling profile** (e.g. CPU 4× slowdown + fixed network preset), ≥ 5 samples per route/role. Record request count, transferred bytes, **LCP, CLS, TBT**, and JS heap size. Discard runs taken while host load exceeded CPU count.
- **Interaction latency (INP):** cold-cache page loads do **not** produce INP. Measure INP from field **RUM / CrUX** data, or from scripted real user interactions (clicks, typing, filters) instrumented with the `web-vitals` library in Playwright.
- **Polls & renders:** inventory every `setInterval`, refetch timer, and focus refetch with its period; profile heavy tables/lists with React Profiler (or the framework's profiler).

## 2. Fix

- **Lazy-load heavy features on first use:** move rich editors, charts, spreadsheet exports, PDF viewers, and assistant runtimes out of the shared shell into dynamic imports.
- **Code-split routes & audit SSR payloads:** split heavy route components and trim oversized serialized page props / hydration payloads.
- **Audit third-party scripts & tag managers:** defer, load on interaction, or remove non-essential scripts — they are frequently the largest source of TBT and INP regressions.
- **Break up long main-thread tasks:** yield to the browser (`scheduler.yield()` or chunked updates) on heavy client interactions; virtualize large tables/lists.
- **Eliminate serial boot waterfalls & preflight calls:** run auth, account, and initial config fetches in parallel; drop per-call "is session valid?" preflights and let APIs return an explicit session-expired error.
- **Split global barrel/API modules:** avoid importing one monolithic API client or icon barrel into every page.
- **Bound client caches and listeners:** replace unbounded module-lifetime maps with an LRU + TTL, and share one visibility listener instead of registering one per hook instance.
- **Calm background polling:** back off intervals when the tab is hidden or idle.
- **Images, fonts, CSS, and navigation:**
  - **Never lazy-load the LCP image** — give it `fetchpriority="high"` and explicit `width`/`height` (for CLS). Serve AVIF/WebP sized to display dimensions and lazy-load below the fold.
  - Prevent **font-induced CLS** with `font-display` plus metric overrides (`size-adjust`, `ascent-override`, e.g. via `next/font`) and preload critical fonts.
  - Eliminate render-blocking CSS and preserve **bfcache** eligibility (avoid `unload` listeners and unnecessary `Cache-Control: no-store` on HTML documents).
- **Server state:** if the app hand-rolls caching, deduplication, polling, and invalidation, plan a baselined migration to a server-state library (TanStack Query, SWR, RTK Query).

## 3. Completion rules

- Report before → after **route bundle bytes (raw + gzip)**, **request count**, **LCP / CLS / TBT** (stating exact throttling profile), and **INP** (stating RUM vs scripted interaction harness) with command + results file.
- Consolidating UI components aids maintenance; measure bundle size before claiming a speed win.
- Fewer network requests without a load-time drop is a capacity/bandwidth win, not a speed-up — label it accurately.

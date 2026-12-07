---
name: optimize-api
description: >
  Cuts API request and outbound-call cost: over-fetching, payload shapes,
  polling loops, conditional refresh, per-request context lookups,
  serialization, HTTP/CDN/app caching, and outbound HTTP connection pooling
  and timeouts. Use for "API is slow", "payload too big", "too many requests",
  "the page polls constantly", "add caching", "external API calls are slow",
  or "should we use GraphQL". Not for SQL query plans or indexes (use
  optimize-database).
license: MIT
metadata:
  author: Ajaneeshwar
  version: "1.0.0"
---

# Optimize the API

Measure before and after with `perf-baseline`. If `perf-baseline` is not installed, run ≥ 3 A/A repeats on the unchanged commit to set the noise floor `max(spread %, 5%)`, interleave base vs head runs on the same host and data, and cite the exact command + committed results file (write `not measured` if skipped).

## 1. Measure

1. **Capture responses** across target endpoints: raw and gzip bytes, field counts, nesting depth, array lengths, and client JSON parse time (payload bytes matter heavily on mobile networks and large JSON arrays).
2. **Map every consumer** per endpoint: UI pages, background jobs, mobile apps, partner integrations, and AI tools. Check dynamic consumers (exports, string-built paths, webhooks) before calling any field unused.
3. **Inventory every poll:** timer intervals, focus/reconnect refetches, and duplicate hooks. Rank polls by `database time × polls per 10 min` and `bytes × polls per 10 min` per open tab.
4. **Profile outbound calls:** check traces for external/third-party HTTP calls, TLS handshake frequency, and sequential fan-out.

## 2. Fix request and payload waste

- **Fix the query behind a poll first** (index or narrower read) before building complex refresh machinery.
- **Conditional polling:** support `If-None-Match` / `304 Not Modified` backed by a **cheap version token** (e.g. updated timestamp or counter) so a 304 does not execute the full query anyway.
- **Purpose-built response shapes:**
  - give pickers, lists, and detail views distinct shapes projected in SQL with named columns rather than fetching full rows and stripping fields at serialization;
  - enforce a hard **maximum page size** on every list endpoint;
  - use a typed `view` parameter when proven consumers differ — prefer named views over an open-ended `fields=` query parameter.
- **Merge serial waterfalls** that always run sequentially. Keep independent parallel calls separate unless testing proves merging lowers user-visible wait.
- **Reuse per-request context:** resolve tenant, user, and permissions once per request.
- **Lock shape discipline with a test** listing remaining untyped/oversized responses so the list cannot grow silently.
- **Preserve external contracts** (partners, webhooks, public APIs, mobile clients); version new shapes instead of breaking existing ones.

## 3. Caching

A wrong cache key is a cross-tenant data leak. Fix the underlying query first, then cache what remains expensive and read-heavy.

- **HTTP caching:** set `Cache-Control` and `ETag` on cacheable GETs; set `Vary` accurately (`Accept-Encoding`, and `Authorization`/`Cookie` when shared caches sit in front); mark per-user responses `private` and sensitive responses `no-store`; serve content-hashed static assets with `public, max-age=31536000, immutable` behind a CDN.
- **Compression:** enable gzip or brotli at the proxy/CDN.
- **Application caches (Redis, in-process LRU):**
  - include tenant ID and user/role scope in every key;
  - set an explicit TTL;
  - invalidate or version on write;
  - guard hot keys against stampedes (request coalescing or early probabilistic refresh).
- **Prove the cache:** report hit ratio, latency saved, and memory cost. Remove caches with low hit ratios.

## 4. Serialization

When a CPU profile confirms serializer overhead (DRF, Pydantic v1, reflection-heavy JSON), switch to a fast path or faster encoder (`orjson`, `sonic`, pre-compiled schemas) and stop loading unreturned relations.

## 5. Outbound and third-party HTTP calls

- **Reuse HTTP clients / connection pools:** creating a new client per request pays a full TCP + TLS handshake on every call.
- **Set explicit connect and read timeouts** plus a **concurrency cap / bulkhead** per upstream so a degraded dependency cannot exhaust worker threads or memory.
- **Fan out independent calls in parallel** with bounded concurrency; retry only idempotent calls with exponential backoff + jitter (and idempotency keys for writes).

## 6. Push instead of poll (and GraphQL)

One lightweight change-signal channel (SSE or WebSocket) paired with client query invalidation can eliminate most polls when data churn is low. Note the HTTP/1.1 limit of 6 concurrent connections per origin for SSE (use HTTP/2+ or share one connection per browser via `SharedWorker` / `BroadcastChannel`).

GraphQL can cut mobile round trips on complex nested screens, while purpose-built REST endpoints are simpler to cache at HTTP/CDN layers — treat adoption as a hypothesis and benchmark before switching.

## Completion criteria

Report before → after **p50/p95 latency**, **raw + gzip bytes**, **queries per request**, and (for polls) **DB time per 10 min per open tab**, all labeled `measured` with command + committed results file.

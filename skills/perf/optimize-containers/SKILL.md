---
name: optimize-containers
description: >
  Audits and slims Docker images, Compose setups, and Kubernetes deployments:
  image size, layer caching, BuildKit remote caches, base images, build
  secrets, container count, memory/CPU/PID limits, runtime heap flags, and
  Kubernetes QoS and throttling. Use for "Docker image is huge", "builds are
  slow", "containers eat RAM", "set resource limits", or "optimize our
  Dockerfile, Compose, or Kubernetes manifests". Not for profiling app code or
  memory leaks (use optimize-memory-cpu).
license: MIT
metadata:
  author: Ajaneeshwar
  version: "1.0.0"
---

# Optimize containers and deployments

Read every Dockerfile, Compose file, and Kubernetes manifest first. Tie each finding to a `file:line`, then confirm every change with measurements.

## 1. Audit checklist

1. **Container count:** verify each service has a live caller. Move dev/optional services behind profiles, and fold tiny single-job containers into the main worker.
2. **Resource limits and Kubernetes QoS:** set memory and PID limits on every container.
   - CPU limits trigger CFS throttling. On Kubernetes, always set CPU **requests**; add CPU **limits** only after inspecting `container_cpu_cfs_throttled_periods_total`.
   - Setting memory `request == limit` lowers OOM and eviction risk (note: Kubernetes **Guaranteed** QoS requires `request == limit` for **both** CPU and memory on every container; omitting CPU limits places the pod in **Burstable** QoS).
3. **Runtime heap flags inside the container memory limit:**
   - Node: `--max-old-space-size` set to ~75% of the container limit (leaves headroom for native/off-heap buffers; some tooling otherwise sizes from host RAM).
   - JVM: `-XX:MaxRAMPercentage` (default is 25% of container RAM — often under- or over-sized if left unset).
   - Go: `GOMEMLIMIT` (plus `GOMAXPROCS` on Go < 1.25).
   - Python: cap worker and thread counts explicitly.
4. **Entrypoints:** use JSON exec form (`["/app/bin"]`) and run the binary directly instead of wrapping with `uv run`, `npm run`, or a resident shell. Add `--init` or `tini` when the process spawns children so zombies are reaped and `SIGTERM` propagates.
5. **Base images:** prefer slim or distroless images. Verify `musl` and Python wheel compatibility before choosing Alpine. Static Go binaries fit `scratch` or distroless:
   ```sh
   CGO_ENABLED=0 go build -trimpath -ldflags="-s -w"
   ```
   When using `scratch`, explicitly copy CA certificates, `tzdata`, and a non-root `/etc/passwd` user.
6. **Layer order and build speed:**
   - copy dependency lockfiles and install before copying application source;
   - use BuildKit cache mounts (`--mount=type=cache`), `COPY --link`, and remote CI caches (`--cache-to type=registry|gha`);
   - exclude dev dependencies, compilers, and package caches from the final multi-stage image; inspect layers with `docker history` or `dive`.
7. **Image sharing:** build once and share the image digest/tag across services using the same runtime (e.g. API + worker).
8. **Build context and secrets:** ensure `.dockerignore` excludes `**/.env`, keys/secrets, `node_modules`, `.git`, and test output. Pass build secrets via `RUN --mount=type=secret`, never `ARG` or `ENV`.
9. **Dev bind mounts:** prevent host source mounts from shadowing container `node_modules` or virtualenvs by mounting a named volume at those paths.
10. **Database containers:** set `shm_size` explicitly, and size `max_connections` and memory buffers to fit the container limit.
11. **Kubernetes extras:** account for sidecar memory; keep liveness/readiness probes lightweight (no heavy DB queries); align HPA metrics with the true bottleneck.
12. **Extra runtimes:** if a second language runtime stays in the image for a single feature, replace it parity-first (golden outputs → port → wide input grid → mutate one fixture to prove test fails), then remove the runtime.

## 2. Measure and validate

- **Working-set memory:** after warm-up, measure with `docker stats --no-stream` or `kubectl top pod --containers` (reports working set, not raw RSS).
- **Image size:** pick one metric and keep it consistent across before/after — e.g. uncompressed (`docker image inspect --format '{{.Size}}' IMAGE`) or compressed registry manifest size (note: Docker's containerd image store vs legacy overlay2 report `.Size` differently; never mix tools).
- **Static checks:** run `docker compose config` and `docker buildx build --check`.
- **Memory over time:** compare releases at **matched uptime (1 h, 6 h, 24 h)** using existing cluster metrics or `perf-baseline` long-run mode. Never compare right after a restart.

## 3. Deploy safely and report

Build images off production, verify the image digest, and keep a tested rollback ready (`Compose`: previous tags + file; `Kubernetes`: digest-pinned images + `kubectl rollout undo`; `VM`: versioned release + atomic symlink swap).

Cite the exact command, metric definition, and before → after output for every image-size, build-time, or memory claim; write **`not measured`** if skipped.

---
name: optimize-cloud-cost
description: >
  Cuts cloud infrastructure spend from billing evidence with strict safety
  gates: ranks spend by service, rightsizes compute from utilization, catches
  NAT gateway/egress/storage/log waste, schedules idle non-prod environments,
  and evaluates commitments after rightsizing. Use for "reduce cloud cost",
  "AWS/GCP/Azure bill is too high", "rightsize our instances", or "why is our
  infra so expensive". Not for LLM token spend (use optimize-llm-cost).
license: MIT
metadata:
  author: Ajaneeshwar
  version: "1.0.0"
---

# Optimize cloud cost

Start from the bill, not from the code.

## Safety gate (mandatory)

Stopping environments, deleting volumes/snapshots, or changing instance tiers can cause outages or data loss.
1. Run the entire audit **read-only** first.
2. Verify **tags, owning team, and active traffic/attachments** for every candidate resource.
3. Require **explicit human approval** before stopping, downsizing, or deleting any cloud resource.

## 1. Rank spend and utilization

1. Export the last full month's bill grouped by service, resource, and tag (AWS Cost Explorer + **CUR 2.0 / Data Exports** for resource-level detail, GCP Billing Export, Azure Cost Management).
2. Pair each top line item with measured utilization:
   - **Compute:** p95 CPU and working-set memory. **Caveat:** default AWS CloudWatch does not collect memory without the CloudWatch Agent — if absent, mark memory **`not measured`** instead of guessing.
   - **Databases:** CPU, RAM, IOPS, and storage growth.
   - **Networking:** internet egress, NAT gateway data processing, and cross-AZ/cross-region transfer.
   - **Observability:** log, metric, and trace ingest volume plus retention.
3. Compute **unit cost** (spend per 1M requests, active tenant, or job) so organic growth stays separate from waste.

## 2. Highest-yield waste

- **Oversized compute & architecture:** instances under ~20% p95 CPU or well below memory allocation. Rightsize to measured p95 + headroom; evaluate **Graviton / ARM** instances where compatible. On Kubernetes, pod **requests** drive node count.
- **Idle non-prod environments:** staging, preview, QA, and demo stacks running nights and weekends — schedule them down after owner sign-off.
- **Networking & NAT gateways:** NAT gateway per-GB processing fees (add **VPC Gateway Endpoints** for S3/DynamoDB and Interface Endpoints where math favors them), uncompressed egress, assets bypassing a CDN (`optimize-api`), chatty cross-AZ traffic, and idle **public IPv4** charges.
- **Storage & load balancers:** migrate `gp2` → `gp3` EBS volumes, clean up unattached volumes, orphaned snapshots, old container registry tags, and idle load balancers; enable **S3 Lifecycle / Intelligent-Tiering** rules.
- **Managed database tier:** check CPU, memory, and connection p95 — fixing queries (`optimize-database`) often saves more than resizing the tier.
- **Logs, metrics, and traces:** set explicit log retention (many services default to **never expire**), drop debug logs in production, remove high-cardinality labels (user/request IDs), and sample traces below 100%.
- **Commitments (after rightsizing!):** **always rightsize first**, then buy Reserved Instances / Savings Plans / CUDs for the steady floor, and use Spot/Preemptible capacity for interruptible batch workloads.
- **LLM API spend:** hand off to `optimize-llm-cost`.

## 3. Prove the savings

- Compare equal billing periods normalized by traffic (cost per 1M requests or per active tenant), citing the billing export/query command.
- Label projected savings **`estimated`** until a full billing cycle confirms the **`measured`** drop; write **`not measured`** where telemetry is missing.

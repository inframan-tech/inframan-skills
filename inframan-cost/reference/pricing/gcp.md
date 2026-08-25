# GCP pricing reference — the fixed parts

> **Source:** Google Cloud public list price, `us-central1`, on-demand, USD.
> **Recorded:** 2026-08. **Verify before quoting:** <https://cloud.google.com/compute/all-pricing>
>
> Other regions differ — `asia-south1` and most of Europe run above `us-central1`.
> Adjust rather than quoting these verbatim to a customer outside it.

**Machine prices are deliberately not here.** They change most often, vary most
by region, and are the easiest thing to look up live. What is written down is
the infrastructure Inframan provisions *around* the nodes — the part customers
forget when they estimate a cluster themselves, and the part that does not move
much.

| Resource | List price | Monthly | Notes |
|---|---|---|---|
| GKE cluster management | $0.10 / hr | ~$73 | Per cluster, on top of nodes. See the free tier below. |
| Cloud NAT gateway | ~$0.044 / hr | ~$32 | Plus per-GB processed. Every private cluster needs one. |
| Network load balancer | ~$0.025 / hr | ~$18 | Plus per-rule and per-GB. |
| Persistent disk, balanced | ~$0.10 / GB / mo | Per disk | The default for node boot disks. |
| Persistent disk, SSD | ~$0.17 / GB / mo | Per disk | |
| Artifact Registry storage | ~$0.10 / GB / mo | Per GB | First 0.5 GB free. |

## The free tier is worth checking

Google gives one zonal cluster's management fee back as credit per billing
account. **Nonprod clusters are zonal**, so a customer running a single nonprod
environment may pay no management fee at all — and a customer with prod as well
pays it once, for prod, because prod is regional.

That is roughly $73/month, and it is the single most commonly missed line in a
GKE estimate. Check it against the customer's billing account rather than
assuming either way.

## What Inframan provisions per instance

Independent of how many applications are deployed:

- **One control-plane VM** — `e2-medium`, 2 vCPU / 4 GB. A machine, so price it live.
- **One GKE cluster per infrastructure** — management fee above.
- **One NAT gateway per VPC** — clusters are private, so egress needs it.
- **A load balancer** for the ingress gateway.
- **Boot disks** for every node.
- **One Artifact Registry** per infrastructure for built images.

## Disks outlive nodes

A sleeping cluster stops paying for compute and keeps paying for storage.
Persistent volumes — Prometheus, Loki, Tempo, and any customer database — are
billed whether or not anything is running. Say this when quoting the savings
from business hours, because a customer who hears "70% asleep" and then sees a
disk line on their bill will assume they were misled.

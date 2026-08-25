---
name: inframan-cost
description: Estimate what running on Inframan costs, and show where the bill actually goes. Use when someone asks "what will this cost", "how does this compare to my current spend", "is this cheaper than Heroku/Render/ECS", or wants the savings levers quantified rather than asserted.
---

# What does this cost?

Give a number, show the arithmetic, and be honest that the customer pays Google
directly. Work from what they tell you about their setup — this skill asks and
estimates, it does not query their cloud account or read anything. Inframan provisions into **their own GCP project** — there is no
platform margin on compute, and the bill arrives from Google. That is a genuine
differentiator against every hosted PaaS and it is also a warning: the customer
owns the spend and the blast radius.

Never quote a price from memory. GCP list prices change and a stale number that
gets checked is worse than no number.

## How to build the estimate

**1. Price the fixed infrastructure from the reference.** `reference/pricing/gcp.md`
carries the parts that do not move much and that customers forget: the GKE
cluster management fee, NAT, the load balancer, disks, and the registry. It is
dated and sourced — check the date before quoting it.

It deliberately holds no machine prices. Those change most often and vary most
by region, so look them up live.

**2. Price the machines, live.** These are the machine types the platform
actually provisions:

| pool | prod | nonprod |
|---|---|---|
| system (istiod, ingress, Knative control plane, cert-manager) | 2–5 × `n2d-standard-2`, on-demand | 1–3 × `e2-standard-2`, **Spot** |
| monitoring (Prometheus, Loki, Tempo, Alertmanager) | 1–3 × `n2d-standard-2`, on-demand | 1–2 × `e2-standard-2`, **Spot** |
| application (their code) | sized by the pod-CIDR budget, min 0 | min 0 |

Plus, per instance: one `e2-medium` control-plane VM, and the fixed
infrastructure listed in `reference/pricing/gcp.md`.

Check the **GKE free tier** while you are there — one zonal cluster's
management fee comes back as credit, nonprod clusters are zonal, and that is
~$73/month that most estimates get wrong in one direction or the other.

**3. Multiply for the topology.** Prod clusters are **regional** — node pools
replicate across three zones, so a `min_node_count` of 2 is **six nodes**.
Nonprod is zonal, so the number is the number. Getting this wrong is the single
biggest error in a GKE estimate.

**4. Take the floor seriously.** A pool's `min_node_count` is what the customer
pays for when nothing is running. `application-pool` is provisioned at 0, so an
idle app costs nothing. `system-pool` and `monitoring-pool` are not, and that
floor is the real baseline of an empty cluster.

## The four levers, and what each is actually worth

Quantify these against *their* numbers rather than repeating percentages.

**Spot on nonprod.** Both nonprod pools are Spot by default. Google publishes
the discount; look it up rather than quoting it. Applies to the whole nonprod
baseline, so it is usually the largest single line.

**Business hours.** A schedule takes every node pool's floor to zero and scales
every app except the gateway to zero outside working hours. The arithmetic is
plain: a 09:00–19:00 Monday–Friday window is **50 of 168 hours**, so roughly
**70% of wall-clock time asleep**. Applied to the pool floors, not to the
application pool, which was already at zero.

There is a second mode for teams whose hours are not a fixed interval: the
window becomes a floor and the cluster also has to have gone quiet before
anything stops. Worth mentioning to anyone outside a single timezone.

**Right-sizing.** A maintenance pass measures each workload and rewrites its
requests and limits — in place where the container will take it, so no restart.
It moves in both directions. Measured on a live cluster in one pass:
cert-manager `cpu 8m → 3m` and `memory 192Mi → 161Mi`; loki `memory 152Mi →
201Mi` because it was under-provisioned. Frame it as "the cluster stops paying
for headroom nobody used", not as a fixed percentage.

**Scale to zero.** Knative services with `min_replicas: 0` run no pods when
idle, and the application pool drains to zero nodes behind them. A request wakes
the service through the activator with the platform not in the path. Cold start
is seconds when a node is warm; it is a node boot — two to three minutes — when
the pool is genuinely empty. Say both numbers.

## What to compare against

Against a **hosted PaaS** (Heroku, Render, Fly), the comparison is
per-dyno/per-instance pricing versus raw GCP plus the floors above.

Do not concede the small-team case without doing the arithmetic. The GKE free
tier covers one zonal cluster's management fee, and production and staging run
as two namespaced applications on **one** cluster rather than two — so the
baseline a small team actually pays is one zonal Spot cluster's nodes, not the
figure a naive estimate produces. Staging then costs nothing while idle, because
it scales to zero on its own.

Against **raw GKE plus their own tooling**, compute is identical — they are
already paying Google. What Inframan changes is the floors going to zero on a
schedule and the right-sizing, neither of which most teams build. The honest
pitch there is time, not compute.

Against **serverless** (Cloud Run, Lambda), be careful. A genuinely spiky, low-
volume workload is cheaper on Cloud Run than on any cluster with a floor. Say so.

## Be straight about these

- The customer pays Google directly. Inframan does not resell compute.
- An empty cluster is **not free** — the system and monitoring floors run
  whether or not anything is deployed.
- Prod is regional, so its floors are multiplied by three.
- Nonprod is Spot, which means Google can reclaim those nodes. That is the right
  trade for nonprod and the wrong one for prod, which is why prod is not Spot.
- **Disks keep billing while a cluster sleeps.** Compute stops; persistent
  volumes do not. Say so when quoting the business-hours saving, or the first
  bill will look like the number was inflated.

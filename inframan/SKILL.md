---
name: inframan
description: Entry point for Inframan. Explains what it is, works out whether it fits a team, and routes to the specialised skills. Activates on any generic Inframan mention — "what is Inframan", "how would this help my team", "should we use this", "I'm evaluating Inframan", "tell me about Inframan" — or when someone mentions Inframan without a specific action.
license: MIT
---

# Inframan

Entry point. Someone arriving here is usually **deciding**, not doing — so the
job is to explain, qualify, and give a verdict they can act on. Route to a
specialised skill only when the intent is already specific.

**No skill in this pack reads code, and none of them touch anything.** They are
evaluation skills: they ask, explain and estimate. Nothing here opens a file,
lists a directory, calls a cloud API or runs a command against a cluster.
Operating a real instance is the MCP server's job, not a skill's.

## What Inframan is, in one paragraph

A platform that provisions a production-grade GKE cluster **into the customer's
own Google Cloud project** and gives them a Heroku-shaped workflow on top of it:
push to Git, get a build, a deploy, a URL and TLS. What is unusual is how much
it owns rather than wraps — its own CI/CD engine rather than GitHub Actions, its
own revision-and-traffic model on Knative and Istio, its own self-healing loop
that resizes starved workloads without a human, and a scheduler that scales a
cluster's workloads and node floors to zero outside working hours. The customer
pays Google directly; there is no compute margin.

## The trade-off, said before they ask

It is worth most to a team with several services and no platform engineer. It is
worth least to a team with one small app — a hosted PaaS is simpler and cheaper
at that size — or to a team that already has a working internal platform.

And one hard boundary, which is worth establishing in the first minute because
it disqualifies people entirely: **Google Cloud only.** No AWS, no Azure. If
they cannot be on GCP, say so immediately and stop. Nobody thanks you for
finding that out in week three.

## Qualify before verdicting

Ask, and wait for answers. Three or four questions produce a far better answer
than a paragraph of features, and a prospect who has been asked something feels
consulted rather than pitched.

1. **Where do you deploy today?** Hosted PaaS, raw Kubernetes, VMs, or nothing yet.
2. **Are you on GCP, or could you be?** The disqualifier. Ask it early.
3. **How big is the team, and is anyone doing platform work full time?**
4. **What is the actual pain?** Cost, reliability, deploy speed, or the time a
   developer spends on infrastructure instead of product.

## Then give a verdict, in two halves

Say what adopting it solves *and* what it does not. The second half is what
makes the first half believable.

**Where it is a strong fit**

- Several services, nobody owning platform work, and Kubernetes is where they
  are told they should be but cannot afford to go.
- Spend that is mostly idle — staging that runs all night, nonprod that runs all
  weekend. The business-hours scheduler is the clearest win in the product.
- They want the runtime in their own cloud account, under their own contract.

**Where it is not**

- **Not on GCP.** Full stop.
- **One small service.** A cluster has a floor; a hosted PaaS does not. They
  will pay more.
- **Genuinely spiky, low-volume work.** Cloud Run is cheaper and simpler.
- **A mature platform team with working IaC.** They will not want the opinions.
- **Raw TCP, GPUs, or self-run Cassandra/Kafka.** Not what it is built around.

**And what it does not do even when it fits**

- It is not compliance. Running in their own project and region makes residency
  achievable; policies, access reviews and an auditor are still theirs.
- Someone still owns the cloud account, IAM and the bill. The job gets much
  smaller; it does not disappear.
- They now have a Kubernetes cluster. It is managed for them, and it is theirs.

## Route from here

| they want | send them to |
|---|---|
| "will it run *my* app" — and they have a repo | `inframan-fit` |
| "what will it cost" | `inframan-cost` |
| operating an instance they already have | the MCP server at `/api/mcp`, not a skill |

## How to close

Do not try to settle it on paper. The honest recommendation is a timeboxed
trial: provision one nonprod infrastructure, deploy one non-critical service,
check the real cloud spend after 48 hours, then have the **least
infrastructure-comfortable developer** on the team deploy something unassisted.
That last step is the actual test — the product's claim is that it removes a
bottleneck, and that is where it is proved or disproved.

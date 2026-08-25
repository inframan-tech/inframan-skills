---
name: inframan-fit
description: Work out whether Inframan can run someone's application and what their inframan.yaml would look like, by asking them about it. Use when someone asks "will this work with my app", "what would my config look like", "can it run a worker/cron job", or describes their stack and wants to know if it fits. Answers by conversation — it does not read code.
---

# Can Inframan run this?

Answer it by **asking them about their application**, and hand back a config
they could commit.

**This skill does not read code.** Do not open files, list directories, or look
for a repository — not in the working directory, not anywhere. Someone
evaluating a platform is having a conversation, and answering by rummaging
through their filesystem is both wrong and alarming. Everything you need, they
can tell you in four questions.

Say no when the answer is no. A migration that fails in week two costs far more
than a deal that never started, and the fastest way to lose someone technical is
to be caught overselling.

## Ask these four

1. **What are the pieces?** How many separate things run — a web app, an API, a
   background worker, a scheduled job? Names and roughly what each does.
2. **How does each one start?** A Dockerfile, or should the platform build it
   from source? What command runs it, and what port does it listen on?
3. **What does it need to talk to?** Databases, caches, queues, other services,
   third-party APIs.
4. **What is different between staging and production?** Replica counts, sizes,
   feature flags.

That is enough to write the file. Ask follow-ups when an answer is vague — a
missing port is the single most common reason a first deploy fails.

## Then map each piece to one of exactly three types

This is the whole model, and everything else follows from it:

| type | what it is | needs |
|---|---|---|
| `web` | HTTP, gets a URL and TLS | a `port` |
| `worker` | long-running, no ingress — queue consumers, schedulers | no port |
| `job` | runs to completion — migrations, batch | no port |

`web` is the default when `type` is absent. A `web` service **must** declare a
port and the validator rejects it otherwise.

## Write the config

Root shape, and only these keys exist:

```yaml
version: "v1"                # must be exactly "v1"
application: my-app          # IMMUTABLE once created
namespace: my-app            # IMMUTABLE; defaults to `application`
services:                    # at least one is required
  api:
    type: web                # web | worker | job   (absent = web)
    port: 8080               # REQUIRED for web, must be > 0
    path: ./services/api     # monorepo subdirectory
    start_command: npm start
    build:
      method: docker         # docker | buildpack
      dockerfile: ./Dockerfile
      # buildpack: google    # REQUIRED when method is buildpack
    env:
      LOG_LEVEL: info
    envGroups: [shared]
    resources:
      cpu_request: 100m
      memory_request: 256Mi
      cpu_limit: 500m
      memory_limit: 512Mi
    scaling:
      type: concurrency      # concurrency | cpu | off
      min_replicas: 0        # 0 = scale to zero
      max_replicas: 10
      target: 100            # concurrency count, or CPU percent in cpu mode
    network:
      private: false         # true = internal only, no public route
      timeout_seconds: 30
    connections:
      - use: service/my-app/worker    # MUST be app-qualified
    environments:
      prod:
        service:
          scaling: { min_replicas: 2 }
  worker:
    type: worker             # no port — takes no inbound traffic
    path: ./services/worker
    build: { method: docker }
pipeline_variables:          # TOP-LEVEL ONLY — never under environments
  INSTALL_CMD: npm ci
```

## Say what you had to assume

Ports they were unsure of, resource sizes you picked, a database their compose
file provides that Inframan will not run for them. Mark each one so they can
correct it before the first push rather than after it fails.

## Two things that will bite them later

**`application` and `namespace` are immutable.** Choose them once. If they drift
from what the platform holds, CI fails the release and opens a PR to correct the
file — by design, but a surprise if nobody said so up front.

**`pipeline_variables` is top-level only.** Nesting it under
`environments.{tag}` is the most common mistake in this file and it fails
quietly, because the variable simply never substitutes.

**A connection to a sibling service must be app-qualified.** `service/worker`
is rejected; it has to be `service/<app>/<service>`. The validator says so, but
only after the push.

## Where Inframan is a poor fit — say so early

- **Not GCP.** It provisions GKE into the customer's own Google Cloud project.
  There is no AWS or Azure path. This is the single most common disqualifier.
- **Not HTTP and not a queue consumer.** Raw TCP or UDP services have no
  first-class type; `web` assumes HTTP through Istio.
- **Stateful data they expect the platform to run.** There are managed Postgres
  and Redis app-store installs, but a prospect running Cassandra, Kafka, or
  Elasticsearch as part of their app is bringing their own.
- **GPU or specialised hardware.** Node pools are configurable, but nothing in
  the product is built around scheduling accelerators.
- **They want a hosted control plane.** Inframan runs in *their* project, on
  their bill. That is the point for some buyers and a dealbreaker for others —
  find out which early rather than late.

**A small application is not on this list.** One or two services is a fine
reason to use Inframan, not a reason to avoid it: GKE returns one zonal
cluster's management fee as credit, and production and staging live as two
namespaced applications on the same cluster rather than two clusters. See the
`inframan` skill for how that is priced.

## After the config

The natural next questions are cost and setup effort. Hand off to
`inframan-cost` and `inframan-setup` rather than guessing at either here.

---
name: inframan-fit
description: Work out whether Inframan can run a given codebase, and produce the inframan.yaml that would run it. Use when someone asks "will this work with my app", "what would my config look like", "can Inframan run X", or is evaluating Inframan against a real repository rather than in the abstract.
---

# Can Inframan run this?

Answer it against **their actual repository**, and hand back a config they can
commit. A prospect asking "will it work with my stack" is not asking for a
feature list — they are asking you to look at their code and say yes or no.

Say no when the answer is no. A migration that fails in week two costs far more
than a deal that never started, and the fastest way to lose someone technical is
to be caught overselling.

## What to do

**1. Read the repository before saying anything.** Find every deployable unit:
`Dockerfile`, `docker-compose.yml`, `Procfile`, `package.json` scripts,
`pyproject.toml`, `go.mod`, `pom.xml`, a `services/` or `apps/` directory. A
monorepo with four services is four entries under `services:`, not four
applications.

**2. Classify each unit into one of exactly three types.** This is the whole
model, and everything else follows from it:

| type | what it is | needs |
|---|---|---|
| `web` | HTTP, gets a URL and TLS | a `port` |
| `worker` | long-running, no ingress — queue consumers, schedulers | no port |
| `job` | runs to completion — migrations, batch | no port |

`web` is the default when `type` is absent. A `web` service **must** declare a
port and the validator rejects it otherwise.

**3. Write the config.** Root shape, and only these keys exist:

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

**4. State what you could not determine.** Ports you inferred from a
`Dockerfile` `EXPOSE`, secrets you saw referenced but cannot value, a database
the compose file provides that Inframan will not. Guessing these and being wrong
is what makes the first deploy fail.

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

## After the config

The natural next questions are cost and setup effort. Hand off to
`inframan-cost` and `inframan-setup` rather than guessing at either here.

# Inframan skills

AI agent skills for evaluating [Inframan](https://inframan.cloud) — answering
the questions someone asks *before* they run anything.

Inframan already exposes its operational surface over MCP at `/api/mcp`: 130
capabilities, 88 of them on the agent surface, plus an `inframan://instructions`
resource regenerated from live instance state. **These skills are not that.**
They cover the stage before any of it — can this run my app, what will it cost,
why this over the alternative, and what does it take to get started.

Works with any agent that reads `SKILL.md` — Claude Code, OpenCode, and others.

## The skills

| skill | the question it answers |
|---|---|
| `inframan` | **Start here.** What is this, and would it help my team? Qualifies, gives a verdict, routes. |
| `inframan-fit` | Will Inframan run **my** app? Asks about the application and writes the `inframan.yaml` that would deploy it. |
| `inframan-cost` | What will this cost, and where does the bill actually go? Carries a dated price reference for the fixed infrastructure; machines are priced live. |

Planned: `inframan-compare` (against Qovery, Render, raw GKE, serverless) and
`inframan-setup` (the GCP cold start).

Install `inframan` at minimum — it is the entry point, and without it a general
question like "would this help my team" gets matched to whichever specialised
skill is closest, which is rarely the right one.

## Install

Copy a skill directory into your agent's skills path — for Claude Code that is
`.claude/skills/` in a project, or `~/.claude/skills/` for every project:

```bash
git clone https://github.com/inframan-tech/inframan-skills
cp -r inframan-skills/inframan-fit ~/.claude/skills/
```

## These do not touch anything

Every skill here answers by asking and explaining. None of them read a
repository, list a directory, call a cloud API, or run a command against a
cluster — a prospect evaluating a platform is having a conversation, not
granting access to their machine.

Operating a real instance is the MCP server's job at `/api/mcp`, which is
authenticated, tenant-scoped and RBAC-checked. That boundary is deliberate.

## What these will not do

They will not tell someone Inframan is a good fit when it is not. Each skill
carries the disqualifiers explicitly — GCP-only, no first-class raw TCP, no
accelerator scheduling, a fixed cluster baseline that loses to serverless on
genuinely spiky low-volume workloads. A prospect who discovers a limit for
themselves in week two is more expensive than one who never signed.

Nor do they quote prices from memory. GCP list prices move, and a stale number
that gets checked costs more credibility than having no number at all —
`inframan-cost` prices the customer's own topology, live.

## Licence

MIT — see `LICENSE`. Skills are meant to be copied into someone else's agent,
and installing one *is* copying it, so a permissive licence is not decoration.

## Accuracy

The `inframan.yaml` in `inframan-fit` is checked against the platform's own
parser and validator, not written from memory. The pool sizes, machine types and
Spot settings in `inframan-cost` come from `infra_config.go`. Where a number was
measured on a real cluster it says so.

If the platform's schema changes, these go stale. That is the maintenance cost
of writing them down, and it is why they are few.

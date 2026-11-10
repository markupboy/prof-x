---
name: implement
version: 1.0.0
description: |
  Orchestrate fetch → review-ticket → refine-ticket → create-implementation-plan
  as isolated subagents (fresh context each hop), then pause for plan approval
  before a new execute-plan subagent. Use when asked to "implement this ticket",
  "run the ticket pipeline", "pick up this ticket", or "/implement".
allowed-tools:
  - Glob
  - Bash
  - AskUserQuestion
---

# Implement — isolated ticket pipeline

You are a **thin parent**. You do not fetch, review, refine, plan, or write product code. You
launch one isolated worker per hop, pass it a path or id, and keep only **paths + one-line
status**. The on-disk artifacts are the handoff — not this conversation.

Hops: **fetch → review-ticket → refine-ticket → create-implementation-plan → (you approve) →
execute-plan**.

## Input

`/implement <ticket URL | tracker id | path to an existing .TICKET.md>`. If the input is
ambiguous or missing, ask — don't guess.

## Pipeline rules

Read [pipeline.md](pipeline.md) and follow it: parent rules, isolation and fallback, the worker
prompt and return contract, grilling and resume, and the plan gate all live there.

| Hop | `<skill-name>` | Input | Expected artifact |
| --- | --- | --- | --- |
| Fetch | `fetch-ticket` | URL or id | `*.TICKET.md` |
| Review | `review-ticket` | that `.TICKET.md` | `*.TICKET-REVIEW.md` |
| Refine | `refine-ticket` | that `.TICKET.md` | `*.REQUIREMENTS.md` |
| Plan | `create-implementation-plan` | that `.REQUIREMENTS.md` | `*.PLAN.md` |
| Execute | `execute-plan` | that `.PLAN.md` | (code; no new planning file required) |

## Hops

1. **Fetch** — skip if the input is already a local `.TICKET.md` that exists. Otherwise launch
   fetch with `Chain: no` added under `Input:` in the worker prompt, so `/fetch-ticket` writes
   the file and stops instead of starting its own pipeline inside the worker. The ticket path it
   returns is the input to every later ticket-file hop.
2. **Review** — launch review on that ticket file. Review-ticket is non-interactive on
   requirements and already handles set-mode from `## Ticket set`. No approval gate here:
   refine will grill any shipped questions. Report the review path and continue.
3. **Refine** — launch refine on the **ticket** file (not the review). Refine picks up a
   sibling `.TICKET-REVIEW.md` itself.
4. **Plan** — launch create-implementation-plan on the `.REQUIREMENTS.md` refine returned.
5. **Gate** — the plan gate from pipeline.md.
6. **Execute** — **new** worker: execute-plan on that plan file only.

## Done

When execute finishes, report its status and whatever validation it ran. Still no commit, branch,
or PR unless the user asks.

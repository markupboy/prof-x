# Isolated pipeline rules

Shared by `/implement`, `/fetch-ticket`, and `/fetch-pr-review`. The calling skill supplies the
hop table (which phase skill runs on which input); this file supplies how hops are launched,
what workers return, and where the user is consulted.

Once a skill's own work is done, its agent is a **thin parent**: it launches one isolated worker
per hop, passes it a path, and keeps only **paths + one-line status**. The on-disk artifacts are
the handoff — not the conversation.

## Parent rules (strict)

- Do **not** Read any phase SKILL.md. Do **not** Read ticket, review, requirements, answers, or
  plan bodies. Existence checks only: Glob or `test -f` on the path a worker returned.
- Do **not** analyze, plan, or edit product code.
- **Fresh context between phases** = a **new** isolated subagent every hop. Never resume a
  worker across phases.
- The **same** worker may be resumed **inside** a refine or plan phase, only to continue
  grilling (that conversation belongs to the phase).
- If a worker fails, **stop**. Do not skip ahead.
- Hops run **serially**. Wait for a worker to finish before launching the next.

## Isolation

Each hop is one isolated worker (`Task` / Claude Code `Agent` — vendor-agnostic).

When the harness **cannot** isolate a context, **do not** run the phase inline. Fall back to the
copy-pasteable launch command the calling skill prints for no-chain runs (or the phase skill
prints itself), give it to the user, and **stop**.

## Worker prompt

Fill every `<placeholder>`. The worker locates and follows the named skill's SKILL.md itself.

```
Read and follow the SKILL.md for `/<skill-name>` (same skill collection as the caller).
Do not wait to be handed the skill body.

Pipeline worker: your closing hand-off (launch commands, "/clear and run", next-phase
suggestions) is the parent's job. Do not print it, and do not start any other phase.

Input: <url, id, or project-relative path>

When finished, return ONLY:
- status: ok | failed | blocked-questions
- artifact: project-relative path of the file this phase writes (or the ticket file, for fetch)
- extra-artifacts: any other project-relative paths this phase wrote (attachments, review file, …)
- recommendation: only when the hop table asks for it
- warnings: short; omit if none
- questions: only when status is blocked-questions — the exact questions for the user

Do not echo the ticket, review, requirements, or plan body.
```

A hop that needs extra fields or a different task statement (for example "apply this
requirements file directly") says so in the calling skill's hop table.

After each hop, tell the user the artifact path in one short line (and any warnings). Then
continue — except at a gate.

## Grilling (refine and plan)

Refine and plan skills interview the user. Prefer that the worker's AskUserQuestion /
AskQuestion surfaces to the user directly while it runs.

If questions **cannot** bubble from the child, the worker stops with
`status: blocked-questions`. Ask the user those questions (one at a time if the phase skill
would), then **resume that same worker** with the answers. Do **not** spawn a new worker
mid-grill.

## Plan gate

After a plan worker returns, print the `.PLAN.md` path and **ask whether to execute**. Do not
launch execute until the user says yes. If they decline, stop and leave the plan on disk. Execute
always runs in a **new** worker that gets the plan file only.

## Boundaries

- No commit, branch, push, or PR unless the user asks (workers inherit the git read-only rule).
- Do not modify the tracker or the PR; fetch is read-only.

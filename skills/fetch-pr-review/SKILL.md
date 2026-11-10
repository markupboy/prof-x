---
name: fetch-pr-review
version: 1.0.0
description: |
  Fetch all reviewer comments from a pull request URL (GitHub or Gitea)
  and save them as a self-contained markdown PR-REVIEW file in the task's
  planning directory. Fetch only — no fixing or replying. Use when asked to
  "fetch the PR review", "save the review comments", "pull comments from this
  PR", or "/fetch-pr-review".
allowed-tools:
  - Read
  - Write
  - Grep
  - Glob
  - Bash
  - Agent
  - AskUserQuestion
---

# PR review fetcher

**Fetch only** — capture the review feedback left on a pull request; never fix code, reply, or
judge the comments. Output is a self-contained `.PR-REVIEW.md` a fresh session can pick up and act
on. Once it's written, the later phases run as isolated subagents (see [Continue](#continue))
unless the input says `fetch only` / `--no-chain`, or carries a `Chain: no` line.

## Source & access

Identify the platform from the PR URL host. Fetch with the matching CLI — do not use a
GitHub or Gitea MCP:

- `github.com` → **`gh`**
- any other host (self-hosted Gitea) → **`tea`**

Do not guess flags: `gh --help` / `tea --help` and the subcommand help. If the matching CLI is
not on PATH, **STOP** and tell the user to install it. If the input is ambiguous, ask — don't
guess.

## Golden rule: never assume — ask

Every uncertainty is confirmed with the user before proceeding: a thread's resolved status, the
planning directory, the slug, anything ambiguous in between. A plausible guess is a question, not
an answer.

## Your task

1. **Resolve the input.** Accept a full PR URL; extract repo/project and PR id. If unrecognizable,
   ask.
2. **Fetch the PR metadata** — title, description, source/target branch, state, author, linked
   ticket — and **all feedback**:
   - inline review threads (file, line, code context, full reply chain);
   - top-level review verdicts (approve / request changes / …) with their summary text;
   - general conversation comments;
   - bot comments (CI, linters, coverage, …) — captured too, but grouped separately from human
     feedback.
3. **Determine each thread's status** (see Status flags).
4. **Decide the output directory** — the planning directory of the task the PR belongs to,
   following the project's/user's convention for where plans live (default: `.agents/plans/`).
   Guess the task's existing home from PR context (linked ticket id, branch name, PR title) — its
   `<id>-<slug>/` subdirectory, or the shared parent/group directory holding its
   `<id>-<slug>.TICKET.md` when the ticket lives flat there — and **confirm the guess with the
   user**; when not sure, always ask. If no matching exists, propose a new `<id>-<slug>` (ticket id
   prefix when bound to one, kebab-case slug from the PR title), confirm, and create it.
5. **Pick the file name** — `<slug>.PR-REVIEW.md`, where `<slug>` is the planning directory name —
   in a shared directory, the ticket's own `<id>-<slug>` instead (e.g.
   `1234-some-task.PR-REVIEW.md`). If it already exists and this is a new review round, write
   `<slug>.PR-REVIEW-2.md`, `-3`, … — **never overwrite**; history per round is kept on purpose.
6. **Write the document** (see structure below).
7. **Print the result** — project-relative paths, then [Continue](#continue).

## Status flags

Capture **every** comment, resolved or not, with its state from the platform's own signal (e.g.
GitHub thread resolution, Gitea review conversation state):

- **Open / active** → actionable; no flag needed.
- **Resolved** (closed, fixed, won't fix, …) → keep it, marked **resolved**, with the platform's
  original status verbatim — `wontFix` is resolved but carries different intent than `fixed`.
- **Outdated** (anchored to code later commits changed) → distinct **outdated** flag, never merged
  into resolved: the code moved, but **the concern may still be valid** — say so in the document.
- **Unclear** — the platform gives no clear signal, or the thread reads ambiguous (e.g. a reply
  says "done" but the thread is still open) → **ask the user** how to mark it; never decide alone.

## Document structure

Must stand on its own: a fresh session with no access to the PR must be able to locate every spot
in the code and understand every piece of feedback without re-fetching.

```markdown
# PR review: <title>

> **Source** [<PR id>](<url>)
> **Branch** <source> → <target>
> **State** {open/merged/…}
> **Author** {display name}
> **Linked ticket** [<id>](<url>) — omit if none
> **Fetched** {today YYYY-MM-DD}

## Review verdicts        — one per reviewer: verdict + summary text
## Inline threads         — one ### per thread: `path:line` + the opening quote, quoted code
                            context/diff hunk, comments oldest first as <author> — <date>,
                            status flag
## General comments       — non-inline human conversation, oldest first
## Bot comments           — automated feedback, grouped by bot
```

Omit empty sections. Quote file paths, code, identifiers, and user-facing strings **verbatim** —
never alter or translate them.

## Boundaries

- The PR stays untouched — fetching is **read-only**: no replies, no resolving threads, no votes,
  approvals, or edits.
- **Do not** fix, analyze, or triage the feedback — capture and flag only.
- The only files you create: the `.PR-REVIEW.md` (and its planning directory if new).
- These boundaries bind the fetch itself; later phases are workers that follow their own skills.

## Continue

State clearly when the fetch is done, using **project-relative paths**. List any thread whose
status needed a user decision and how it was marked.

### Chain (default)

Unless the input says `fetch only` / `--no-chain` or carries `Chain: no`, you now become the
thin parent of [../implement/pipeline.md](../implement/pipeline.md) — read it and follow it. No
`/clear`, no pasted launch commands. Hops, each a new isolated worker, serial:

| Hop | Worker task | Input | Expected artifact |
| --- | --- | --- | --- |
| Refine | skill `refine-pr-review` | the `.PR-REVIEW.md` | `artifact`: `*.PR-REVIEW.REQUIREMENTS.md`, or `none` when every verdict is push back; `extra-artifacts`: the `.ANSWERS.md`; also return `recommendation: execute \| plan` and `lessons: yes \| no` |
| Plan | skill `create-implementation-plan` | that `.REQUIREMENTS.md` | `*.PLAN.md` |
| Gate | — | plan gate from pipeline.md | user's yes/no |
| Execute | skill `execute-plan` | that `.PLAN.md` | (code) |
| Execute directly | task: "Apply `<path>.PR-REVIEW.REQUIREMENTS.md`, then run the project's validation (lint, tests, build). No commit, branch, or PR." | that `.REQUIREMENTS.md` | (code; return the validation result) |

Refine is an interactive per-comment triage, so it follows the grilling and resume rules in
pipeline.md.

After refine:

- `artifact: none` → stop. Report the ANSWERS path; there is nothing to plan or execute.
- Otherwise tell the user the worker's `recommendation` and ask: **execute directly**, **plan
  first**, or **stop**. Never pick for them.
  - *Plan first* → Plan → Gate → Execute.
  - *Execute directly* → Execute directly. It needs no plan, so no plan gate; asking at this
    choice is the approval.

When execution finishes, report its status and the validation it ran. Then remind the user the
ANSWERS file is theirs to post manually once the fixes land — nothing is posted to the PR. If
refine returned `lessons: yes` and `/self-improve` is installed, offer
`/self-improve Persist the lessons listed under Lessons in <path>.PR-REVIEW.ANSWERS.md` and
run it only on their yes. No commit, branch, or PR unless the user asks.

### No chain / no isolation

When chaining is off, or the harness can't isolate subagents, hand off the next phase as a
**single copy-pasteable launch command** — session name and prompt combined, so one paste starts
the session. Use the launch syntax of the agent tool in use (vendor-agnostic — `claude` below is
only the example), naming the session `refine-pr-<slug>`:

```
claude --name refine-pr-<slug> "/refine-pr-review <output-dir>/<slug>.PR-REVIEW.md"
```

Then offer the alternative — clearing the current session instead (vendor-agnostic — `/clear`
below is only the example; use the clear command of the agent tool in use):

OR /clear and run:

```
/refine-pr-review <output-dir>/<slug>.PR-REVIEW.md
```

# Prof-X

!["To me, my X-Men."](https://blake-walters.com/images/profx.webp)
_© Marvel Characters, Inc. / Marvel Comics. All rights reserved._

**Prof-X is an opinionated setup of Claude Code to assist in my day-to-day AI coding assistant needs, both personally and professionally.**

Included here are skills for plan review, code review, and rules for
consistent agent behavior.

### Included skills

| Skill              | Mode                    | What it does                                                                           |
| ------------------ | ----------------------- | -------------------------------------------------------------------------------------- |
| `/spec`            | Principal engineer      | Interrogate intent across five phases, then file a backlog-ready Linear issue          |
| `/fetch-ticket`    | Intake                  | Fetch tracker tickets into self-contained `.TICKET.md` files, then continue as isolated subagents (`fetch only` stops after the file) |
| `/review-ticket`   | Pre-pickup triage       | Compare a ticket (or set) against the codebase and save high-cost questions before work starts |
| `/verify-understanding` | Product owner     | Teach-back conversation over a ticket review: you explain the feature, it steers and corrects until you're ready to implement |
| `/refine-ticket`   | Principal engineer      | Grill a ticket or idea into a verified REQUIREMENTS document — the what, not the how   |
| `/create-implementation-plan` | Staff engineer | Turn REQUIREMENTS into a structured PLAN.md a fresh session can execute                |
| `/execute-plan`    | Implementer             | Apply a PLAN.md in a clean session — plan only, then project validation                |
| `/implement`       | Orchestrator            | Isolated hops: fetch → review → refine → plan, pause, then execute-plan (shared rules in `implement/pipeline.md`) |
| `/diagnose`        | Support engineer        | Validate a Linear support ticket against the code, replicate with you if needed, then plan the fix for approval and execute it |
| `/start-vibing`    | Staff engineer          | Idea → running app on the canonical stack, with one feature working end to end          |
| `/review`          | Paranoid staff engineer | Find the bugs that pass CI but blow up in production. Not a style nitpick pass         |
| `/pr-review`       | Paranoid staff engineer | Review a PR or branch, never posting. Under 400 changed lines: a light local pass with pasteable comments. 400+: a full, ticket-aware review saved to `pr_reviews/`. Force a depth with `light`, `full`, or `pedantic` |
| `/draft-pr-review` | Pair reviewer           | Turn light `/pr-review` output or a saved full `/pr-review` file into a pending GitHub review with inline comments, a summary, and a suggested verdict; never submits |
| `/fetch-pr-review` | Review secretary        | Capture every comment on a PR URL into a self-contained `.PR-REVIEW.md`, then triage and fix as isolated subagents (`fetch only` stops after the file); never posts to the PR |
| `/refine-pr-review` | Author's advocate      | Triage a fetched PR-REVIEW file with the user, draft replies, and write REQUIREMENTS for accepted changes |
| `/extract-pr-review-rules` | Review archivist | Turn the conventions a repo's reviewers keep enforcing in inline PR comments into rules in the project's topic docs, via `/self-improve`; re-runs pick up only newer comments |
| `/pr-feedback`     | Author's advocate       | Validate a GitHub PR review thread against the code, then PROCEED, CLARIFY, or PUSH BACK — replies to the thread only with explicit permission |
| `/dependency-bumps` | Dependency steward     | Triage open Renovate / Dependabot PRs against how the repo uses each dependency, then merge the safe ones in sequence on green CI |
| `/handover`        | Author                  | Package a finished change as a reviewer-facing PR description / handover doc           |
| `/self-review`     | Author as maintainer    | Review your own changeset until merge-ready and write a compact report proving it      |
| `/fresh-eyes-review` | Fresh reviewer        | Hand a changeset to a reviewer with a clean context so it catches what the author's session reads past; `/self-review` runs it |
| `/squash-description-fix` | Author           | Clean up a GitHub auto-generated squash-merge message: drop PR-internal commits, collapse co-authors, make it readable |
| `/rebase-from-main` | Author                 | Rebase the current branch onto the latest upstream main, resolve conflicts, then offer a force push with lease |
| `/fix-ci`          | Author                  | Diagnose why the current branch's PR fails CI, plan the fix for your approval, push it, then watch CI until it passes |
| `/babysit-pr`      | Author                  | Watch your PR and fix CI failures, review feedback and merge conflicts on its own branch until it's ready to merge |
| `/open-pr`         | Release engineer        | Sync main, run test, push, open a draft PR. For a ready branch, not for deciding what to build |
| `/browse`          | QA / dogfooding         | Drive headless Chromium via `playwright-cli` — navigate, interact, assert, diff, screenshot |
| `/testing-gaps`    | QA lead                 | Find the behaviors a change leaves untested, ranked by blast radius, each with a concrete test case |
| `/create-manual-test-instructions` | QA | Turn a ticket or REQUIREMENTS into a concise `.MANUAL-TEST.md` a non-author can follow |
| `/memory-doctor`   | Housekeeping            | Drain project agent-memory: relocate each block into a user-controlled home or archive it |
| `/context-checkup` | Housekeeping            | Measure what auto-loads into session context and rank reversible trims by tokens saved |
| `/use-conversational-language` | Copy editor | Write human-facing text in a concise, natural voice without changing what it says |
| `/self-improve`    | Housekeeping            | Turn a correction you gave the agent into a lasting edit to the skill, doc or check that should have caught it; applies only on your approval |
| `/compact-skill-creator` | Editor | Create or refine a skill so it carries all its rules in the least text; `/self-improve` routes skill edits through it |
| `/compact-docs-writer` | Editor | Rewrite an agent-read doc in the least text without losing a rule, shown as a diff with a measured word count; `/self-improve` routes doc edits through it |
| `/explain-in-plain-language` | Explainer | Word explanations, questions, and human-read documents so a fluent, often non-native reader gets them on the first read |

### Included rules

| Rule | What it does |
| ---- | ------------ |
| `git-read-only-by-default` | Keeps Git read-only unless the user explicitly requests a write action |
| `no-nonsense-comments` | Short, durable comments that make sense without session context. Uses `/use-conversational-language` for any it writes |
| `plans-directory` | Saves planning documents in a consistent project-relative directory structure |
| `self-contained-docs` | Makes plans and design documents concise and executable without prior context |
| `write-realistic-texts` | Applies a conversational voice and explicit publication approval to user-authored text |

## Who is this for

Me and only me, really. I have no intention of this being used in its entirety end-to-end by other individuals. I've drawn inspiration from [gstack](https://github.com/garrytan/gstack) and other sources and refined for my own use. I suspect folks looking at this repo will do the same.

## Installation

> Install prof-x: run `git clone https://github.com/markupboy/prof-x.git ~/.claude/skills/prof-x && cd ~/.claude/skills/prof-x && ./setup` (this also installs the `pr-review-toolkit` plugin that `/pr-review` depends on — see [Requirements](#requirements)) then add a "prof-x" section to CLAUDE.md that lists the available skills: /spec, /fetch-ticket, /review-ticket, /verify-understanding, /refine-ticket, /create-implementation-plan, /execute-plan, /implement, /diagnose, /start-vibing, /review, /pr-review, /draft-pr-review, /fetch-pr-review, /refine-pr-review, /extract-pr-review-rules, /pr-feedback, /dependency-bumps, /handover, /self-review, /fresh-eyes-review, /squash-description-fix, /rebase-from-main, /fix-ci, /babysit-pr, /open-pr, /browse, /testing-gaps, /create-manual-test-instructions, /memory-doctor, /context-checkup, /self-improve, /compact-skill-creator, /compact-docs-writer, /use-conversational-language, /explain-in-plain-language.

### What gets installed

- Skill files (Markdown prompts) in `~/.claude/skills/prof-x/skills/` (or `.claude/skills/prof-x/skills/` for project installs)
- `setup` symlinks every skill directory up into the Claude Code skills dir (e.g. `~/.claude/skills/review` → `prof-x/skills/review`) so each `/skill` is discoverable
- `setup` also symlinks every skill into Cursor's personal skills dir (`~/.cursor/skills/review` → `prof-x/skills/review`), so the same skills are available in Cursor (the dir is created if missing)
- Rule files in `~/.claude/skills/prof-x/rules/`; `setup` links them as always-on personal rules in Claude Code (`~/.claude/rules/*.md`) and Cursor (`~/.cursor/rules/*.mdc`)
- `setup` also installs the `pr-review-toolkit` plugin (idempotent — skipped if already present; see [Requirements](#requirements))

Everything lives inside `.claude/` and `.cursor/`. Nothing touches your PATH or runs in the background.

### Requirements

Most skills only need `git` plus the host CLIs (`gh` for GitHub, `tea` for Gitea, `linear` for Linear). A few skills have extra dependencies.

`/start-vibing` needs a working local toolchain, since it builds and runs a real application:

- **Node 22+**, **pnpm 10** (`corepack enable && corepack prepare pnpm@10.33.0 --activate`), and a **running Docker daemon** for the Postgres container. The skill preflights all three and stops early rather than failing halfway through a scaffold.
- `--deploy` additionally assumes access to `gitea.hoth.cc` and the `hoth.cc` manifests repo. It always confirms before creating a remote repo or pushing a manifest.

`/browse` requires the official **`playwright-cli`** binary (`@playwright/cli`) on `PATH`:

- Install with `brew install playwright-cli` (macOS) or `npm install -g @playwright/cli@latest`. The skill also falls back to a local `npx --no-install playwright-cli` if a project pins it.
- First run may prompt to download a Chromium build (`playwright-cli install-browser`). Nothing is bundled with prof-x.

`/fetch-ticket`, `/fetch-pr-review`, and `/pr-review` pick a CLI from the URL or ticket id: `github.com` → `gh`; `linear.app` / a Linear key → `linear`; any other git/issue host → `tea`. Do not use GitHub, Gitea, or Linear MCP. Without the matching CLI they stop (`/fetch-ticket`, `/fetch-pr-review`) or fall back to a local three-dot git diff (light `/pr-review`). `/refine-pr-review` is file-in/file-out: it never posts to the PR. `/draft-pr-review` is GitHub-only (`gh`) and its single write is creating a pending review; it never submits it. It drafts either light `/pr-review` output or the latest `/pr-review` file in `pr_reviews/`, and never edits that file.

`/pr-feedback` is GitHub-only and read-only against GitHub by default:

- **`gh` (required).** The feedback thread and PR context come from `gh api` (REST + GraphQL) — there is no Gitea path. Clarifying questions and push-back drafts are produced in the session for the author to post themselves; the skill never replies to a thread on its own initiative, but it may post a user-confirmed reply when explicitly asked. Resolving threads or any other mutation stays off-limits.

`/dependency-bumps` picks `gh` or `tea` from the current repo's `origin` remote and stops without it. It is read-only until you choose which PRs to merge; then it updates each branch on the forge, waits for required CI, and squash-merges, one PR at a time. It never force-pushes, bypasses checks, or merges a PR it did not judge safe.

`/pr-review` has two extra dependencies:

- **`pr-review-toolkit` (required for full and pedantic).** Those modes wrap it — `/pr-review` invokes `/pr-review-toolkit:review-pr` to do the actual analysis, then adds Linear-awareness and file output on top. `./setup` installs it for you (`claude plugin install pr-review-toolkit@claude-plugins-official`); without it, full and pedantic cannot run (light does not need it).
- **`linear` CLI (optional, full and pedantic only).** When present, `/pr-review` fetches the linked Linear ticket and scores the PR against its acceptance criteria. When absent, it degrades gracefully — it notes the ticket reference but skips the criterion-level analysis. No Linear key in the branch/PR means this is skipped entirely.

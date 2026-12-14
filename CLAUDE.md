# prof-x development

## Project structure

```
prof-x/
├── skills/           # slash-invoked skills (each dir has SKILL.md)
│   ├── spec/             # /spec (interrogate intent → file a Linear issue)
│   ├── fetch-ticket/     # /fetch-ticket (tracker issue → .TICKET.md)
│   ├── review-ticket/    # /review-ticket (pre-pickup triage → .TICKET-REVIEW.md)
│   ├── verify-understanding/ # /verify-understanding (teach-back over a .TICKET-REVIEW.md before implementing)
│   ├── refine-ticket/    # /refine-ticket (ticket/idea → verified REQUIREMENTS)
│   ├── create-implementation-plan/ # /create-implementation-plan (REQUIREMENTS → PLAN.md)
│   ├── execute-plan/     # /execute-plan (PLAN.md → implement + validate)
│   ├── implement/        # /implement (isolated fetch → review → refine → plan → execute)
│   ├── diagnose/         # /diagnose (support ticket → validate/replicate → fix plan → execute)
│   ├── start-vibing/     # /start-vibing (idea → running app) + stack-app.md, stack-service.md
│   ├── review/           # /review + checklist.md (pre-landing review)
│   ├── pr-review/        # /pr-review (light <400 lines, else full via pr-review-toolkit; light|full|pedantic override)
│   ├── draft-pr-review/ # /draft-pr-review (pr-review output → pending GitHub review)
│   ├── fetch-pr-review/  # /fetch-pr-review (capture PR comments → .PR-REVIEW.md)
│   ├── refine-pr-review/ # /refine-pr-review (triage a fetched PR-REVIEW → replies + REQUIREMENTS)
│   ├── extract-pr-review-rules/ # /extract-pr-review-rules (reviewer comments → project topic-doc rules via self-improve)
│   ├── pr-feedback/      # /pr-feedback (validate a PR review thread → proceed / clarify / push back)
│   ├── dependency-bumps/ # /dependency-bumps (triage Renovate/Dependabot PRs → merge the safe ones in sequence)
│   ├── handover/         # /handover (package a finished change for review)
│   ├── self-review/      # /self-review (author-side merge-ready review + report)
│   ├── fresh-eyes-review/ # /fresh-eyes-review (fresh-context reviewer pass over a changeset; used by /self-review)
│   ├── squash-description-fix/ # /squash-description-fix (clean a GitHub auto-generated squash message)
│   ├── rebase-from-main/ # /rebase-from-main (rebase onto latest upstream main, fix conflicts, offer force-with-lease push)
│   ├── fix-ci/           # /fix-ci (failing PR CI → diagnose → approved fix → push → watch until green)
│   ├── babysit-pr/       # /babysit-pr (watch a PR → fix conflicts, CI, review feedback → ready to merge)
│   ├── open-pr/          # /open-pr (release workflow → draft PR)
│   ├── browse/           # /browse (Playwright-cli QA / dogfooding browser)
│   ├── testing-gaps/     # /testing-gaps (find untested behaviors in a diff, ranked, with test cases)
│   ├── create-manual-test-instructions/ # /create-manual-test-instructions (ticket → .MANUAL-TEST.md)
│   ├── memory-doctor/    # /memory-doctor (drain/relocate project agent-memory)
│   ├── context-checkup/  # /context-checkup (audit auto-loaded startup context → ranked trims)
│   ├── self-improve/     # /self-improve (correction → approved edit to the governing skill, doc or check)
│   ├── compact-skill-creator/ # /compact-skill-creator + scripts/check-skill.sh (lean SKILL.md authoring)
│   ├── compact-docs-writer/ # /compact-docs-writer + scripts/check-doc.sh (lean agent-read docs)
│   ├── use-conversational-language/ # /use-conversational-language (natural voice for human-facing text)
│   └── explain-in-plain-language/ # /explain-in-plain-language (first-read clarity for explanations and human-read docs)
├── rules/            # always-on agent rules
│   ├── git-read-only-by-default.md # require explicit approval for Git writes
│   ├── no-nonsense-comments.md # durable, context-free code comments
│   ├── plans-directory.md # consistent location and naming for planning documents
│   ├── self-contained-docs.md # concise documents executable without prior context
│   └── write-realistic-texts.md # natural voice and approval for user-authored text
├── setup             # registers skills and rules (Claude Code + Cursor) + installs pr-review-toolkit
├── README.md
├── CHANGELOG.md
├── VERSION           # 3-digit semver, bumped by /open-pr
└── LICENSE
```

Each skill is a directory containing a `SKILL.md` (pure Markdown prompt, no code).
There is no build step and prof-x ships no binary of its own — it's a skill/prompt
collection. (`/browse` is the one skill that drives an *external* binary, the official
`playwright-cli` / `@playwright/cli`; it is not bundled.)

## Deploying to the active skill

The active install lives at `~/.claude/skills/prof-x/`, and `setup` symlinks each
skill directory up into `~/.claude/skills/` (e.g. `~/.claude/skills/review` →
`prof-x/skills/review`) so each `/skill` is discoverable. It also symlinks each skill into
Cursor's personal skills dir at `~/.cursor/skills/` (e.g. `~/.cursor/skills/review` →
`prof-x/skills/review`; created if missing) so the same skills work in Cursor. Rules are
symlinked into `~/.claude/rules/` (`.md`) and `~/.cursor/rules/` (`.mdc`).
Because the installed links point into the clone, pulling latest is all that's needed — no rebuild.

After making changes:

1. Push your branch (or merge to `main`).
2. Update the clone: `cd ~/.claude/skills/prof-x && git fetch origin && git reset --hard origin/main`
3. Re-run `./setup` only if you added a **new** skill or rule (to create its symlink)
   or need to (re)install the `pr-review-toolkit` plugin.

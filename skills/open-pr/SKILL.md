---
name: open-pr
version: 1.0.0
description: |
  Open PR workflow: rebase onto origin/main, run tests, review diff, bump VERSION, update CHANGELOG, commit, push, open a draft PR.
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - AskUserQuestion
---

# Open PR: Fully Automated PR Workflow

You are running the `/open-pr` workflow. This is a **fully automated** workflow: the user said `/open-pr`, which authorizes the rebase, commit, push, and PR creation below, so run straight through and output the PR URL at the end. The one exception is published text: draft the commit messages and the PR title and body with `use-conversational-language`, show them, and commit or create the PR only after an explicit go-ahead on that wording.

**Only stop for:**

- On `main` branch (abort)
- Merge conflicts that can't be auto-resolved (stop, show conflicts)
- Test failures (stop, show failures)
- Bugbot reports findings and user chooses to abort or fix (not ignore) — see Step 3.5
- Pre-landing review finds CRITICAL issues and user chooses to fix (not acknowledge or skip)
- MINOR or MAJOR version bump needed (ask — see Step 4)

**Never stop for:**

- Uncommitted changes (always include them)
- Version bump choice (auto-pick PATCH — see Step 4)
- CHANGELOG content (auto-generate from diff)
- Multi-file changesets (auto-split into bisectable commits)

---

## Step 1: Pre-flight

1. Check the current branch. If on `main`, **abort**: "You're on main. Run this from a feature branch."

2. Run `git status` (never use `-uall`). Uncommitted changes are always included — no need to ask.

3. Run `git diff main...HEAD --stat` and `git log main..HEAD --oneline` to understand what's going into the PR.

---

## Step 2: Rebase origin/main (BEFORE tests)

Fetch and rebase `origin/main` into the feature branch so tests run against the rebased state:

```bash
git fetch origin main && git rebase origin/main
```

**If there are merge conflicts:** Try to auto-resolve if they are simple (VERSION, schema.rb, CHANGELOG ordering). If conflicts are complex or ambiguous, **STOP** and show them.

**If already up to date:** Continue silently.

---

## Step 3: Run tests (on rebased code)

Detect the project's test command and run it directly, then check the exit status. Use the first that applies (run more than one if the repo is polyglot):

- `package.json` with a `test` script → run with the detected package manager (`pnpm test` / `yarn test` / `npm test`; pick based on the lockfile present)
- Rails / Ruby (`bin/rails`, `Rakefile`, `Gemfile`) → `bin/rails test` (or `bundle exec rspec` if `spec/` exists)
- Python (`pytest.ini`/`pyproject.toml`/`tests/`) → `pytest`
- Go (`go.mod`) → `go test ./...`
- A `Makefile` with a `test` target → `make test`

Run each detected suite and capture its exit code and the tail of its output.

**If any suite exits non-zero (or no test command can be detected and the project clearly has tests):** Show the failures and **STOP**. Do not proceed.

**If all pass:** Continue silently — just note the counts briefly for the PR body.

---

## Step 3.5: Pre-Landing Review

Review the diff for structural issues that tests don't catch.

1. Resolve and read the checklist — its install location varies, so find the first path that exists:

   ```bash
   ls .claude/skills/review/checklist.md \
      ~/.claude/skills/review/checklist.md \
      ~/.claude/skills/prof-x/skills/review/checklist.md 2>/dev/null | head -1
   ```

   Read the first hit. If none of the paths exist, **STOP** and report the error.

2. **Bugbot (if available).** Available when `~/.cursor/skills-cursor/review-bugbot/SKILL.md`
   exists **or** this session can launch a `bugbot` subagent:

   ```bash
   ls ~/.cursor/skills-cursor/review-bugbot/SKILL.md 2>/dev/null
   ```

   If neither, print `Bugbot skipped — not available in this session.` and continue to
   step 3. Otherwise read that skill and launch **exactly one** `bugbot` subagent
   (`run_in_background: false`, `description: "Bugbot"`, `subagent_type: "bugbot"`) with:

   ```text
   Full Repository Path: <absolute repo path>
   Diff: branch changes
   ```

   If the subagent fails, retry once; if it fails again, note the error and continue.
   If Bugbot returns any findings, output them, then AskUserQuestion with options:
   A) Abort the run, B) Fix the findings and continue, C) Ignore and continue.
   On B, apply the fixes, commit only the fixed files by name
   (`git add <fixed-files> && git commit -m "fix: apply Bugbot findings"`), then **STOP**
   and tell the user to run `/open-pr` again to re-test with the fixes applied.

3. Run `git diff origin/main` to get the full diff (scoped to feature changes against the freshly-fetched remote main).

4. Detect which stack layers apply from the files changed (Ruby/Rails, TypeScript/Node), then apply the review checklist in two passes:
   - **Pass 1 (CRITICAL):** the CRITICAL core items plus the CRITICAL items of any applicable stack layer
   - **Pass 2 (INFORMATIONAL):** all remaining categories (core + applicable stack layers)

5. **Always output ALL findings** — both critical and informational. The user must see every issue found.

6. Output a summary header: `Pre-Landing Review: N issues (X critical, Y informational)`

7. **If CRITICAL issues found:** For EACH critical issue, use a separate AskUserQuestion with:
   - The problem (`file:line` + description)
   - Your recommended fix
   - Options: A) Fix it now (recommend), B) Acknowledge and continue anyway, C) It's a false positive — skip
     After resolving all critical issues: if the user chose A (fix) on any issue, apply the recommended fixes, then commit only the fixed files by name (`git add <fixed-files> && git commit -m "fix: apply pre-landing review fixes"`), then **STOP** and tell the user to run `/open-pr` again to re-test with the fixes applied. If the user chose only B (acknowledge) or C (false positive) on all issues, continue with Step 4.

8. **If only non-critical issues found:** Output them and continue. They will be included in the PR body at Step 8.

9. **If no issues found:** Output `Pre-Landing Review: No issues found.` and continue.

Save any findings — they go into the PR body in Step 8. With no findings, the PR body gets no review section.

---

## Step 4: Version bump (auto-decide)

1. Read the current `VERSION` file (3-digit semver: `MAJOR.MINOR.PATCH`). If there is no version file or it's unreadable, **SKIP THIS STEP**.

2. **Auto-decide the bump level based on the diff:**
   - Count lines changed (`git diff origin/main...HEAD --stat | tail -1`)
   - **PATCH** (3rd digit): bug fixes, small-to-medium changes, typos, config — auto-pick this by default
   - **MINOR** (2nd digit): **ASK the user** — only for new features or significant additions
   - **MAJOR** (1st digit): **ASK the user** — only for milestones or breaking changes

3. Compute the new version:
   - Bumping a digit resets all digits to its right to 0
   - Example: `0.19.1` + PATCH → `0.19.2`; `0.19.1` + MINOR → `0.20.0`

4. Write the new version to the `VERSION` file.

---

## Step 5: CHANGELOG (auto-generate)

1. Read `CHANGELOG.md` header to know the format. If there is no `CHANGELOG.md`, **SKIP THIS STEP**.

2. Auto-generate the entry from **ALL commits on the branch** (not just recent ones):
   - Use `git log main..HEAD --oneline` to see every commit going into the PR
   - Use `git diff main...HEAD` to see the full diff against main
   - The CHANGELOG entry must be comprehensive of ALL changes going into the PR
   - If existing CHANGELOG entries on the branch already cover some commits, replace them with one unified entry for the new version
   - Categorize changes into applicable sections:
     - `### Added` — new features
     - `### Changed` — changes to existing functionality
     - `### Fixed` — bug fixes
     - `### Removed` — removed features
   - Write concise, descriptive bullet points
   - Insert after the file header (line 5), dated today
   - Format: `## [X.Y.Z] - YYYY-MM-DD`

**Do NOT ask the user to describe changes.** Infer from the diff and commit history.

---

## Step 6: Commit (bisectable chunks)

**Goal:** Create small, logical commits that work well with `git bisect` and help LLMs understand what changed.

1. Analyze the diff and group changes into logical commits. Each commit should represent **one coherent change** — not one file, but one logical unit.

2. **Commit ordering** (earlier commits first):
   - **Infrastructure:** migrations, config changes, route additions
   - **Models & services:** new models, services, concerns (with their tests)
   - **Controllers & views:** controllers, views, JS/React components (with their tests)
   - **VERSION + CHANGELOG:** always in the final commit

3. **Rules for splitting:**
   - A model and its test file go in the same commit
   - A service and its test file go in the same commit
   - A controller, its views, and its test go in the same commit
   - Migrations are their own commit (or grouped with the model they support)
   - Config/route changes can group with the feature they enable
   - If the total diff is small (< 50 lines across < 4 files), a single commit is fine

4. **Each commit must be independently valid** — no broken imports, no references to code that doesn't exist yet. Order commits so dependencies come first.

5. Compose each commit message:
   - First line: `<type>: <summary>` (type = feat/fix/chore/refactor/docs)
   - Body: brief description of what this commit contains
   - Only the **final commit** (VERSION + CHANGELOG) gets the version tag, e.g. `chore: bump version and changelog (vX.Y.Z)`. Add the attribution trailer the session's instructions call for, if any.

---

## Step 7: Push

Push to the remote with upstream tracking:

```bash
git push -u origin <branch-name>
```

---

## Step 8: Create or Update PR

Pick the PR host based on the remote — repos here are a mix of GitHub and Gitea:

```bash
git remote get-url origin
```

- If the host is `github.com` → create the PR with `gh` (below).
- If the host is a Gitea instance (anything else self-hosted) → parse `owner` and `repo`
  from the remote URL and create the PR with **`tea`** (not a Gitea MCP). Do not guess
  flags: `tea --help` / `tea pulls --help`. Use `tea` to create with `base` = the repo's
  default branch, `head` = the current branch, and `title`/`body` as built below. If
  `tea` is not on PATH, **STOP** and tell the user to install it. If the Gitea host
  can't be determined, fall back to `gh`.

Check whether a PR is already open for this branch:

- GitHub: `gh pr view --json number,url,body` — exits non-zero if none exists.
- Gitea: `tea pulls` (open), filtered to the current branch as head. Consult `tea pulls --help`.

If none exists, continue to **Step 8a**. If one exists, skip create and continue to **Step 8b**.

## Step 8a: Create PR

Build the title and body once, then pass them to whichever path applies:

- **Title:** `<type>: <summary>`
- **Body:**

```
## Why
<1-3 sentences: the problem or motivation behind the change>

## Summary
<bullet points from CHANGELOG>

## Steps to reproduce
<UI changes only — see below; omit the whole section otherwise>

## Pre-Landing Review
<findings from Step 3.5 — omit the whole section if there are none>

## Test plan
- [x] All tests pass (<detected suites>, 0 failures)

🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

**Why:** explain the reason the change exists, not what it does (that's the Summary).
Infer it from the branch name, commit messages, linked ticket, and the diff. Don't ask
the user; if the motivation really can't be inferred, write the best-supported reading
and let the wording go-ahead catch it.

**Steps to reproduce:** include only when the diff changes something a user sees or
interacts with (components, views/templates, styles, copy, frontend routes). Skip it for
backend-only, config, docs, and tooling changes. Write a short numbered list a reviewer
can follow in the running app:
1. Where to start (URL, account/role, required data or flags).
2. What to click or enter.
3. What they should see. For a bug fix, also say what they'd have seen before the fix.

Derive the steps from the diff; don't invent screens or controls that aren't there.

**Pre-Landing Review:** include the section only when Step 3.5 produced findings. If
there were none, leave out the heading entirely.

GitHub path:

```bash
gh pr create --draft --title "<type>: <summary>" --body "<body>"
```

Open the PR as a draft unless the user said otherwise. On a host without draft PRs, open a regular one.

## Step 8b: Update PR

Read the existing PR body (from the check above) and decide whether it needs changes:

- Replace the `## Pre-Landing Review` section with this run's findings (from Step 3.5).
  Resolved items are simply removed — do not mention that they were caught or fixed.
  If this run found nothing, delete the section, heading included.
- Rewrite `## Why`, `## Summary`, and `## Steps to reproduce` _only if_ the core
  functionality of the PR has materially changed or been updated. DO NOT update them with
  references to feedback fixes, test or comment updates, or minor structural changes.
  If the PR now touches UI and has no `## Steps to reproduce`, add it; if it no longer
  does, remove it. If an older PR body lacks `## Why`, add it.

If nothing needs to change, leave the body alone. Otherwise write the edited body back
(keep the title unless the PR's type/summary no longer fits):

- GitHub: `gh pr edit --body "<body>"`
- Gitea: `tea` to edit the PR body (consult `tea pulls --help` / `tea pr --help`). Do not use a Gitea MCP.

**Output the PR URL** — this should be the final output the user sees.

---

## Important Rules

- **Never skip tests.** If tests fail, stop.
- **Never skip the pre-landing review.** If checklist.md is unreadable, stop.
- **Never force push.** Use regular `git push` only.
- **Never ask for confirmation** except for the commit and PR wording go-ahead, MINOR/MAJOR version bumps, Bugbot findings (one AskUserQuestion: abort / fix / ignore), and CRITICAL review findings (one AskUserQuestion per critical issue with fix recommendation).
- **Always use the 3-digit semver format** (`MAJOR.MINOR.PATCH`) from the VERSION file.
- **Date format in CHANGELOG:** `YYYY-MM-DD`
- **Split commits for bisectability** — each commit = one logical change.
- **The goal is: user says `/open-pr`, next thing they see is the review + PR URL.**

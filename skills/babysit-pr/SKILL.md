---
name: babysit-pr
description: Babysit the PR for the current branch, or a given number or URL, fixing CI failures, review feedback and merge conflicts until it is ready to merge.
disable-model-invocation: true
type: flow
license: MIT
metadata:
  version: "1.0"
---

# Babysit PR

Keep a PR moving until it is ready to merge. Uses the `gh` CLI. Argument: PR number or URL; none →
the current branch's PR.

Invoking this authorizes, on the PR's own head branch only: edits, new commits, a plain push, and
after a rebase onto the base branch a `--force-with-lease` push. Nothing else: no merge, amend,
`--no-verify`, push to another branch, review dismissal, thread resolving, or posted reply. Replies
and anything else Git-writing need their own instruction.

## Steps

1. **Preflight.** Stop and tell the user if `gh` is unavailable or unauthenticated, the PR isn't
   open, the working tree is dirty, the head branch isn't checked out, or it lives in a fork you
   can't push to. Never stash or switch branches on your own. Done when you hold the PR number,
   base branch, head branch and head SHA.
2. **Check.** In parallel: `gh pr checks`; reviews and `reviewDecision`; unresolved review threads
   and comments (`gh api`); `mergeStateStatus` and `mergeable`. Done when all four are read.
3. **Triage.** Take the first that applies:
   - **Ready**: checks green, no unresolved actionable feedback, no conflicts, not blocked → step 6.
   - **Pending**: checks running and nothing else to do → step 5.
   - Otherwise fix in this order, all in one round: conflicts, CI failures, review feedback. A
     rebase changes the SHA, so conflicts go first.
4. **Fix.** Done when each item is fixed or handed to the user.
   - **Conflicts**: fetch, rebase onto `origin/<base>`, resolve mechanical conflicts. A conflict
     whose resolution needs a judgment call → abort the rebase and ask.
   - **CI**: read each failed job's log (`gh run view <run> --log-failed`) and find the root cause.
     Branch-caused → fix it and run the job's command locally. Flaky or infra → rerun the failed
     jobs. Also failing on the base branch, or needing secrets or settings you can't change →
     don't fix; report it.
   - **Review feedback**: implement clear, actionable code requests. Subjective, architectural,
     unclear or questionable ones go to the user untouched, each with the reviewer's point and your
     recommendation.

   Commit the round's edits once, worded via `use-conversational-language`, then push (plain, or
   `--force-with-lease` only after a rebase). Push rejected → stop and tell the user.
5. **Watch.** Run `gh pr checks --watch` in the background and wait for its notification. Confirm
   the checks belong to the new head SHA, since runs can take a moment to appear. Done when every
   check on that SHA is finished. Return to step 2.
6. **Report and end** when ready, when only items for the user remain, or after 5 rounds:
   - CI: status, and what was fixed, rerun or left red.
   - Feedback: addressed vs waiting on the user.
   - Merge state.
   - Commits pushed.
   Never merge.

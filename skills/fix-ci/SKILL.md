---
name: fix-ci
description: Diagnose why the current branch's PR fails CI, plan the fix for approval, implement and push it, then watch CI until it passes.
disable-model-invocation: true
type: flow
license: MIT
metadata:
  version: "1.0"
---

# Fix CI

Take a failing PR check to green: diagnose, plan, get approval, fix, push, watch. Uses the `gh` CLI.

Nothing is edited before the user approves the plan. That approval authorizes exactly: the edits, one
commit, and a plain (never forced) push to the branch's own tracking remote, plus rerunning failed
jobs when the plan says so. Merging and any other Git write need their own instruction.

## Steps

1. **Preflight.** Stop and tell the user if `gh` is unavailable or unauthenticated, the working tree
   is dirty, HEAD is detached, or the branch has no open PR (`gh pr view`). Never stash on your own.
   Done when you hold the PR number, head branch and head SHA.
2. **Read CI.** `gh pr checks`. All green → say so and end. Some pending and none failed → go to
   step 6. Otherwise fetch the log of every failed job (`gh run view <run> --log-failed`). Done when
   every failing check has its log read.
3. **Diagnose.** Read-only. Find each failure's root cause from the log and the code, reproducing it
   locally with the job's own command when that's cheap. Classify each as:
   - **Branch-caused**: the diff breaks it.
   - **Flaky or infra**: passes on rerun, or fails before reaching project code.
   - **Pre-existing**: the base branch's latest run fails the same way.
   - **Out of reach**: needs secrets, permissions or settings the agent can't change.

   Keep what you confirmed apart from what you assume. Done when every failing check has a class,
   a root cause and the evidence for it.
4. **Plan and ask.** Present a short plan: per root cause, the fix, the files touched and the local
   command that proves it; for flaky or infra, a rerun of the failed jobs; for pre-existing or out
   of reach, what the user must decide or do. Include the commit message, worded via
   `use-conversational-language`. Ask for approval and stop. Changes requested → revise and ask
   again. Declined → end.
5. **Fix and push.** Apply the plan, then run its local validation; fix until it passes. Commit,
   then push. Push rejected → stop and tell the user; never force. Done when the push succeeded
   and the new head SHA is known, or the rerun was triggered.
6. **Watch.** Run `gh pr checks --watch` in the background and wait for its notification. Confirm
   the checks belong to the new head SHA, since runs can take a moment to appear. Done when every
   check on that SHA is finished.
   - **All green**: report the result and end.
   - **Still failing**: this is a new round. Return to step 2 and ask for approval again before
     touching anything. After 3 failed rounds, stop and report what's still red and what you
     learned.

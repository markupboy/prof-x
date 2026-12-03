---
name: rebase-from-main
description: Rebase the current branch onto the latest upstream main, resolve conflicts, then offer a force push with lease.
disable-model-invocation: true
type: flow
license: MIT
metadata:
  version: "1.0"
---

# Rebase from main

Invoking this skill authorizes exactly two Git writes: the rebase of the current branch, and the
force-with-lease push once the user approves it. Any other write still needs its own instruction.

## Steps

1. **Preflight.** Stop and tell the user if the working tree is dirty, a rebase or merge is already
   in progress, HEAD is detached, or the current branch is the base branch itself. Never stash on
   your own. Done when the branch is clean and on a named, non-base branch.
2. **Fetch the base.** Remote: `upstream` if it exists, else `origin`. Base: that remote's default
   branch (`git ls-remote --symref <remote> HEAD`; offline, the sole existing one of `main`,
   `master`). Fetch it. Done when `<remote>/<base>` is current.
3. **Rebase.** `git rebase <remote>/<base>`. Already up to date → say so and end; there is nothing
   to push.
4. **Resolve conflicts.** For each conflicted file, read both sides plus the replayed commit and
   the base change that collided, then merge so both intents survive; `git add` and
   `git rebase --continue`. Never skip a commit or take one side wholesale (`--ours`, `--theirs`,
   `-X`) without the user's say-so; when the intent of either side is unclear, ask. Done when the
   rebase has finished and `git diff --check` finds no leftover markers.
5. **Report and ask.** Summarize the commits replayed, each conflict, and how it was resolved. Then
   ask whether to force push with lease.
   - **Yes**: `git push --force-with-lease` to the branch's own remote (its tracking remote, never
     `upstream`; none set → ask which). Report the result.
   - **No**: stop. Don't re-ask.

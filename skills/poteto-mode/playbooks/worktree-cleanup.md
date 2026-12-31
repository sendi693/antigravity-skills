### Worktree and cache cleanup

1. Snapshot and audit. Record `df -h /`, then run `scripts/worktree-audit.sh [-b <pr-base-ref>] [repo-path]` (`build-the-lever` (**engineering-principles**)). Without `-b` it checks `MERGED` against `origin/HEAD`, so pass `-b origin/<branch>` when PRs target another branch. It reads paths from `git worktree list`, never hand-typed (`encode-lessons-in-structure` (**engineering-principles**)). It classifies each worktree by size, age, merge state, uncommitted work, PR state, and newest activity, then suggests a bucket.
2. The bucket is advice, not permission (`prove-it-works` (**engineering-principles**)). Cross-check active branches and worktrees with the user before removing anything questionable.
3. Verify usage before deleting. For every `verify-recent-chat` row, or anything you doubt, check active branches and recent commits before deleting.
4. Pause on irreversible loss. `wip:N` is N tracked uncommitted edits. Show the diff and get a decision first, since removing a clean worktree is recoverable from its branch but uncommitted work is gone. `scratch:N` is untracked throwaway, safe to drop, but name the files. Per Autonomy, clean and merged and not-in-use proceeds. `wip` and in-use pause.
5. Prune the confirmed set. Per path, `git worktree remove --force <path>`. If the dir survives on ignored build artifacts, `rm -rf` it, then `git worktree prune`. Branch refs survive, so no commits are lost. Confirm with `df -h /` and re-list.
6. Package caches. Reclaim unused package caches (`pnpm`, `uv`, `yarn`, `go`, `npm`) only when needed and when the user has not asked to keep them.

This is the one playbook that deletes user state with no code review to catch a slip, so the gates above are the review.

**Reply:** `df -h /` before and after with space reclaimed, the worktrees pruned, and a one-line reason for each held back (in-use by which chat, or uncommitted work).

---
name: git-cleanup
description: Delete this session's finished branches locally and switch to the updated default branch.
disable-model-invocation: true
---

# Git cleanup

Run at the end of a piece of work.
Delete the local branches this session finished, then leave the repo on a fresh default branch, ready for new work.
Everything stays local.
Branches on GitHub are left alone.

## 1. Collect candidates

Find the default branch first: read `git symbolic-ref --short refs/remotes/origin/HEAD` and strip `origin/`.
If that ref is missing, use `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`.

Candidates are:

- the current branch, unless HEAD is detached;
- every branch this session created, checked out, pushed, or opened a PR for, recalled from the conversation (stack layers and side branches such as a hotfix count);
- every layer of the current stack.
  If `gh stack view --json` succeeds, add each `branches[].name`.

Drop the default branch and any candidate that no longer exists locally (`git show-ref --verify refs/heads/<branch>`).

Done when you hold a deduplicated list of local branch names.

## 2. Check preconditions

Stop and report if any of these fail.
Change nothing.

- `git status --porcelain --untracked-files=no` prints nothing.
  Untracked files are fine, since they follow the switch.
- `gh auth status` succeeds and `origin` points at GitHub.

## 3. Fetch

```bash
git fetch --prune origin
```

## 4. Classify each candidate

```bash
gh pr list --head <branch> --state all --json number,state
```

| State                                    | Action                                        |
| ---------------------------------------- | --------------------------------------------- |
| any PR is `OPEN`                         | keep, still in review                         |
| otherwise `MERGED` or `CLOSED`           | delete                                        |
| no PR, tip already in `origin/<default>` | delete, every commit is on the default branch |
| no PR, otherwise                         | keep, may hold unpublished work               |

For a branch with no PR, `git merge-base --is-ancestor <branch> origin/<default>` exits 0 when its tip is already in the default branch.

Done when every candidate has an action.

## 5. Switch to the default branch

```bash
git switch <default>
git pull --ff-only
```

If the fast-forward fails, local `<default>` has diverged (usually a commit made on it by accident).
Stop and report it, leaving branches undeleted, so the user resolves it.

## 6. Delete

Run `git branch -D <branch>` for each branch marked delete.
Use `-D` because squash and rebase merges leave the branch looking unmerged to git.
Delete even when the local branch has commits beyond the PR head.
The user accepts that loss.
Record the tip SHA git prints for each.

## 7. Report

- Deleted: each branch with its PR number (or "no PR, already in `<default>`") and tip SHA (restore with `git branch <name> <sha>`).
- Kept: each branch with its reason.
- Now on `<default>` at `<short sha>`, plus the pull result.
- If a kept branch belongs to a stack whose lower layers were deleted, tell the user to run `gh stack sync` to rebase the open layers.

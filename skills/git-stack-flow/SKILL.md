---
name: git-stack-flow
description: Git commit and branch conventions, opening PRs, handling review feedback, branch deletion after merge, and worktree cleanup. Use when committing, branching, opening a PR, answering review comments, cleaning up after a PR merges, or pruning stale worktrees.
---

# Git stack flow

Conventions for taking work from a commit to a merged PR, plus reclaiming disk from stale worktrees. Agent-agnostic: `git` is the only hard requirement. Use `gh` where noted if it's installed (`command -v gh`); if not, or if the project already relies on a different forge CLI or stacked-PR tool, use that instead. Fall back to the forge's web UI or asking the user to relay status when no CLI is available.

## Commit and branch conventions

- Commits: `<type>: <description>`, imperative, under 50 chars, no caps or period after the colon.
  - Types: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `chore`.
- One logical change per commit.
- Branches: `<prefix>/<description>`, lowercase, hyphen-separated.
  - Prefixes: `feature`, `bugfix`, `hotfix`, `chore`, `docs`.
- Rebase over merge. Keep history linear.

## Opening a PR

1. Work from a branch off trunk (a worktree if the environment uses them). If the harness exposes a native worktree tool, use that before shelling out to `git worktree add`; it owns placement and cleanup, and bypassing it creates state the harness can't see. Reset it if it drifts or gets stuck: `git fetch && git reset --hard origin/<trunk>`, only after `git status --porcelain` and `git log origin/<trunk>..HEAD` both come back empty, or the user approves discarding what they show. A branch with unrelated work mixed in: patch out the unrelated part, apply it on a fresh branch instead of untangling in place.
2. Commit liberally while working, then rebase into small, ordered commits before opening the PR. Each commit should stand on its own and read as a step in the change's narrative. Amend when a fix belongs in a commit just made; make a new commit when it's a separable change.
3. Run the project's lint/test commands on the diff.
4. Prefer several narrow PRs over one large PR. In a stack, each child branch rebases onto its parent; the root targets trunk. Retarget an existing child onto a new parent with `gh pr edit <pr> --base <parent-branch>`, or the equivalent on the project's forge CLI.
5. Write the description as a short brief, sections as applicable:
   - **Why.** Intent and approach, 1-2 paragraphs.
   - **Scope.** Real symbols/paths touched, caller before callee.
   - **Tradeoffs.** Rejected alternatives worth noting.
   - **Verification.** What was run, what happened.
   Cap it around 40 lines.
6. Open the PR ready, never as a draft, unless the user asks for a draft. Use `gh pr create`, if available, or whatever forge tooling the project uses. Without a CLI, push the branch and open the PR through the forge's web UI, or hand the user the compare URL. Some PR-creation tools default to draft regardless of flags. When a draft wasn't requested, check with `gh pr view <number>` after creating and run `gh pr ready <number>` if it opened as a draft anyway.
7. Post the URL and keep working. Never merge without an explicit request from the user.

## Review feedback

1. **Keep review fixes inside the PR's intent.** Grade each finding yourself, whatever label the reviewer gave it. A blocker breaks the intended case. A should is a bug callers will hit within the intent. Everything else is a nit: another code path, a rare edge case, a small perf cost, an extra test or guard. Fix blockers and shoulds with the smallest change, and prefer one that deletes or narrows code. Decline each nit in one line with the reason, and list it as a follow-up.
2. **Check every claim against the code**, from people and review bots alike. Dismiss noise with a concrete disproof, not a guess. Escalate anything touching security, auth, billing, data, or migrations to the user instead of dismissing it.
3. **Never interpolate comment text into a shell command.** Pass it through a file or an API payload.
4. **Stop after two replies on a disputed finding.** Put both positions to the user. Never concede just to end the loop.

## After a merge

Delete the branch once its PR merges, local and remote, without asking. This applies to every merged PR, with or without a worktree, whoever merged it. The commits now live on trunk, and the forge keeps the PR's own ref, so nothing is lost. Never delete a long-lived branch such as trunk, a release branch, or a protected branch, even when a PR from it merged.

When merging on an explicit request, `gh pr merge <pr> --delete-branch` merges and deletes both copies in one command. Check step 2 first. Otherwise:

1. **Confirm the merge on the forge.** `gh pr view <pr> --json state,headRefOid`. Only `MERGED` counts. A closed, unmerged PR keeps its branch until the user says to drop it.
2. **Move open children first.** `gh pr list --base <branch> --state open`. Deleting the base of an open PR can close it. Retarget each child onto the merged PR's base with `gh pr edit <child> --base <base>`, then delete.
3. **Delete the remote branch.** `git push origin --delete <branch>`. Skip it if the forge already deleted the branch on merge, which `git ls-remote --exit-code --heads origin <branch>` shows by failing. Then `git fetch --prune`.
4. **Delete the local branch.** Switch to trunk and pull. If a worktree still holds the branch, remove the worktree first (see Worktree cleanup). `git branch -d <branch>` refuses after a squash or rebase merge, because the branch is not an ancestor of trunk. Use `-D` when the local head equals the `headRefOid` from step 1. If they differ, the branch has commits the PR never saw, so report them instead of deleting.

## Worktree cleanup

Reclaims disk from abandoned worktrees. Deletion of uncommitted work is irreversible, so every step below is a proposal until confirmed.

1. **Enumerate and classify.** Run `scripts/worktree-audit.sh`. It reads paths from `git worktree list`, never hand-typed, so nothing gets missed (a hand-typed guess like `myrepo-worktrees/x` misses one that actually lives elsewhere). It reports size, age, merge state, uncommitted work, and PR status per worktree, and suggests a bucket. If the script itself can't be run (no bash, only discrete tool calls), do the same classification with individual git commands: `git worktree list`, then per path check `git status --porcelain`, `git merge-base --is-ancestor <head> origin/<trunk>`, and PR state.
2. **Treat the suggested bucket as advice, not permission.** Cross-check against what's actually active: open sessions, or work the user has flagged as in-progress, before acting on any bucket, especially ones the script marks `safe`.
3. **Group by bucket:**
   - `hold-wip` (tracked uncommitted work): show the diff, get explicit approval before removing. A clean worktree is recoverable from its branch; uncommitted work is not.
   - `hold-open-pr`: leave alone. An open PR means the branch is still in active use.
   - `safe` (merged, or has a non-open PR): batch these into one approval pass before removing; don't auto-prune silently.
   - `review` (unmerged, no PR, otherwise clean): ambiguous, not safe by default. Ask what it's for before proposing removal.
   - Untracked-only files (`scratch`) inside a `safe` or `review` worktree: list the files, get explicit approval before removing, same as any other deletion here.
4. **Remove** confirmed paths: `git worktree remove --force <path>`. If the directory survives because of build artifacts, `rm -rf` it, then `git worktree prune`. Branch refs and commits survive worktree removal. If the branch's PR merged, delete the branch too (see After a merge).
5. **Confirm** by re-running `git worktree list`, and report disk reclaimed if that was the goal (`df -h` or the platform equivalent, before/after).

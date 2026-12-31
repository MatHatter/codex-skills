---
name: git-pr-version-control
description: Verify GitHub PR status, compare open PRs with main, perform authorized sequential merge commits, and publish individually verified annotated version tags for AlphaLion Markets and JobLots.
---

# Git PR version control

Use GitHub as the authority for PR status and Git as the authority for commit ancestry and tags. An open PR may already be represented by equivalent code in main. A merged PR may target a feature branch. Report GitHub state and code presence separately.

## Repository and version rules

| Repository | Checkout | Version increment |
|---|---|---|
| AlphaLionMarkets/trading_platform | `%USERPROFILE%\Desktop\alphalion_markets\trading_platform` | Bump the minor component and reset patch to zero, as in v9.65.0 → v9.66.0 → v9.67.0 |
| MatHatter/joblots | Discover the existing checkout from the workspace and verify its origin | Bump patch unless explicitly instructed otherwise |

Check fetch and push URLs independently and verify the expected owner and name. Inspect `git status --short --branch`, the current branch and, if ownership is unclear, `git worktree list --porcelain`. Keep main in the Desktop AlphaLion checkout and use feature branches in secondary worktrees. Never silently switch a dirty checkout. For ordinary main synchronization, use `git pull --ff-only origin main` only in the clean worktree that owns main. Stop after a failed switch or pull, including before any Docker rebuild. Never blindly stage all files.

Read remote tags with `git ls-remote --refs --tags origin 'refs/tags/v*'`. Parse stable `vMAJOR.MINOR.PATCH` tags numerically, excluding prereleases and non-version tags. Use the highest existing remote stable version. If none exists, obtain an initial version from the user. Recheck before each allocation. On a rerun, first look for an existing local or remote tag with the exact requested PR message and commit so the same PR does not receive a second tag. Stop if the evidence is ambiguous.

## Verify before generating commands

Query GitHub directly, for example with `gh pr view $pr --repo $repo --json number,title,url,state,isDraft,headRefName,headRefOid,baseRefName,mergeable,mergeStateStatus,reviewDecision,mergedAt,mergeCommit`. Verify the exact repository, PR number, title, source, target and state. Fetch the current main ref before checking ancestry. Record the actual merge SHA only from a PR confirmed `MERGED`. For open or closed-unmerged PRs, report the merge SHA and merge ancestry as unavailable. Never use a synthetic PR merge ref or a locally predicted merge SHA for tagging. Verify the latest remote version even when generating commands for later use.

For an audit, verify GitHub state and compare the intended PR diff using its base and head against fetched main. Check ancestry, equivalent patches and, when useful, a local merge simulation. Compare stacked PRs from their intended base. A conflict or changed patch does not establish behavioral equivalence. Flag overlaps for review. An audit does not authorize closing, retargeting, merging or tagging.

## Merge only with authorization

Process approved PRs individually in the requested order, with explicit dependencies called out before starting. Preserve each target branch. Confirm the PR is open, review-ready and approved as required. Check `gh pr checks $pr --repo $repo --required`, the merge status and branch protection. Use `gh pr merge $pr --repo $repo --merge --match-head-commit $verifiedHead`. Never add auto-merge or admin bypass flags. Stop on conflicts, checks, approval, head changes, unsupported merge strategy, or any other blocker. If the command only queues a merge, do not advance until GitHub confirms the merge or report the pending state. Requery GitHub immediately and record the actual merge commit, branch and exact title. If already merged, verify and record it without issuing a merge.

## Tag only when requested

For each merged PR independently:

1. Verify the exact merge SHA identifies a local commit with `git cat-file -t $sha`. If absent, run `git fetch origin $sha` and recheck. If direct SHA fetch fails and the intended target ref still exists, fetch that verified ref and recheck for the same SHA. Stop if the object is unavailable or is not a commit. Never merge a feature branch to obtain the object.
2. Compare against current `origin/main` with `git merge-base --is-ancestor $sha origin/main`. Exit 0 means on main, exit 1 means outside main, and any other exit is an error. Label outside-main tags as historical snapshots.
3. Resolve the version using remote tags and any resumable local tag. Inspect both local and remote refs for the chosen version. To inspect a remote-only tag without overwriting a local tag, fetch its object or fetch it into a dedicated temporary ref. Verify object type `tag`, its peeled commit and its full annotation. Use the exact title followed by a space and `(#NNNN)`. For local annotation inspection, extract the message after the tag headers, ignoring only the final newline.
4. If an existing tag differs in SHA, type or annotation, stop and report it. If the remote tag is correct, skip creation and push. If only the local tag is correct, push that tag. Otherwise create it with `git tag -a $version $sha -m "$title (#$pr)"` and push only `git push origin "refs/tags/${version}:refs/tags/${version}"`. On a push rejection, re-read the remote tag before any retry and stop on any mismatch. Never force, replace or delete tags.
5. Verify the published ref and peeled commit with `git ls-remote origin "refs/tags/$version" "refs/tags/$version^{}"` and verify the remote annotation by inspecting its tag object. Record each successful mapping immediately so the batch can resume.

## Commands and final report

When asked for commands, provide one complete PowerShell block wrapped in `& { ... }`. Include a titled section per PR and separate creation and push logic for each tag. Verify values at runtime. Use single-quoted literals with embedded single quotes doubled, or pass title and other metadata as variables obtained from GitHub. Check `$LASTEXITCODE` immediately after every critical Git and GitHub command and throw on failure. Handle expected sentinel codes explicitly. Never interpolate an unverified SHA, branch, title or version into executable shell source.

After executing requested operations, recheck PR state, branch, exact tag target and annotation, remote publication and current main ancestry. If main synchronization was requested or part of the operation, verify local main equals origin/main in its owning worktree and report any blocker. Show columns Version, PR, Title, Merge SHA, Target Branch, On Main and Remote Tag Status. Report the latest remote version and next available version. Distinguish main releases from feature-branch snapshots. For audits and dry runs, label proposed operations and avoid publishing anything.

Never rebase, squash, force push, hard reset, clean destructively, stash or discard local changes, retarget PRs, bypass required checks, merge unrelated branches, or guess repository details. Existing tagging skills may provide additional read-only diagnostics. Apply this skill's repository-specific rules when generating AlphaLion or JobLots merge and tag commands.

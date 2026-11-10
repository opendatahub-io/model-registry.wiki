# Overview and ownership

Changes flow through the following repositories and branches. Our team owns the first two sync steps; the sustaining team owns the remaining steps.

```mermaid
flowchart TD
    KF["Kubeflow Hub: main"]
    OM["ODH Model Registry: main"]
    OS["ODH Model Registry: stable"]
    RM["RHDS Model Registry: main"]
    RR["RHDS Model Registry: release branch (e.g. rhoai-3.x)"]

    KF -->|"Our team: upstream-sync.yml"| OM
    OM -->|"Our team: sync-branch-stable.yml"| OS
    OS -->|"Sustaining team"| RM
    RM -->|"Sustaining team"| RR

    classDef upstream fill:#f1f5f9,color:#0f172a,stroke:#475569
    classDef ours fill:#dbeafe,color:#172554,stroke:#1d4ed8
    classDef sustaining fill:#fef3c7,color:#451a03,stroke:#92400e
    class KF upstream
    class OM,OS ours
    class RM,RR sustaining
```

This document covers our team's two sync steps, including approvals and manual replacement PRs. The final section describes the handoff to sustaining.

# Kubeflow main to ODH main

## Background

The [Pull GitHub App](https://github.com/apps/pull) previously synchronized kubeflow/hub:main into opendatahub-io/model-registry:main. Following GitHub’s [suspension of the app](https://github.com/wei/pull/issues/674), we introduced a repository-owned GitHub Actions workflow to replace its upstream synchronization functionality.

## Choosing the sync path

Use the [Happy path](#happy-path) only when **all upstream commits in the sync PR should be kept and the PR has no merge conflicts**. If any upstream changes need to be reverted or adjusted for ODH, or the PR has conflicts, follow [Manual superseding PR](#manual-superseding-pr). Include the upstream merge and any necessary revert or adjustment commits in that replacement PR; there is no need to merge the automatic PR first.

## Happy path

The `upstream-sync.yml` workflow opens or reuses a PR named `chore: sync upstream kubeflow/hub main`, from `kubeflow/hub:main` into `opendatahub-io/model-registry:main`. It checks for conflicts and updates labels, but does not resolve conflicts or merge the PR.

To review and merge the sync PR:

1. Review all commits and confirm that their changes should be kept in ODH. Link to the original Kubeflow PRs in your review when useful for traceability.
2. Verify that the workflow has applied the `tide/merge-method-merge` label. The PR must be merged with a **merge commit**, preserving the original upstream commits and their hashes. The workflow uses commit ancestry to determine which upstream commits still need to be synced; do not squash or rebase the sync PR.
3. Ensure the required CI checks pass. Use `/ok-to-test` when needed to authorize CI runs.
4. Obtain the required Prow approvals (`/lgtm` and `/approve`). The `/approve` command must come from an authorized approver in the applicable [OWNERS files](https://github.com/opendatahub-io/model-registry/blob/main/OWNERS). If GitHub reports that an approving review is required, also submit a GitHub **Approve** review.
5. Allow Tide to merge the PR once the required checks and approvals are satisfied.

### Triggering the workflow

The workflow runs every six hours and can also be triggered manually from the repository's [Actions tab](https://github.com/opendatahub-io/model-registry/actions/workflows/upstream-sync.yml) using **Run workflow**. If ODH `main` already contains all upstream commits, it does not create a PR.

## Manual superseding PR

Create a PR manually to supersede the automatic sync PR when upstream changes need to be reverted or adjusted for ODH, or when merge conflicts need to be resolved.

Start from the latest ODH `main`, merge upstream `main` into a working branch, and resolve conflicts or add ODH-specific adjustments there. The following example assumes these remotes:

- `odh`: `https://github.com/opendatahub-io/model-registry.git`
- `upstream`: `https://github.com/kubeflow/hub.git`
- `origin`: your fork of Model Registry

With a clean working tree, run:

```sh
git fetch odh
git fetch upstream
SYNC_BRANCH="sync/upstream-to-odh-$(date +%Y%m%d)"
git switch -c "$SYNC_BRANCH" odh/main
git merge --no-ff --signoff upstream/main
```

If the merge reports conflicts, resolve them in your editor, stage the resolved files with `git add <file>...`, and complete the merge with `git commit -s`. If there are no conflicts, Git creates the merge commit directly.

If an upstream change should not take effect in ODH, add a revert commit on this same working branch with `git revert --signoff <upstream-commit-sha>`. Reverting a merge commit also requires selecting its mainline parent with `-m`; inspect that commit before choosing the parent. Add any other required ODH adjustments as separate commits. This preserves the upstream history while changing its resulting content for ODH.

Push the branch and open the replacement PR against ODH `main`:

```sh
git push --set-upstream origin "$SYNC_BRANCH"
gh pr create --repo opendatahub-io/model-registry --base main \
  --head "<your-username>:$SYNC_BRANCH" \
  --title "chore: sync upstream Kubeflow main into ODH" \
  --label tide/merge-method-merge
```

Explain the conflict resolutions, reverts, or adjustments in the PR description and link to the automatic PR it supersedes. Follow the approval and merge requirements in [Happy path](#happy-path). After the replacement PR is merged, close the superseded automatic PR and link to its replacement.

## Examples

Some examples:

- happy path example: https://github.com/opendatahub-io/model-registry/pull/1937
- manual superseding PR example: https://github.com/opendatahub-io/model-registry/pull/1934

# ODH main to ODH stable

## Happy path

The [sync-branch-stable workflow](https://github.com/opendatahub-io/model-registry/blob/main/.github/workflows/sync-branch-stable.yml) runs on pushes to ODH `main`. It opens or reuses a PR titled `sync: main to stable`, requests review from `model-registry-maintainers`, and applies `Area/Jobs/Sync-stable` and `tide/merge-method-merge`. It creates a PR for review; it does not resolve conflicts or merge the PR itself.

Use the automatic PR when all changes should be kept in `stable` and there are no merge conflicts. Review the changes, ensure required CI passes, obtain Prow approvals (`/lgtm` and `/approve`) from authorized reviewers and approvers for the target branch, and let Tide merge with a **merge commit**. Use `/ok-to-test` when needed to authorize CI. If GitHub reports that an approving review is required, also submit a GitHub **Approve** review.

If the workflow run fails, inspect the failure in the [Actions tab](https://github.com/opendatahub-io/model-registry/actions/workflows/sync-branch-stable.yml) and use **Re-run jobs** when appropriate. This workflow has no **Run workflow** trigger. Re-running it does not resolve merge conflicts.

## Manual superseding PR

If conflicts or stable-specific adjustments prevent use of the automatic PR, use the same approach as [Manual superseding PR](#manual-superseding-pr), with **ODH `stable` as the starting point and PR target**, and **ODH `main` as the merge source**:

```sh
git fetch odh
SYNC_BRANCH="sync/main-to-stable-$(date +%Y%m%d)"
git switch -c "$SYNC_BRANCH" odh/stable
git merge --no-ff --signoff odh/main
```

Resolve conflicts, complete the merge if necessary, and add any stable-specific adjustments on this branch. Preserve changes that are intentionally specific to `stable`. Push the branch to your fork and open a replacement PR against ODH `stable`, applying `Area/Jobs/Sync-stable` and `tide/merge-method-merge`. Follow the approvals and merge requirements above, then close the superseded automatic PR after the replacement is merged.

For example, [PR #1939](https://github.com/opendatahub-io/model-registry/pull/1939) superseded [automatic PR #1932](https://github.com/opendatahub-io/model-registry/pull/1932), resolved a BFF dependency checksum conflict, and preserved stable-specific Tekton pipelines. It received `/lgtm`, `/approve`, and a GitHub **Approve** review, and Tide merged it with a merge commit. That example demonstrates the manual process; it does not establish that GitHub **Approve** is mandatory for every stable sync PR.

# Handoff to sustaining

The sustaining team owns both **ODH Model Registry `stable` → RHDS Model Registry `main`** and **RHDS `main` → release branches**, such as `rhoai-3.x`.

Once changes reach ODH `stable`, the downstream synchronization is handled by the [upstream-auto-merge workflow](https://github.com/red-hat-data-services/rhods-devops-infra/actions/workflows/upstream-auto-merge.yaml). Coordinate failures or manual intervention with sustaining. Release-branch synchronization is also managed by sustaining; its operating procedures are outside this document's scope.

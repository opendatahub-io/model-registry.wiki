the [Pull app](https://github.com/apps/pull) is widely used in ODH for syncing repos, and we use it to sync from upstream Kubeflow, to midstream this `opendatahub-io/model-registry` repo.

# Happy path

**Exec Summary**: Observe a PR named `[pull] main from kubeflow:main` in this Midstream repo, and merge it with merge commit.

There are few gotchas:
- ensure the `tide/merge-method-merge` label is set, this will ensure sync PRs will be merge-committed (not squashed)
- the Pull app checks the commits in this repo with the same hash as from upstream
- ensure your github handle is present as approver in this ODH/model-registry's [OWNERS file](https://github.com/opendatahub-io/model-registry/blob/main/OWNERS).

To manage the PRs by this app:
- ensure `tide/merge-method-merge` label is actually applied in the automatic PR by the app.
- list commits and identify which commit you want to keep, and which you want to ignore
  - for commits to keep, I mention them in a "keep (link)" in the review
  - for commits to skip, I create a revert commit, and I mention them in a "skip (links)" in the review 
- providing the link to the original PR from Kubeflow repo in the review, make it a bit easier to see from upstream where/when it was incorporated midstream.
- use Approve button in GitHub (Changes tab, add your code review as Approve radio button) in addition to `/ok-to-test`, `/lgtm` and `/approve` in the body;
  - this is required since OpenDataHub github org implemented a constraint that at least 1 Approver must github-approve the PR before even a bot can merge it
  - failing to use the github-approval will cause the Tide to report "in merge pool" indefinitely


## Triggering the Happy Path

Not seeing the Pull Request named `[pull] main from kubeflow:main` in this Midstream repo?<br/>
You can prioritize the automatic sync by visiting this link: https://pull.git.ci/process/opendatahub-io/model-registry

# Resolving conflicts

If I need to skip commits or resolve conflict, I generally create a PR _manually_, superseeding the one from the bot.

For example, assuming:

```
odh	git@github.com:opendatahub-io/model-registry.git (fetch)
odh	git@github.com:opendatahub-io/model-registry.git (push)
origin	git@github.com:<your username>/model-registry.git (fetch)
origin	git@github.com:<your username>/model-registry.git (push)
upstream	git@github.com:kubeflow/model-registry.git (fetch)
upstream	git@github.com:kubeflow/model-registry.git (push)
```

and assuming `odh-main` tracks on `odh` remote. If not, you can do so by running the following command:

```shell
git branch --track odh-main odh/main
```

I perform a manual operation like the Pull app and resolve the conflicts with:

```sh
TDATE=$(date "+%Y%m%d")
git checkout main
git pull upstream main
git checkout odh-main
git pull odh main

# I prefer to create a working branch
git checkout -b tarilabs-$TDATE-sync
git merge --signoff upstream/main

# will need to resolve conflicts at this point,
# using editor
# once conflict is resolved it I stage the resolved file

```

you will need to resolve conflicts at this point, using editor, etc.

Once conflicts are resolved, stage the resolved file(s) and continue with:

```sh
git commit -s

# Resolution of conflicts done, time to raise a PR
# git push origin
# the command above will fail giving me the handy copy-paste, below:

git push --set-upstream origin tarilabs-$TDATE-sync

# the command above will give me the URL I follow,
# to which I s/kubeflow/opendatahub-io/ in the redirected URL
echo "You can double-click to follow or copy-paste the URL below:"
echo "https://github.com/opendatahub-io/model-registry/compare/main...tarilabs:model-registry:tarilabs-$TDATE-sync?expand=1&title=periodic%20sync%20upstream%20KF%20to%20midstream%20ODH&labels=tide%2Fmerge-method-merge,approved,lgtm&body=add%20bulletpoint%20of%20each%20commit%20referencing%20upstream%20PRs"
```

at this point, refer back to [guideline for the happy path](#happy-path) and close the superseeded PR.

# Downstream Sync

Once the changes are in the midstream stable branch, they will automatically be synced downstream. If that sync process errors and needs to be manually run, that can be done here: https://github.com/red-hat-data-services/rhods-devops-infra/actions/workflows/upstream-auto-merge.yaml

# Examples

Some examples:
- happy path example: https://github.com/opendatahub-io/model-registry/pull/110#pullrequestreview-2253713300
- resolving conflicts manually example: https://github.com/opendatahub-io/model-registry/pull/105#issue-2450367065:~:text=model%2Dregistry%23234-,(a%20merge%20commit),docker%2Dcompose%20image%20to%20upstream%C2%A0kubeflow/model%2Dregistry%23230),-superseeds%20%23104
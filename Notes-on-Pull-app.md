the [Pull app](https://github.com/apps/pull) is widely used in ODH for syncing repos, and we use it to sync from upstream Kubeflow, to midstream this `opendatahub-io/model-registry` repo.

There are few gotchas:
- ensure the `tide/merge-method-merge` label is set, this will ensure sync PRs will be merge-committed (not squashed)
- the Pull app checks the commits in this repo with the same hash as from upstream

To manage the PRs by this app:
- ensure label is applied.
- list commits and identify which commit you want to keep, and which you want to ignore
  - for commits to keep, I mention them in a "keep (link)" in the review
  - for commits to skip, I create a revert commit, and I mention them in a "skip (links)" in the review 
- providing the link in the review, make it a bit easier to see from upstream where/when it was incorporated midstream.

If I need to skip commits or resolve conflict, I generally create a PR manually, superseeding the one from the bot.

Some examples:
- https://github.com/opendatahub-io/model-registry/pull/110#pullrequestreview-2253713300
- https://github.com/opendatahub-io/model-registry/pull/105#issue-2450367065:~:text=model%2Dregistry%23234-,(a%20merge%20commit),docker%2Dcompose%20image%20to%20upstream%C2%A0kubeflow/model%2Dregistry%23230),-superseeds%20%23104
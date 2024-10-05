These are just some companion notes on the procedure currently used to release Upstream, Midstream model-registry.

## Model Registry itself

At the time of writing, both repos are releasing from tags since there is no requirement for backporting.
Eventually it should be switched to release from a branch (instead of tag).

Assuming:

```
odh	git@github.com:opendatahub-io/model-registry.git (fetch)
odh	git@github.com:opendatahub-io/model-registry.git (push)
origin	git@github.com:<your username>/model-registry.git (fetch)
origin	git@github.com:<your username>/model-registry.git (push)
upstream	git@github.com:kubeflow/model-registry.git (fetch)
upstream	git@github.com:kubeflow/model-registry.git (push)
```

and assuming `odh-main` tracks on `odh` remote.

Prerequisites:
- on main branches, the version indicated by the [pyproject.toml](https://github.com/kubeflow/model-registry/blob/d2312907025adbe83d3faafbecf1474824d055ed/clients/python/pyproject.toml#L3) and [metadadata](https://github.com/kubeflow/model-registry/blob/d2312907025adbe83d3faafbecf1474824d055ed/clients/python/src/model_registry/__init__.py#L3) of the Model Registry Python client is current (that is, is already valorized to the target release number).
- midstream ODH/model-registry main branch is aligned with upstream KF/model-registry main branch.<br/>
you can verify this by checking the latest commit on main from https://github.com/kubeflow/model-registry/commits/main/
is present in https://github.com/opendatahub-io/model-registry/commits/main/

Example for `0.2.3`, where Upstream wants the `-alpha` suffix.

```
git checkout main
git pull upstream main
git tag v0.2.3-alpha
git push upstream v0.2.3-alpha
```

At this point, Upstream is released.
- await GHA complete that push Container images to docker.io or any other KF registry: https://github.com/kubeflow/model-registry/actions
- draft a new release: https://github.com/kubeflow/model-registry/releases/new

```
git checkout odh-main
git pull odh main
git tag v0.2.3
git push odh v0.2.3
git tag py-v0.2.3a1
git push odh py-v0.2.3a1
```

At this point, Midstream is released, both the container image and the Python client on pypi.
- draft a new release: https://github.com/opendatahub-io/model-registry/releases/new

## Model Registry Operator

Assuming:

```
origin	git@github.com:<your username>/model-registry-operator.git (fetch)
origin	git@github.com:<your username>/model-registry-operator.git (push)
upstream	git@github.com:opendatahub-io/model-registry-operator.git (fetch)
upstream	git@github.com:opendatahub-io/model-registry-operator.git (push)
```

- create release branch, example:
```
git checkout main
git pull upstream main
git checkout -b release/v0.2.3
git push upstream release/v0.2.3
```

- create PR ⚠️ targeting the _release branch_ ⚠️ specifically
you can follow this example: https://github.com/opendatahub-io/model-registry-operator/pull/116

- merge the PR
- create [the Release from GitHub](https://github.com/opendatahub-io/model-registry-operator/releases/new), ⚠️ select the _release branch_ ⚠️ , input the new tag (in this example the tag is created from GitHub; alternatively, you could just do the tag manually by checking out the release branch locally--remember to pull!!--and issuing the tag from local machine)

## Wiring to opendatahub-community

You can use this as example: https://github.com/opendatahub-io/opendatahub-community/issues/154#issuecomment-2226812326
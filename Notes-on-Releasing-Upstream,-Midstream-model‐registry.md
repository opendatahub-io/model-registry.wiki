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

and assuming local branch `odh-main` tracks on `odh` remote the main branch.

Prerequisites:
- on main branches, the version indicated by the [pyproject.toml](https://github.com/kubeflow/model-registry/blob/d2312907025adbe83d3faafbecf1474824d055ed/clients/python/pyproject.toml#L3) and [metadadata](https://github.com/kubeflow/model-registry/blob/d2312907025adbe83d3faafbecf1474824d055ed/clients/python/src/model_registry/__init__.py#L3) of the Model Registry Python client is current (that is, is already valorized to the target release number).
- midstream ODH/model-registry main branch is aligned with upstream KF/model-registry main branch.<br/>
you can verify this by checking the latest commit on main from https://github.com/kubeflow/model-registry/commits/main/
is present in https://github.com/opendatahub-io/model-registry/commits/main/

```
git checkout main
git pull upstream main
```

Example for `0.2.10`, where Upstream no longer explicits the `-alpha` suffix (see [here](https://github.com/kubeflow/model-registry/issues/435#issuecomment-2384745910)).

```sh
VVERSION=v0.2.10
TDATE=$(date "+%Y%m%d")
```

- create the release branch upstream

```
git checkout -b release/$VVERSION
git push upstream release/$VVERSION
```

this creates the release branch upstream.

Create a PR to update what's needed on the release branch, i.e. the manifest images.

```
git checkout -b tarilabs-$TDATE-upstreamSync
pushd manifests/kustomize/base && kustomize edit set image ghcr.io/kubeflow/model-registry/server=ghcr.io/kubeflow/model-registry/server:$VVERSION && popd
pushd manifests/kustomize/options/csi && kustomize edit set image ghcr.io/kubeflow/model-registry/storage-initializer=ghcr.io/kubeflow/model-registry/storage-initializer:$VVERSION && popd
pushd manifests/kustomize/options/ui/base && kustomize edit set image model-registry-ui=ghcr.io/kubeflow/model-registry/ui:$VVERSION && popd
git add .
git commit -s

# suggested commit msg: "chore: align manifest for 0.2.10"

# using `git push origin`
# will give back convenient command on the screen for copy/paste:
# eg: git push --set-upstream origin tarilabs-20241108-upstreamSync
git push --set-upstream origin tarilabs-$TDATE-upstreamSync
```

- create PR ⚠️ targeting the _release branch_ ⚠️ specifically (title ~like: `chore: align manifest for 0.2.10`)
- merge the PR (you can manually add the approved, lgtm labels)

- optional. if you create the tag from local git (see point below); await GHA complete that push Container images to docker.io or any other KF registry: https://github.com/kubeflow/model-registry/actions
- create [the Release from GitHub](https://github.com/kubeflow/model-registry/releases/new), ⚠️ select the _release branch_ ⚠️ , input the _new tag_<br/>(in this example the tag is created from GitHub; alternatively, you could just do the tag manually by checking out the release branch locally--remember to pull!!--and issuing the tag from local machine).
Encouraging in upstream to mark it as a non-production release (in the github screen).
Encouraging to use the "alpha" version policy of KF in the beginning of the release markdown (see previous pre-releases).

It is helpful to prefix this in the release notes:

```md
> **Alpha**
> This Kubeflow component has alpha status with limited support. See the [Kubeflow versioning policies](https://www.kubeflow.org/docs/started/support/#application-status). The Kubeflow team is interested in your [feedback](https://github.com/kubeflow/model-registry)about the usability of the feature.
```

- before creating locally the release branch for midstream, you'll need to remove the previously created local branch

```
git branch -D release/$VVERSION
```

- create the release branch midstream

```
git checkout odh-main
git pull odh main
git checkout -b release/$VVERSION
git push odh release/$VVERSION
```

this creates the release branch Midstream.

Create a PR to update what's needed on the release branch, i.e. the manifest images (although, these are not used in Midstream)

```
git checkout -b tarilabs-$TDATE-release-odh
pushd manifests/kustomize/base && kustomize edit set image quay.io/opendatahub/model-registry=quay.io/opendatahub/model-registry:$VVERSION && popd
pushd manifests/kustomize/options/csi && kustomize edit set image quay.io/opendatahub/model-registry-storage-initializer=quay.io/opendatahub/model-registry-storage-initializer:$VVERSION && popd
# we do not make use of UI manifests Midstream.
git add .
git commit -s

# suggested commit msg: "chore: align manifest for 0.2.10 for ODH"

# using `git push origin`
# will give back convenient command on the screen for copy/paste:
# eg: git push --set-upstream origin tarilabs-20241108-release-odh
git push --set-upstream origin tarilabs-$TDATE-release-odh
```

---

> [!NOTE]
> It is helpful to create the release branch in the operator at this point (see below)

```sh
pushd ../model-registry-operator
git checkout main
git pull upstream main
git checkout -b release/$VVERSION
git push upstream release/$VVERSION
popd
```

---

- create PR ⚠️ targeting `opendatahub-io` organization and the _release branch_ ⚠️ specifically (title ~like: `chore: align manifest for 0.2.10 for ODH`)
- merge the PR

- optional. if you create the tag from local git (see point below); await GHA complete that push Container images to docker.io or any other KF registry: https://github.com/opendatahub-io/model-registry/actions

- create [the Release from GitHub](https://github.com/opendatahub-io/model-registry/releases/new), ⚠️ select the _release branch_ ⚠️ , input the _new tag_<br/>(in this example the tag is created from GitHub; alternatively, you could just do the tag manually by checking out the release branch locally--remember to pull!!--and issuing the tag from local machine)

- release the MR Python client

```
git checkout release/$VVERSION
git pull odh release/$VVERSION
git tag py-$VVERSION
git push odh py-$VVERSION
```

At this point, Midstream is released, both the container image and the Python client on pypi.

## Model Registry Operator

Assuming:

```
origin	git@github.com:<your username>/model-registry-operator.git (fetch)
origin	git@github.com:<your username>/model-registry-operator.git (push)
upstream	git@github.com:opendatahub-io/model-registry-operator.git (fetch)
upstream	git@github.com:opendatahub-io/model-registry-operator.git (push)
```

- ensure the release branch was created as part of the release cycle above, or create it now if following a different process.

> [!NOTE]
> this step is typically performed a bit earlier as part of the release of midstream.

<details>

```
git checkout main
git pull upstream main
git checkout -b release/v0.2.3
git push upstream release/v0.2.3
```

</details>

- create PR ⚠️ targeting the _release branch_ ⚠️ specifically
you can follow this example: https://github.com/opendatahub-io/model-registry-operator/pull/213

- merge the PR

- create [the Release from GitHub](https://github.com/opendatahub-io/model-registry-operator/releases/new), ⚠️ select the _release branch_ ⚠️ , input the new tag (in this example the tag is created from GitHub; alternatively, you could just do the tag manually by checking out the release branch locally--remember to pull!!--and issuing the tag from local machine)

## Wiring to opendatahub-community

You can use this as example: https://github.com/opendatahub-io/opendatahub-community/issues/154#issuecomment-2226812326

## KF/manifests

The KF/model-registry manifests need to be sync'd to KF/manifests repository using the Manifest/Platform WG provided script (in the KF/manifests repo).

Example PR:
- https://github.com/kubeflow/manifests/pull/3053

It is supposed to work by leveraging sync script in KF/manifests repo:
- https://github.com/kubeflow/manifests/blob/13a72b79e6f107118bfaeeba2bb26fc21e9244b6/scripts/synchronize-model-registry-manifests.sh#L18

## KF/website

Update latest MR release version number in the KF/website repo.

Example PR:
- https://github.com/kubeflow/website/pull/4046

Please notice the OpenAPI spec in the Reference section is automatically updated, since it is sourced from the repo: https://github.com/kubeflow/website/blob/23d50fea25adbb4883ab21ca64d19db9100390bf/content/en/docs/components/model-registry/reference/rest-api.md#L44-L47

## Anticipate prerequisites

See at the beginning "Prerequisites", to facilitate the next round, now it's the best time:
- bump already MR py client to the next version, example PR
https://github.com/kubeflow/model-registry/pull/871
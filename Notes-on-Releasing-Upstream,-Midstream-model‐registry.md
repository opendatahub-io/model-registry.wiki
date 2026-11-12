These are just some companion notes on the procedure currently used to release Upstream, Midstream model-registry.

## Assumptions

For model-registry:

```
odh	git@github.com:opendatahub-io/model-registry.git (fetch)
odh	git@github.com:opendatahub-io/model-registry.git (push)
origin	git@github.com:<your username>/model-registry.git (fetch)
origin	git@github.com:<your username>/model-registry.git (push)
upstream	git@github.com:kubeflow/model-registry.git (fetch)
upstream	git@github.com:kubeflow/model-registry.git (push)
```

and assuming local branch `odh-main` tracks on `odh` remote the main branch, and `stable` tracks on `odh` remote the `stable` branch.

Prerequisites:
- `kubeflow/hub` was recently released (see the [upstream release docs](https://github.com/kubeflow/model-registry/blob/main/RELEASE.md) for details)
- midstream ODH/model-registry main branch has been _periodically_ aligned with upstream KF/model-registry main branch.<br/>
you can verify this by checking the latest commit on main from https://github.com/kubeflow/model-registry/commits/main/
is present in https://github.com/opendatahub-io/model-registry/commits/main/
- midstream ODH/model-registry `stable` branch has been aligned with ODH/model-registry `main` branch

For model-registry-operator:

```
origin	git@github.com:<your username>/model-registry-operator.git (fetch)
origin	git@github.com:<your username>/model-registry-operator.git (push)
upstream	git@github.com:opendatahub-io/model-registry-operator.git (fetch)
upstream	git@github.com:opendatahub-io/model-registry-operator.git (push)
```

Additionally, the commands below assume a `VVERSION` environment variable is set to the version number being released:

```sh
VVERSION=v0.3.19
```

## Update `model-registry-operator` `component_metadata.yaml` on `main`

> [!IMPORTANT]
> The file [`config/component_metadata.yaml`](https://github.com/opendatahub-io/model-registry-operator/blob/main/config/component_metadata.yaml) tracks the upstream release versions of each component. The downstream (RHOAI) operator repo picks up whatever value is on `stable` when a Konflux nudge lands — if this file is not updated **before** the nudge, customers see incorrect version information and upgrade documentation is wrong.

Update `component_metadata.yaml` on `main` **before** creating the release branch, so that the version flows to `stable` (via sync) in time for the Konflux nudge:

```sh
git checkout main
git pull upstream main
git switch -c $VVERSION-component-metadata

# Set all version fields to the new release version
sed -i "s/version: .*/version: $VVERSION/" config/component_metadata.yaml

git add config/component_metadata.yaml
git commit -s -m "chore: update component_metadata.yaml to $VVERSION"
```

- Push the branch and create PR ⚠️ targeting `main` on `opendatahub-io/model-registry-operator` ⚠️: `gh pr create`
- merge the PR (you may manually add `lgtm` and `approved` labels)
- ensure the `main` → `stable` sync picks up this change before proceeding (check for a pending "sync: main to stable" PR, or trigger one manually)

## Create release branches

If you have the upstream release branch (likely if just released upstream yourself), before creating locally the release branch for midstream, remove the previously created local branch of release:

```
git branch -D release/$VVERSION
```

In your local checkout of model-registry (or hub):

```
git switch stable
git pull
git switch -c release/$VVERSION
git push -u odh release/$VVERSION
```

In your local checkout of model-registry-operator:
```
git switch stable
git pull upstream stable
git switch -c release/$VVERSION
git push -u upstream release/$VVERSION
```

## Model Registry itself

Create a PR to update what's needed on the release branch, i.e. the manifest images (although, these are not used in Midstream)

```
git switch -c release-odh-$$VERSION
pushd manifests/kustomize/base && kustomize edit set image quay.io/opendatahub/model-registry=quay.io/opendatahub/model-registry:$VVERSION && popd
pushd manifests/kustomize/options/csi && kustomize edit set image quay.io/opendatahub/model-registry-storage-initializer=quay.io/opendatahub/model-registry-storage-initializer:$VVERSION && popd
pushd manifests/kustomize/options/catalog/base && kustomize edit set image quay.io/opendatahub/model-registry=quay.io/opendatahub/model-registry:$VVERSION && popd
# we do not make use of UI manifests Midstream.
git add -asm "chore: update manifests for $VVERSION"
```

---

- create PR ⚠️ targeting `opendatahub-io` organization and the _release branch_ ⚠️ specifically: `gh pr create --repo opendatahub-io/model-registry --base release/$VVERSION`
- merge the PR (you may manually add the `lgtm` and `approved` labels)
- Run the ODH Konflux Onboarder workflow: https://github.com/opendatahub-io/odh-konflux-central/actions/workflows/odh-konflux-onboarder.yml:
  - **Repository name**: `model-registry`
  - **Target branch for the PR**: `release/vX.Y.Z`
  - **Select build type**: Release
  - **New version**: `vX.Y.Z`
  - **Branch that images are built from**: _leave blank_
- merge the KONFLUX PR on the target-release branch created by automation; this will publish the container image(s).
- create [the Release from GitHub](https://github.com/opendatahub-io/model-registry/releases/new), ⚠️ select the _release branch_ ⚠️ , input the _new tag_<br/>(in this example the tag is created from GitHub; alternatively, you could just do the tag manually by checking out the release branch locally--remember to pull!!--and issuing the tag from local machine)

At this point, Midstream is released.

## Model Registry Operator

- create PR ⚠️ targeting the _release branch_ ⚠️ specifically
you can follow this example: https://github.com/opendatahub-io/model-registry-operator/pull/762

- merge the PR

- Run the ODH Konflux Onboarder workflow: https://github.com/opendatahub-io/odh-konflux-central/actions/workflows/odh-konflux-onboarder.yml:
  - **Repository name**: `model-registry-operator`
  - **Target branch for the PR**: `release/vX.Y.Z`
  - **Select build type**: Release
  - **New version**: `vX.Y.Z`
  - **Branch that images are built from**: _leave blank_
- merge the KONFLUX PR on the target-release branch created by automation; this will publish the container image(s).

- create [the Release from GitHub](https://github.com/opendatahub-io/model-registry-operator/releases/new), ⚠️ select the _release branch_ ⚠️ , input the new tag (in this example the tag is created from GitHub; alternatively, you could just do the tag manually by checking out the release branch locally--remember to pull!!--and issuing the tag from local machine)

## Wiring to opendatahub-community

Find the Release Tracker issue in [`opendatahub-community`](https://github.com/opendatahub-io/opendatahub-community/issues). Leave a comment similar to [this](https://github.com/opendatahub-io/opendatahub-community/issues/204#issuecomment-6580338564):

```
#Release#

modelregistry | https://github.com/opendatahub-io/model-registry-operator/tree/release/$VVERSION | https://github.com/opendatahub-io/model-registry-operator/releases/tag/$VVERSION
```



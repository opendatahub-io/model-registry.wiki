These are just some companion notes on the procedure currently used to release Upstream, Midstream model-registry.

## Model Registry itself

Assuming:

```
odh	git@github.com:opendatahub-io/model-registry.git (fetch)
odh	git@github.com:opendatahub-io/model-registry.git (push)
origin	git@github.com:<your username>/model-registry.git (fetch)
origin	git@github.com:<your username>/model-registry.git (push)
upstream	git@github.com:kubeflow/model-registry.git (fetch)
upstream	git@github.com:kubeflow/model-registry.git (push)
```

and assuming local branch `odh-main` tracks on `odh` remote the main branch, and `odh-stable` tracks on `odh` remote the `stable` branch.

Prerequisites:
- midstream ODH/model-registry main branch has been _periodically_ aligned with upstream KF/model-registry main branch.<br/>
you can verify this by checking the latest commit on main from https://github.com/kubeflow/model-registry/commits/main/
is present in https://github.com/opendatahub-io/model-registry/commits/main/
- midstream ODH/model-registry `stable` branch has been aligned with ODH/model-registry `main` branch
  - by coordinating this main-to-stable sync with relevant stakeholders (QE roles)<br/>
Example:<br/>
Ask the QE roles if they already synced `stable` branch here in midstream with the latest content from `main` branch
  - by means of [automatic update GHA](https://github.com/opendatahub-io/model-registry/blob/main/.github/workflows/sync-branch-stable.yml) which will [create a PR titled "sync: main to stable"](https://github.com/opendatahub-io/model-registry/pulls?q=is%3Apr+is%3Aopen+%22sync%3A+main+to+stable%22) which need be merged with merge-commit<br/>
Example:<br/>
Ensure there is no open pending PR titled "sync: main to stable"
  - (or done manually)
    <details>
    
    ```sh
    git checkout odh-main
    git pull odh main
    git checkout odh-stable
    git pull odh stable
    git merge --no-ff odh/main -s -m "Merge branch 'main' into stable"
    git push odh stable
    ```
    
    </details>

Procedure:

- Follow the upstream release procedure, including the release of the Model Registry Go REST server and MR py client: https://github.com/kubeflow/model-registry/blob/main/RELEASE.md

- Setup local branch, OR setup shell variables for the midstream release

IFF you enacted the release Upstream yourselves just before reaching this point, before creating locally the release branch for midstream, you'll likely need to remove the previously created local branch of release

```
git branch -D release/$VVERSION
```

OTHERWISE,

Example for `0.2.10` release:

```sh
VVERSION=v0.2.10
TDATE=$(date "+%Y%m%d")
```

- create the release branch midstream

```
git checkout odh-stable
git pull odh stable
git checkout -b release/$VVERSION
git push odh release/$VVERSION
```

this creates the release branch Midstream.

Create a PR to update what's needed on the release branch, i.e. the manifest images (although, these are not used in Midstream)

```
git checkout -b tarilabs-$TDATE-release-odh
pushd manifests/kustomize/base && kustomize edit set image quay.io/opendatahub/model-registry=quay.io/opendatahub/model-registry:$VVERSION && popd
pushd manifests/kustomize/options/csi && kustomize edit set image quay.io/opendatahub/model-registry-storage-initializer=quay.io/opendatahub/model-registry-storage-initializer:$VVERSION && popd
pushd manifests/kustomize/options/catalog/base && kustomize edit set image quay.io/opendatahub/model-registry=quay.io/opendatahub/model-registry:$VVERSION && popd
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
git checkout stable
git pull upstream stable
git checkout -b release/$VVERSION
git push upstream release/$VVERSION
popd
```

---

- create PR ⚠️ targeting `opendatahub-io` organization and the _release branch_ ⚠️ specifically (title ~like: `chore: align manifest for 0.2.10 for ODH`)
- merge the PR

- optional. if you create the tag from local git (see point below); await GHA complete that push Container images to docker.io or any other KF registry: https://github.com/opendatahub-io/model-registry/actions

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

Assuming:

```
origin	git@github.com:<your username>/model-registry-operator.git (fetch)
origin	git@github.com:<your username>/model-registry-operator.git (push)
upstream	git@github.com:opendatahub-io/model-registry-operator.git (fetch)
upstream	git@github.com:opendatahub-io/model-registry-operator.git (push)
```

### Update `component_metadata.yaml` on `main`

> [!IMPORTANT]
> The file [`config/component_metadata.yaml`](https://github.com/opendatahub-io/model-registry-operator/blob/main/config/component_metadata.yaml) tracks the upstream release versions of each component. The downstream (RHOAI) operator repo picks up whatever value is on `stable` when a Konflux nudge lands — if this file is not updated **before** the nudge, customers see incorrect version information and upgrade documentation is wrong.

Update `component_metadata.yaml` on `main` **before** creating the release branch, so that the version flows to `stable` (via sync) in time for the Konflux nudge:

```sh
git checkout main
git pull upstream main
git checkout -b $USER-$TDATE-component-metadata

# Set all version fields to the new release version
sed -i "s/version: .*/version: $VVERSION/" config/component_metadata.yaml

git add config/component_metadata.yaml
git commit -s -m "chore: update component_metadata.yaml to $VVERSION"
git push --set-upstream origin $USER-$TDATE-component-metadata
```

- create PR ⚠️ targeting `main` on `opendatahub-io/model-registry-operator` ⚠️
- merge the PR
- ensure the `main` → `stable` sync picks up this change before proceeding (check for a pending "sync: main to stable" PR, or trigger one manually)

### Create the release branch

- ensure the release branch was created as part of the release cycle above, or create it now if following a different process.

> [!NOTE]
> this step is typically performed a bit earlier as part of the release of midstream.

<details>

```
git checkout stable
git pull upstream stable
git checkout -b release/v0.2.3
git push upstream release/v0.2.3
```

</details>

### Create the release PR

- create PR ⚠️ targeting the _release branch_ ⚠️ specifically
you can follow this example: https://github.com/opendatahub-io/model-registry-operator/pull/301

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

You can use this as example: https://github.com/opendatahub-io/opendatahub-community/issues/154#issuecomment-2226812326

This guide assumes that you have cloned `stcal`, and added a remote named `upstream` pointing to the central repository:
```shell
git remote add upstream https://github.com/spacetelescope/stcal.git
```

# 1. Update metadata in the `main` / `master` branch

These steps should be undertaken on the `main` / `master` branch:

1. Edit the change log `CHANGES.rst`; in the entry corresponding to your intended release (`a.b.c (unreleased)`), change `unreleased` to the current date in `YYYY-MM-DD` format. Also add a new change log entry above, with the format `a.b.d (unreleased)`.
   ```diff
   +0.16.1 (unreleased)
   +===================
   +
   +
   +
   -0.16.0 (unreleased)
   +0.16.0 (2020-05-04)
   ===================
   ```

2. Commit your changes and push to `main` / `master` on `spacetelescope/stcal`.

# 2. Create or update the release branch

If you're making a major or minor version release, then the release branch will not yet exist. If you're releasing a patch version, then a release branch will already exist. Select one of the next two sections accordingly.

## New major / minor version

1. Fetch and checkout the upstream `main` / `master`:
   ```shell
   git fetch --all --tags
   git checkout -t upstream/master
   ```

2. Inspect the log to ensure that no commits have snuck in since your changelog updates:
   ```shell
   git log
   ```

3.  Create a new release branch. The name of the release branch should share the major and minor version of your release version, but the patch version should be `x`. For example, when releasing `1.8.0`, name the branch `release/1.8.x`.
   ```shell
   git checkout -b release/a.b.x
   ```

4. Push the branch to the upstream remote:
   ```shell
   git push -u upstream HEAD
   ```

## Patch release of an existing major / minor version

In the case of a patch release, the release branch will already exist.

1. Checkout and freshen release branch (this assumes that your local branch is already tracking `upstream/release/a.b.x`):
   ```shell
   git checkout release/a.b.x
   git pull
   ```

2. Cherry-pick relevant commits from `main` / `master` that should be included in the patch release (including the new change log commit):
   ```shell
   git cherry-pick ...
   ```

3. Push updates to the upstream remote:
   ```shell
   git push upstream HEAD
   ```

# 3. Review the release branch's latest automated test run

The creation or update of the release branch should have triggered a CI job on GitHub actions. Find the latest build on the release branch in the `Actions` tab:
https://github.com/spacetelescope/stcal/actions/workflows/ci.yml

# 4. Run tests on downstream packages against the desired release commit

Once the release branch is situated, it's a good idea to confirm that our release candidate doesn't break the following test suites:
- [`jwst` regression tests](https://plwishmaster.stsci.edu:8081/blue/organizations/jenkins/RT%2FJWST/activity) (add a PEP508 string to the `pip` dependencies input field that points to the release commit, e.g. `git+https://github.com/spacetelescope/stcal.git@fbd97cc`)
- [`romancal` regression tests](https://plwishmaster.stsci.edu:8081/blue/organizations/jenkins/RT%2Fromancal/activity) (add a PEP508 string to the `pip` dependencies input field that points to the release commit, e.g. `git+https://github.com/spacetelescope/stcal@fbd97cc`)

# 5. Tag the desired release commit with the release version

At this point, you should have the release branch checked out and ready to tag.

1. Create an annotated tag with a name that matches your intended release:
   ```shell
   git tag -a a.b.c -m "a.b.c on release/a.b.x"
   ```

2. Push the new tag to the upstream remote:
   ```shell
   git push upstream a.b.c
   ```

# 6. Maintain the stable branch (if necessary)

The `stable` branch points to the latest official release of `stcal`. If the current release has become the latest, then the next step is to rewrite the stable branch to point our new tag.
```shell
git checkout stable
git reset --hard a.b.c
git push upstream stable --force
```

# 7. Make a GitHub release and publish the package to PyPI

## Create a new GitHub release

1. Visit the [`spacetelescope/stcal` repository's releases page](https://github.com/spacetelescope/stcal/releases).

2. Click [Draft a new release](https://github.com/spacetelescope/stcal/releases/new).

3. Select the existing tag that you just created and pushed, and title the release the same as the tag (i.e., `a.b.c`).

5. `Publish` the release.

## Validate that the package did publish to PyPI

Publishing the GitHub release should trigger [an automated workflow that should build the wheel and source distribution and publish the package to PyPI](https://github.com/spacetelescope/stcal/actions/workflows/publish-to-pypi.yml). 

After this workflow completes, you can confirm that the new release appears on PyPI:
https://pypi.org/project/stcal/#history

Additionally, you can test installing the new version with `pip`:
```shell
pip install stcal==a.b.c
```

# 6. Prepare `main` / `master` for further development

1. Make sure `CHANGES.rst` has a section for the next release.

2. Tag `main` / `master` for further development (if necessary)

   If the release branch has diverged from `main` / `master`, you will need to tag the `HEAD` of `main` / `master` with a development tag. This allows the `setuptools-scm` plugin to show the correct version for a locally installation. For example, if we just released version `1.2.1`, the development tag would be `1.2.2.dev`.

   ```
   git fetch upstream
   git checkout upstream/master
   git tag -a a.b.d.dev -m "development tag after divergence"
   git push upstream a.b.d.dev
   ```
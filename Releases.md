### 1. Setup

1. Create a new branch off of `main`
2. Bump version in `pyproject.toml`
3. Add date to the appropriate header in `docs/release_notes/index.md`
4. Create a pull request into `main`

### 2. Prepare the release

1. Create a backport branch (just for major and minor releases)

   a. Create a new branch off of main with the `MAJOR.MINOR.x` name format

   b. Add protections to the newly created branch under `Settings > Branches` - use the same protections as the previous release

2. Tag the PR with the latest `on-merge: backport to MAJOR.MINOR.x` label or comment `meeseeksdev backport to MAJOR.MINOR.x`
3. Test the branch locally

   a. 

4. Merge PR and merge backport PR

### 3. Set the latest release

1. Create a draft release with the title `scvi-tools MAJOR.MINOR.PATCH`
2. Set the target branch to the appropriate `MAJOR.MINOR.x` branch
3. Add the following body to the draft release

***

See the [release notes](https://docs.scvi-tools.org/en/stable/release_notes/index.html) for all changes.

This release is available via PyPi:

```
pip install scvi-tools
```

Conda availability will follow (< 2 days typically)

Please report any issues on [GitHub](https://github.com/YosefLab/scvi-tools). 

***

4. Check either `Set as the latest release` or `Set as a pre-release` depending on the release type
5. Double check and then publish

### 4. Post-release checks 

1. Check that the release workflow runs successfully in `Actions`
2. Check that the latest release appears on [PyPI](https://pypi.org/project/scvi-tools/)
3. Check for the automated PR into the [conda-forge repo](https://github.com/conda-forge/scvi-tools-feedstock/pulls)

    a. If any dependencies were updated with the release, they must also be updated in `recipe/meta.yaml`
    b. A PR must be created from a personal fork for this to happen
# Dev-to-Main Deployment Runbook

## Repository links

- FCS: https://github.com/rdkcentral/firebolt-certification-suite
- Config modules:
   - Xumo config module: https://github.com/comcast-firebolt/xumo-remote-config-module
   - Sky config module: https://github.com/comcast-firebolt/sky-config-module
   - XClass config module: https://github.com/comcast-firebolt/xclass-remote-config-module
   - X1 config module: https://github.com/comcast-firebolt/x1-remote-config-module
   - Flex config module: https://github.com/comcast-firebolt/flex-remote-config-module
   - MFOS config module: https://github.com/comcast-firebolt/MFOS-remote-config-module
- FCS config helper: https://github.com/comcast-firebolt/fcs-config-helper
- FCA: https://github.com/rdkcentral/firebolt-certification-app
- FCA-Parent: https://github.com/comcast-firebolt/fca-parent

## 1. Deploy FCS

FCS includes config modules such as `xumo-remote-config-module` and `sky-config-module`.

### Before testing

- Each config module's `dev` branch must use the `dev` branch of `fcs-config-helper`.
- The package reference must include `#dev`.
- Confirm the branch and package reference in every affected repository.

### Before merging

- Each config module's `main` branch must use the `main` branch of `fcs-config-helper`.
- Remove `#dev` from the package reference.

### Deploy `fcs-config-helper` and config modules

1. `fcs-config-helper`: Create and merge a PR from `dev` to `main`.
   - Use a normal merge, not squash-and-merge.
   - If the merge deletes the `dev` branch, restore it.
2. Config modules: In each config module, update `package.json` to use the `main` branch of `fcs-config-helper`. Remove `#dev`.
3. Config modules: Create a PR for the package change and merge it into the config module's `dev` branch.
4. Config modules: Create and merge a PR from each config module's `dev` branch to its `main` branch.

### FCS `dev` to `main`

> Direct PRs to `main` should be limited to minor changes, such as version or changelog updates. Feature development should follow the standard `dev`-to-`main` workflow.

1. Create a PR from `dev` to `main`.
   - Manually create the PR with `main` as the target branch and `dev` as the source branch.
   - Ensure the merge commit message starts with `feat`.
   - Merge the PR.
2. Trigger the release workflow.
   - Open the [FCS main-release workflow](https://github.com/rdkcentral/firebolt-certification-suite/actions/workflows/main-release.yaml).
   - Select `Run workflow` and choose the `main` branch.
3. Review the release notice.
   - Wait for the workflow to complete.
   - Review the generated release notice and update it if required.
4. Update the release metadata.
   - Manually update `CHANGELOG` and `package.json` in the FCS `main` branch.
   - Create a PR with an appropriate commit message and merge it.
5. Sync `main` back to `dev`.
   - Create and merge a PR from `main` to `dev`.
6. Rebuild the Automatics container.
   - Trigger the Automatics container rebuild so it includes the latest release changes.
   - Use the [FCS container deployment pipeline](https://ci.comcast.net/teams/lightning-automation/pipelines/fcs-container-deployments).
 
### Verify FCS

- Config module `dev` uses `fcs-config-helper` `dev`.
- Config module `main` uses `fcs-config-helper` `main`.
- The FCS main-release workflow completed successfully.

## 2. Deploy FCA

### Merge `dev` to `main`

1. FCA: Create a PR from `dev` to `main`.
   - Set `dev` as the source branch and `main` as the target branch.
   - Merge the PR.
2. `fca-parent`: Update the FCA submodule on the `dev` branch to the FCA `main` commit.
3. `fca-parent`: Create a PR for the submodule update and merge it.
4. FCA-p: Create and merge a PR from `dev` to `main`.

### Merge `main` back to `dev`

1. FCA: Create a PR from `main` to `dev` and merge it.
2. FCA-p: Create a PR from `main` to `dev` and merge it.
3. `fca-parent`: Update the FCA submodule on the `dev` branch back to the FCA `dev` commit.
4. `fca-parent`: Create a PR for the submodule update and merge it.

### Verify FCA

- FCA `dev` and `main` contain the expected changes.
- FCA-p `dev` and `main` contain the expected changes.
- `fca-parent` `dev` points to the intended FCA `dev` commit.

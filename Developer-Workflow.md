## Contributing

We welcome contributions to the project from developers both internal and external to Reapit. If you are part of one of our internal teams, please contact one of the Platform Engineering team and we will get you added as a contributor. For external developers, please read the guide below, fork the repo into your own account and raise a pull request for us to review.

## Versioning

We attempt where possible to maintain standard [semver](https://semver.org/) versioning for the library. Practically, this means for Elements the following pattern:

* Major releases will contain breaking changes, some significant and may need re-work. This may include component re-naming, deprecation, markup changes, removal of props and changes in behaviour. We will release multiple betas coming up to a major version that will be relatively stable, to allow incremental upgrades.
* Minor releases will not contain changes that break your app fundamentally however, you may see some visual inaccuracies where CSS has changed, small behavioural changes, or warnings in the console about upcoming breaking changes you should look to address as soon as possible. Minor releases may also include additions, new components and behaviours.
* Patch releases will be totally safe and typically are minor bug fixes.

The latest stable release, including all minor and patch releases will always be published to NPM using the `--latest` flag, with no breaking changes, except at a major version.

You can install the latest stable using `yarn add @reapit/elements` or `npm install @reapit/elements` as normal.

Any incremental breaking changes will will be published to NPM using the `--beta` flag, and will have a `-beta.x` suffix on the version.

You can install the latest beta using `yarn add @reapit/elements@beta` or `npm install @reapit/elements@beta`, with the caveat that you will likely have to make some updates to your app.

## Branches, Releases & CI / CD

There are two protected branches in the project, `main` and `lts`, mapping to the `--beta` & `--latest` release trains above.

* When contributing to the project, developers should consider if their feature or bug fix is a patch on the current stable v4 release. If so, they should check out and branch off `lts` and if not, they should branch off `main`.
* From there, having completed their code changes, developers should raise a PR against their originating branch for peer review. A Github Actions workflow will kick in to validate `test`, `lint`, `build`, and `check` processes for the package as well as run Snyk code checks.
* Assuming the PR is validated, merging into the protected branch will deploy to the appropriate dev environment (below), for validation by the Design & Product team ahead of release.
* Having been validated at the previous step, a member of the core team can create a release from the Github Releases page. 

**Important** For `--beta` releases when creating the release, the base branch is `main` and they should be marked `Set as a pre-release`. For `--latest` releases, the base is `lts` and should be marked as `Set as the latest release`. This will determine whether the appropriate NPM flags and environment is specified in the Github workflow.

* Following a release, a PR will be raised to bump the version to the latest in the package.json of the appropriate originating branch - you should approve and merge this pr as part of your workflow. If any patches merged into `lts` are relevant to the current `beta`, you should also raise a PR against main having completed the work in the `lts` branch.

## Environments

Mentioned in the diagram are four separate deployed storybook environments, representative of the various stages of the process below:

* [Dev Latest](https://elements.dev.paas.reapit.cloud/?path=/story/welcome--page). Changes merged into `main` will be deployed here for validation and testing ahead of a `latest` release.
* [Dev Beta](https://elements-beta.dev.paas.reapit.cloud/?path=/story/welcome--page). Changes merged into `beta` will be deployed here for validation and testing ahead of a `beta` release.
* [Prod Latest](https://elements.reapit.cloud/?path=/story/welcome--page). The main Elements storybook, with the latest prod version - will be deployed here after a `prod` release.
* [Prod Beta](https://elements-beta.prod.paas.reapit.cloud/?path=/story/welcome--page). The latest beta Elements storybook - will be deployed here after a `beta` release.

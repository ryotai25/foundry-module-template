# foundry-module-template

A [Copier](https://copier.readthedocs.io/) template with the files my small Foundry VTT modules share: TypeScript, lint and Node versions, npm scripts, and the GitHub workflows for CI and releases. The modules are built with `tsc` alone, with no bundler.

It holds the shared files only. `module.json`, `src/`, `lang/`, `styles/`, the type declarations, the README and the license stay in each module. A release packs `module.json`, `dist/`, `lang/`, `styles/`, the README and the license.

## Use

```sh
uvx copier@latest copy gh:ryotai25/foundry-module-template my-module
```

In an existing repository, use `.` as the destination and compare with `git diff` before committing: files of the same name are overwritten or skipped, not merged.

To take in later changes, on a clean working tree:

```sh
uvx copier@latest update
npm install
```

`.copier-answers.yml` records the template version and the answers. Commit it, and do not edit it by hand. Nothing reads it except Copier, so a module builds and releases without this repository.

## Releases

Publish a GitHub Release whose tag is the version (`v1.2.3`). The workflow builds the module and attaches `module.json` and `module.zip`. The repository must be public, because Foundry downloads both without signing in.

- **Not on Foundry's package list**: nothing to set up. Give users `https://github.com/<owner>/<repo>/releases/latest/download/module.json` to paste into "Manifest URL" in Foundry's installer. Foundry finds updates at the same address.
- **On the package list**: save the package's "Package Release Token", from its edit page on foundryvtt.com, as the repository secret `FOUNDRY_RELEASE_TOKEN`. Each release is then registered as well, a pre-release once it becomes a full release. To register a release made before the secret was set, run the workflow by hand with its tag and turn the dry run off.

## Lint

Every module starts from the same `.oxlintrc.json`. A module may change it, and says why in a comment.

## Limits

The tests in `tests/e2e` run on a real Foundry server with [foundryvtt-e2e](https://github.com/ryotai25/foundryvtt-e2e). They need a licensed Foundry and Chrome, so they do not run in CI. The other checks, CI and releases work without them.

## Changing the template

Commit, then tag (`v1.2.3`). Copier updates to the latest tag.

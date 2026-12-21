# renovate-config

Shared Renovate configuration files for my personal projects.

To use it, create a Renovate configuration file in your repository, for example as `.github/renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>trueberryless/renovate-config"]
}
```

[View the config file](./default.json)

[Learn more about Renovate config presets](https://docs.renovatebot.com/config-presets/)

## Rules

### Presets

- `config:recommended`: Renovate's recommended defaults are a good base.
- `:configMigration`: deprecated options get a pull request instead of silently going stale.
- `:disableDependencyDashboard`: I don't want a dashboard issue in every repository.
- `:widenPeerDependencies`: widening peer ranges doesn't force users to upgrade.
- `:maintainLockFilesMonthly`: transitive dependencies only move when the lockfile is refreshed.
- `docker:pinDigests`: image tags can be moved, digests can't.
- `helpers:pinGitHubActionDigestsToSemver`: actions are pinned to an immutable SHA with a readable version next to it.
- `mergeConfidence:all-badges`: the badges help me judge the updates I review.
- `schedule:earlyMondays`: one batch a week is less noise, and security updates skip the schedule anyway.
- `workarounds:all`: known problems with specific packages are already solved upstream.

### Options

- `rangeStrategy: "bump"`: `package.json` shows the versions that are actually in use.
- `ignorePaths`: only `node_modules` is ignored, so examples and fixtures stay up to date.
- `postUpdateOptions: ["pnpmDedupe"]`: updates don't leave duplicate versions in the lockfile.
- `minimumReleaseAge: "3 days"`: broken or compromised releases are usually caught within a few days.
- `platformAutomerge: false`: GitHub's auto-merge can merge before CI finishes when no checks are required, so Renovate merges itself.

### Package rules

- `github-actions` group: all action updates arrive together.
- `npm-packages` group: all dependency updates arrive together.
- Major updates wait 14 days: they're riskier and nothing is lost by waiting.
- Non-major updates, pins, digests and lockfile maintenance automerge: green ones don't need me.
- `0.x` minor updates get their own group without automerge: they can be breaking (e.g. Starlight).
- `.node-version` and `.nvmrc` updates are disabled: [template-files](https://github.com/trueberryless/template-files) owns the Node version.
- `packageManager` updates for pnpm are disabled: template-files owns the pnpm version.
- `engines.node` updates are disabled: bumping the range would drop support for older Node versions.

There is no branch protection, because many of my repositories push data commits to `main` from workflows.

## License

This stays [GPL-3.0-only](./LICENSE) on purpose, because this config derives from Chris Swithinbank's [renovate-config](https://github.com/delucis/renovate-config), which is GPL-3.0-only.

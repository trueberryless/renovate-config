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

- Non-major updates automerge once checks pass, so they don't pile up.
- `0.x` minors don't, because they can be breaking (e.g. Starlight).
- Majors wait 14 days, everything else 3, so bad releases get caught first.
- Majors of tools that CI runs itself, such as Vitest and knip, automerge too. All others are reviewed by hand.
- Lock files are refreshed every week, so fixes for indirect dependencies arrive quickly.
- Renovate merges itself, since GitHub's auto-merge can merge before CI finishes.
- Updates arrive grouped, from Monday to Wednesday. A shorter window can miss the hosted Renovate, which decides itself when it visits a repository.
- TypeScript stays below 7 while `astro check` doesn't support it.
- Node and pnpm are left to [template-files](https://github.com/trueberryless/template-files).

## License

[GPL-3.0-only](./LICENSE) on purpose, as this derives from [delucis/renovate-config](https://github.com/delucis/renovate-config).

# Getting started

Requires Node.js 22 or later.

## Install and compare files

Install the published package as a development dependency:

```sh
npm install --save-dev shopify-app-changeguard
npx changeguard --before path/to/before.toml --after path/to/after.toml
```

The command reports supported semantic changes; it does not validate the complete Shopify configuration schema. Use Shopify CLI for schema validation. Read the [CLI reference](cli.md) for output formats, risk thresholds and baseline options.

## Review a repository change

To review every changed Shopify app configuration in a Git range, fetch the base branch and run:

```sh
git fetch origin main
npx changeguard --base-ref origin/main --head-ref HEAD --all-configs --fail-on unreviewed --fail-on-risk high
```

`--all-configs` reviews changed `shopify.app*.toml` files, including additions, deletions and renames. A single review is limited to 50 changed configuration files; for one file, replace `--all-configs` with `--file shopify.app.toml`.

`--fail-on unreviewed` fails with exit code 2 if a changed configuration cannot be analysed. `--fail-on-risk high` is an independent gate that fails with exit code 1 when a finding reaches high risk. The CLI defaults to `--fail-on never` and `--fail-on-risk none`, so a plain scan reports findings without failing for them.

## GitHub Action

Use a pull-request workflow with `contents: read`, full checkout history and persisted credentials disabled. Pin ChangeGuard to a reviewed full commit SHA. The Action is self-contained and needs no Shopify credentials, npm installation or network access.

See the [complete Action guide](github-action.md) and [supported rules](rules.md).

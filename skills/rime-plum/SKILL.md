---
name: rime-plum
description: Install, update, deploy, or package Rime input schemes with Plum 2 (東風破²) and rime-cli. Use for recipe.toml authoring, catalogs, frontend deployment, isolated builds, and migrating rime-install commands.
metadata:
  author: RimeInn
  version: 0.3.0
---

# Rime Plum 2

Use the `rime` executable from `rime-cli`. Start with `rime env` to see the effective directories and detected frontends. Use `rime list` to find recipes or `rime list -l :octagram` to inspect parameters.

## Choose the destination

- **Running desktop frontend.** Use `rime install --frontend auto --deploy :preset`. When several frontends are installed, name the intended one, such as `--frontend fcitx5-rime`. The frontend runs its own redeployer.
- **Workspace build or CI.** Use a separate workspace and output directory, for example `rime --workspace ./work --target-dir ./out install --deploy :preset`. The CLI assembles sources, builds and tests the result, then deploys to the target.
- **Preview.** Use `rime install --dry-run :octagram schema=luna_pinyin variant=hant`. Each space-separated assignment belongs to the preceding recipe. Use `--select` for interactive selection.
- **Update a recipe.** Rerun its install command to refresh the package and reapply its steps. Use `--no-download` to reuse a populated cache. If a destination file conflicts, inspect the existing file before considering `--force`.

## Author or migrate a recipe

Use `rime new` in a schema repository to generate a starter manifest when explicit packaging is needed. A conventional repository can also be installed directly as `owner/repo`. Keep shareable dependencies, file rules, and ordered steps in TOML. Keep frontend preferences and machine paths in the workspace configuration.

Read the [Plum 2 reference](references/full-reference.md) for CLI installation, recipe identifiers, TOML examples, source versus runtime assets, and legacy wrapper behavior. For changes to the underlying schema, use `rime-schema`. For Windows UI settings, use `rime-weasel`.

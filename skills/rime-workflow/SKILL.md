---
name: rime-workflow
description: Start here for Rime configuration, schema, dictionary, deployment, debugging, or sync tasks. Provides the core engine flow, directory model, patching rules, redeploy checklist, and routing to specialized Rime skills. Load references/operations.md only for log locations, troubleshooting commands, or sync setup details.
metadata:
  author: RimeInn
  version: 0.3.0
---

# Rime Workflow

## How To Use This Skill

Use this as the first Rime skill. It should answer “where in Rime does this problem live?” and then route to a narrower skill.

| Task | Next Skill |
|------|------------|
| Create or restructure an input schema | `rime-schema` |
| Inspect processors, segmentors, translators, filters, tags, or component order | `rime-gears` |
| Edit `speller/algebra`, `preedit_format`, or `comment_format` | `rime-spelling-algebra` |
| Write or debug `lua_processor`, `lua_segmentor`, `lua_translator`, or `lua_filter` | `rime-lua` |
| Install, update, or package schemes with plum | `rime-plum` |
| Configure Windows Weasel UI, app options, fonts, or colors | `rime-weasel` |

For logs, platform paths, common troubleshooting checks, or sync setup, load [operations](references/operations.md).

## First Checks

Before proposing a fix, identify:

1. the OS and Rime frontend, such as Weasel, Squirrel, iBus Rime, fcitx5-rime, other unofficial frontends;
2. whether the relevant file is in the user data directory, shared data directory, or deployed `build/` output;
3. whether the change belongs in `<name>.custom.yaml` instead of an upstream/default file;
4. whether configuration/dictionary changes were redeployed, and whether Lua or OpenCC changes require the relevant plugin/frontend to reload resources;
5. whether logs contain relevant `ERROR` or `WARNING` lines.

## Engine Flow

Rime handles input in this order:

1. `processors` receive each key event in order: accepted consumes the key, rejected stops that processor chain, and noop continues it.
2. Context update notifications rebuild the composition; option changes can also refresh unconfirmed composition.
3. `segmentors` split `context.input` into segments and attach tags.
4. `translators` query tagged segments and lazily produce candidates.
5. Translations are lazily merged using `Translation::Compare`, which normally compares candidate quality but can be overridden by a translation.
6. `filters` transform, annotate, remove, reorder, or deduplicate candidates.

If the problem is at a specific component, route to `rime-gears`.

## Data Directories

Core uses these configurable data roots:

| Directory | Role |
|-----------|------|
| Shared data directory | packaged resources; fallback when a source is absent from the user data directory |
| User data directory | user schemas, `default.yaml`, `*.custom.yaml`, dictionaries, Lua scripts, user data |
| Staging directory | generated YAML after `__patch` / `__include` expansion and compiled dictionaries; defaults to `<user_data_dir>/build` |
| Prebuilt data directory | fallback for deployed resources absent from staging; defaults to `<shared_data_dir>/build` |

The frontend passes `shared_data_dir` and `user_data_dir` through `RimeTraits`; it can also override `staging_dir` and `prebuilt_data_dir`. Check those actual roots before assuming platform-specific installation paths. Debug deployed behavior against the resolved output, not only source YAML. Typical artifacts are `<schema_id>.schema.yaml`, `<dict_name>.table.bin`, `<dict_name>.reverse.bin`, and `<prism_name>.prism.bin`; `translator/prism` defaults to the dictionary name. Packs add their own `.table.bin` files.

The CMake build directory for librime itself is separate from these runtime data roots. With `BUILD_DATA` enabled, preset YAML installs under `${CMAKE_INSTALL_DATADIR}/${RIME_DATA_DIR}` (`RIME_DATA_DIR` defaults to `rime-data`); this does not select a frontend's runtime data directory.

## Schema Basics

A custom schema normally needs:

1. `<schema_id>.schema.yaml`
2. `<dict_name>.dict.yaml` when building a static dictionary from source; non-dictionary translators need none, and compatible prebuilt dictionaries can be reused
3. an entry in the effective `default.yaml`, usually patched through `default.custom.yaml`:

```yaml
patch:
  schema_list:
    - {schema: luna_pinyin}
    - {schema: my_schema}
```

For schema structure, translator choices, dictionary format, and complete examples, use `rime-schema`.

## Patching Rules

Prefer user patches over editing shared/default files directly.

The deployment config compiler supports `__include` and `__patch`; raw YAML loading alone does not expand them. For a schema without an explicit root `__patch`, auto-patching is equivalent to:

```yaml
__patch: <schema_id>.custom:/patch?
```

This also applies to other compiled config resources and their dependencies: `default.yaml` uses `default.custom.yaml`, while `<schema_id>.schema.yaml` uses `<schema_id>.custom.yaml`. Resources ending in `.custom` are excluded. An explicit root `__patch` suppresses this automatic patch, so include the custom patch reference yourself when needed. `?` makes the reference optional.

User overrides usually go in `<schema_id>.custom.yaml`:

```yaml
patch:
  translator/enable_user_dict: false
  menu/page_size: 9
```

Directive syntax:

- `__include: other:/node` includes one referenced node; `__include: local/node` refers to the current resource. `.yaml` on an external resource is optional.
- `__patch: other:/patch` applies a referenced map of patch paths. A literal map also works: `__patch: {menu/page_size: 9}`.
- `__patch: [first:/patch, second:/patch, {menu/page_size: 9}]` applies patches in list order. `__include` itself takes a scalar reference, not such a list.
- At a node, child dependencies resolve first, then include, then patches. Do not rely on the order of overlapping keys within one patch map; use separate list entries for ordered operations.

Reference paths start at the referenced resource's root. Slash-separated edit paths are traversed inside patch maps; ordinary map keys merged beside `__include` are literal keys apart from recognized suffix operators. Use nested maps or `__patch` to change nested included settings.

Replacement, merge, and append rules:

| Context / form | Behavior |
|----------------|----------|
| Plain `key/path: value` inside a patch map | Replaces the addressed node, including an entire map or list; replacement can change the leaf type |
| Literal keys beside `__include` | Recursively merge maps into the included tree; ordinary scalar/list values replace the corresponding nodes |
| `key/=: value` | Forces replacement during an include/tree merge |
| `key/+: [items]` | Appends list elements, without deduplication |
| `key/+: {entries}` | Recursively merges map entries |
| `key/+: text` | Concatenates scalar string representations |
| `key/0+: [items]`, `key/2+: [items]` | Inserts elements into an existing list at the zero-based position; position equal to list size appends, beyond size fails for nonempty input |
| `list/@0: value`, `list/@last: value` | Replaces a list element |
| `list/@next: value`, `list/@before 0: value`, `list/@after last: value` | Appends or inserts one element using a list path |
| Plain patch `key: null` | Clears the addressed node; emitted maps omit null entries |

Append requires compatible existing types (scalar with scalar, list with list); map merge requires a traversable map structure. Missing targets can be created, and list append can convert an empty node into a list. A null value during append/merge leaves an existing target unchanged. `__append` and `__merge` are current-node operations inside patch maps or tree merges; unlike `__include` and `__patch`, they are not standalone compiler directives. To append bindings, for example, use `key_binder/bindings/+: [{when: has_menu, accept: minus, send: Page_Up}]` inside `patch:`.

Legacy `import_preset` is another distinct rule: the compiler imports the named `key_binder`, `punctuator`, or `recognizer` section. Local `key_binder/bindings` are appended to preset bindings; this is not the general rule for replacing lists in patches.

## Redeploy Checklist

After changes, redeploy and check:

1. YAML parses without indentation or quoting errors.
2. schema appears in the enabled scheme list.
3. The schema ID resolves the intended schema file; the dictionary resource, source basename, and header `name` are consistent. Core does not enforce a naming regex or explicitly validate those equalities.
4. Dictionary compilation produced or reused the expected `.table.bin`, `.reverse.bin`, and `.prism.bin` resources in the actual staging/prebuilt roots.
5. Custom patches appear in the resolved `<schema_id>.schema.yaml` and `default.yaml` outputs. Do not edit generated output as the persistent fix.
6. relevant logs contain no new `ERROR` or `WARNING` lines.

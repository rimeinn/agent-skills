---
name: rime-gears
description: Reference router for Rime engine components. Use when configuring or debugging processors, segmentors, translators, filters, formatters, menu options, Lua component references, tags, recognizer/matcher behavior, translator options, simplifier, reverse lookup filters, or candidate pipeline ordering. Load references/full-reference.md only when exact component options or examples are needed.
metadata:
  author: RimeInn
  version: 0.3.0
---

# Rime Gears

## How To Use This Skill

Use this skill to decide which Rime engine component is responsible for a behavior. Keep the main answer focused on the pipeline and load [full-reference](references/full-reference.md) only when the task needs exact option names, YAML examples, or component-specific edge cases.

The built-in behavior below was checked against local librime revision `ecc42fd5`. Defaults refer to code defaults; deployed schema and preset settings can override them. This does not establish minimum upstream release versions or behavior of other plugin builds.

| User Need | Component Area |
|-----------|----------------|
| Key is ignored, consumed, remapped, or commits unexpectedly | `processors` |
| Input text is not split or tagged as expected | `segmentors` |
| Candidates are empty, incomplete, duplicated, or ordered badly | `translators` and `filters` |
| Reverse lookup prefix or URL/symbol mode fails | `recognizer`, `matcher`, `affix_segmentor`, related translators/filters |
| Lua component reference syntax is unclear | Lua component syntax here, implementation in `rime-lua` |

## Engine Pipeline

Rime engine components are configured in `schema.yaml`:

```yaml
engine:
  processors:
    - ascii_composer
    - recognizer
    - key_binder
    - speller
    - punctuator
    - selector
    - navigator
    - express_editor
  segmentors:
    - ascii_segmentor
    - matcher
    - abc_segmentor
    - punct_segmentor
    - fallback_segmentor
  translators:
    - punct_translator
    - script_translator
  filters:
    - simplifier
    - uniquifier
```

Pipeline summary:

1. `processors` receive each key event in order: `kAccepted` consumes it, `kRejected` stops the normal processor chain, and `kNoop` lets the next processor try. Unhandled events still reach post-processing before being passed through.
2. Context updates, including input or caret changes, trigger segmentation and translation. Segmentors propose tagged segments; equal ranges merge tags, longer ranges replace shorter ones, and returning `false` ends that segmentation round.
3. Each enabled translator is queried for a segment and decides whether to respond. Candidate streams are merged lazily using `Translation::Compare`; translator list order alone does not determine candidate order.
4. Applicable `filters` wrap the merged stream in configured order. Formatters run when text is committed, separately from candidate filtering.

## Debug Checklist

Check these before proposing a config change:

1. Is the component in the correct `engine` list and in a sensible order?
2. In `component@namespace`, the part before the first `@` is the registered component class; the rest is its namespace, not a second class. Does this component actually read that namespace? Several built-ins use fixed paths such as `speller` or `editor`.
3. For tag-limited `simplifier` or `reverse_lookup_filter`, use an explicit namespace (for example `simplifier@conversion` with `conversion/tags`); see the reference for the bare-name tag lookup caveat.
4. Does the segmentor produce the tag that the translator or filter expects?
5. Is the issue actually spelling algebra? If yes, use `rime-spelling-algebra`.
6. Is the issue Lua implementation rather than component wiring? If yes, use `rime-lua`.

## Important Edge Case

`recognizer` can accept printable ASCII key presses before `speller` or the editor; it does not match Backspace, Delete, Return, or release events. Its `PushInput()` does not call `Context::BeginEditing()`, so broad patterns can indirectly affect later Backspace behavior by bypassing the code that marks prior selections. For auxiliary tags such as emoji or English hints, use a separate `matcher@namespace` with `namespace/patterns`. One matcher returns at most one matching pattern; tag stacking also depends on equal segment ranges and component order.

## Lua Component Syntax

The locally available librime-lua implementation supports these forms for all four Lua component classes; it is a separate plugin, not part of the core revision guarantee:

| Syntax | Meaning |
|--------|---------|
| `lua_xxx@func_name` | Call global `func_name` from `rime.lua` |
| `lua_xxx@*module_name` | Load `lua/module_name.lua`; return a component function or a table with `func` and optional `init`/`fini` |
| `lua_xxx@*module_name@ns` | Same module with namespace `ns` |
| `lua_xxx@*dir/module` | Load `lua/dir/module.lua` |
| `lua_xxx@*mod*table*func@ns` | Use a nested field from a module-returned table |

For function signatures, lifecycle, `yield`, candidates, and Rime Lua objects, load `rime-lua`.

## Full Reference

Load [full-reference](references/full-reference.md) when you need:

- option tables for built-in processors, segmentors, translators, filters, or formatters;
- concrete YAML examples for a component;
- navigation bindings/default inheritance, ASCII switch keys, dictionary exclusions, or segmented learning;
- OpenCC/simplifier options;
- translator option details such as `dictionary`, `prism`, `packs`, `spelling_hints`, or `initial_quality`;
- complete notes on `matcher`, `recognizer`, `reverse_lookup_filter`, or Lua component variants.

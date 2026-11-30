---
name: rime-spelling-algebra
description: Router and checklist for Rime spelling algebra and formatting rules. Use for xlit, xform, erase, derive, fuzz, abbrev, reorder/dedup, derive fourth-argument variants, Boost.Regex replacement syntax, speller/algebra, script translator canonicalize, translator/preedit_format, translator/comment_format, and chord_composer algebra/output/prompt formats. Load references/full-reference.md for operator details and examples.
metadata:
  author: RimeInn
  version: 0.2.0
---

# Rime Spelling Algebra

## How To Use This Skill

Use this skill when a Rime task involves spelling transformations or display formatting. Load [full-reference](references/full-reference.md) for exact operator semantics, Boost.Regex replacement sequences, and examples.

First decide whether the rule changes input behavior or display only:

| Config Node | Effect |
|-------------|--------|
| `speller/algebra` | changes accepted spellings and compiled prism behavior |
| `translator/canonicalize` | normalizes input prefixes during script_translator syllable lookup; must agree with the compiled prism |
| `translator/preedit_format` | changes composition display only |
| `translator/comment_format` | changes candidate comments only |
| `chord_composer/algebra` | maps chord keys to spellings |
| `chord_composer/output_format` | formats chord output |
| `chord_composer/prompt_format` | formats chord prompt text |

## Operator Choice

| Need | Operator |
|------|----------|
| character-by-character transliteration | `xlit` |
| regex rewrite and discard original spelling | `xform` |
| remove matching spellings | `erase` |
| add aliases while keeping originals | `derive` |
| add spellings marked fuzzy, with a credibility penalty | `fuzz` |
| add abbreviation spellings | `abbrev` |
| sort each contiguous group of specified characters, optionally removing duplicates | `reorder` / `reorder/.../dedup` |

Rules run in order. In `speller/algebra`, changes require redeployment.

Only the compiled spelling-set projection preserves originals for `derive`/`fuzz`/`abbrev`. Display formats and `canonicalize` process one string and cannot produce aliases. `fuzz` alone does not forbid standalone input; script translator's `strict_spelling: true` rejects non-normal spellings only when one syllable spans the entire input.

## Syntax Reminder

The first character outside lowercase ASCII `a`–`z` is the separator and splits the entire rule. It cannot also appear in an argument, even when backslash-escaped; choose a different separator when needed:

```yaml
- xform/^([nl])ue$/$1ve/
- xform|^([nl])ue$|$1ve|
- "xform ^([nl])ue$ $1ve "
```

Replacement strings use Boost.Regex syntax, including `$1`, `$2`, `\u`, `\l`, `\U`, `\L`, and `\E`. Load [full-reference](references/full-reference.md) before relying on less common replacement behavior.

## Debug Checklist

1. Confirm whether the rule belongs in `speller/algebra`, `preedit_format`, or `comment_format`.
2. Check rule order; earlier rewrites affect later rules.
3. Use `derive` when both old and new spellings should work.
4. Use `xform` when the old spelling must stop working.
5. Check `strict_spelling` before relying on fuzzy/abbreviated spellings being excluded from standalone input; it defaults to false and does not disable completion.
6. For `reorder`, keep the key order and optional `dedup` consistent between compiled spellings and runtime `canonicalize`; characters outside the specified order separate groups.

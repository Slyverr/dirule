---
name: dirule
description: Configure and use the Dirule CLI to rename, sort, and check file and directory names in a project or personal folder, including writing dirule.toml rules, presets, categories, and undo. Use when a user asks an agent to set up, preview, apply, or maintain Dirule rules.
---

# Use Dirule

This skill is for using Dirule in a user's project or folders, not for changing Dirule's source code.

## Before you start

- Run `dirule --version`. If Dirule is missing, tell the user; do not install it unless asked.
- The installed version wins over this skill and the online docs. Check `dirule <command> --help` before relying on an option.
- Settle the exact target directory, and whether the user wants project rules, a one-time sort or rename, or user-wide presets and categories.
- Read any existing `dirule.toml` and `.diruleignore` first, and keep what is already there.

## Write project rules

Rules live in `dirule.toml` at the target's root. `dirule init` creates a starter file; use it only when none exists, and never overwrite an existing config.

```toml
version = "1.5"            # schema version; keep the one dirule init writes
ignore = ["vendor/**"]     # optional: never scanned, even if tracked

[[rules]]
name = "Archive invoices"
match = "Invoices/<year>-<vendor>-<title>.pdf"
kind = "file"              # file, directory, or any (default)
to = "template:Archive/${year}/${vendor|kebab-case}/${title|kebab-case}.pdf"

[[rules]]
name = "Require kebab case"
match = "src/**/*.md"
mode = "check"             # report only, never renamed; default is apply
to = "builtin:kebab-case"

[[rules]]
name = "Normalize other files"
match = "**/*"
kind = "file"
exclude = ["**/README.md"] # skip for this rule; later rules may still match
to = "builtin:kebab-case"
```

- Rules run in order and the first match owns each path, so put specific rules before general ones.
- `match` is a glob on the target-relative path with `/` on every platform: `*`, `**`, `?`, classes, and braces. Named captures such as `<year>` feed the template. It is not a regular expression.
- `to` is `builtin:` with `snake-case`, `kebab-case`, `camel-case`, or `pascal-case`, or `template:` using captures and `${name}`, `${stem}`, `${extension}`, `${parent}`, `${path}`. A filter such as `${vendor|kebab-case}` transforms one value.
- Add spellings the case splitter cannot infer, such as `iOS`, under `[acronyms]` with `entries = ["iOS"]`.
- Dirule already skips VCS-ignored untracked paths. Use `.diruleignore` for extra exclusions, and do not edit `.gitignore` unless asked.
- Run `dirule validate` after every edit and fix its errors before planning.

Full reference, including language-server updates: [configuration guide](https://github.com/Slyverr/dirule/blob/main/docs/configuration.md).

## Preview, apply, and verify

- Preview first: `dirule plan` for project rules, or `sort` and `rename` without `--apply` for one-off operations. Quick operations ignore `dirule.toml`.
- Review every proposed move and any language-server edits. Stop and report conflicts or unexpected moves instead of forcing them.
- Apply only when the user asked for the changes. `dirule apply` and `--apply` ask for confirmation; add `--yes` only when the user asked for a non-interactive run after reviewing the plan.
- Afterwards run `dirule check`, or rerun the quick operation as a preview, and report the result and the run ID.
- `dirule check` exits `0` when names comply, `1` when changes or conflicts remain, and `2` when it could not run. Treat `2` as an error.
- Run `dirule undo RUN_ID` only when the user asks, or to recover from an apply they approved.

## User-wide settings

Presets (`dirule presets`) and sort categories (`categories.toml` in Dirule's user config directory) apply across projects. Inspect them with `dirule presets list` and `dirule categories list`, keep them out of project configs, and follow the [usage guide](https://github.com/Slyverr/dirule/blob/main/docs/usage.md) for their locations and format.

## Ask

`dirule ask` is experimental and needs a configured model provider. Prefer the normal commands when the user knows the operation. Ask does not read file contents, but the provider receives the prompt, target path, entry names, rule excerpts, and preview data, so do not send sensitive names without the user's direction. Ask applies changes only after the user approves the exact proposal in a terminal. See the [Ask guide](https://github.com/Slyverr/dirule/blob/main/docs/assistant.md).

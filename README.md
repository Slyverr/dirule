# Dirule

Dirule is a local-first CLI that keeps file and directory names in order. Write naming rules once, preview what they would change, and apply them after review. Every applied run can be undone.

![Animated Dirule showcase: previewing LSP reference updates, checking naming rules, and sorting files](docs/assets/showcase/dirule-showcase.gif)

More in the [full-quality video](docs/assets/showcase/dirule-showcase.mp4) and the [screenshots](docs/assets/showcase/).

## What it does

- Renames and moves paths with ordered glob rules, named captures, and case transformations.
- Sorts loose files by extension or category, with your own categories if you want them.
- Checks naming conventions without changing files, locally or in CI.
- Updates source references through language servers when project rules rename files.
- Previews every change, refuses to overwrite existing paths, and records runs so they can be undone.

Dirule is in active development. Configuration and commands may change before `1.0`; the [changelog](https://github.com/Slyverr/dirule/blob/main/CHANGELOG.md) says what changed in each release.

## Install

Install the latest release from crates.io with Cargo:

```sh
cargo install --locked dirule
```

Prebuilt binaries with shell and PowerShell installers, a specific release, Nix, and shell completions are covered in the [installation guide](https://github.com/Slyverr/dirule/blob/main/docs/installation.md).

## Quick start

From the directory you want to manage:

```sh
dirule init      # create a starter dirule.toml
dirule plan      # preview the changes
dirule apply     # apply them after confirming
```

Rules live in `dirule.toml`. The first matching rule owns each path, so put specific rules first:

```toml
version = "1.5"

[[rules]]
name = "Archive invoices"
match = "Invoices/<year>-<vendor>-<title>.pdf"
kind = "file"
to = "template:Archive/${year}/${vendor|kebab-case}/${title|kebab-case}.pdf"

[[rules]]
name = "Normalize other filenames"
match = "**/*"
kind = "file"
to = "builtin:kebab-case"
```

For a one-off cleanup without a config, quick commands preview by default and change files only with `--apply`:

```sh
dirule sort --target ~/Downloads
dirule rename kebab-case --target ~/Downloads --apply
```

## Documentation

- [Installation](https://github.com/Slyverr/dirule/blob/main/docs/installation.md): release installers, checksums, Nix, and shell completions.
- [Usage](https://github.com/Slyverr/dirule/blob/main/docs/usage.md): commands, sorting and categories, presets, and reviewing or undoing runs.
- [Configuration](https://github.com/Slyverr/dirule/blob/main/docs/configuration.md): matching, templates, exclusions, and language-server updates.
- [Examples](https://github.com/Slyverr/dirule/tree/main/examples): copyable configs for project naming, download categories, and check-only rules.
- [CI](https://github.com/Slyverr/dirule/blob/main/docs/ci.md): `dirule check`, exit codes, the reusable GitHub Actions workflow, and a pre-commit hook.
- [Ask](https://github.com/Slyverr/dirule/blob/main/docs/assistant.md) (experimental): describe a change to a model and approve its proposal.

## Use with coding agents

Dirule ships an [Agent Skill](https://github.com/Slyverr/dirule/blob/main/skills/dirule/SKILL.md) that teaches coding agents the `dirule.toml` format and how to preview, apply, and undo changes safely. Install it globally with the [Skills CLI](https://github.com/vercel-labs/skills), using `npx` or Bun's `bunx`:

```sh
npx skills add Slyverr/dirule --skill dirule -g
# or
bunx skills add Slyverr/dirule --skill dirule -g
```

Drop `-g` to add it to the current project only, for example to share it with a team through the repository. The skill only provides instructions, so install Dirule itself as described above.

## Contributing

Bugs, questions, and ideas go in [GitHub issues](https://github.com/Slyverr/dirule/issues). See [CONTRIBUTING.md](https://github.com/Slyverr/dirule/blob/main/CONTRIBUTING.md) before opening a pull request, and the [security policy](https://github.com/Slyverr/dirule/blob/main/.github/SECURITY.md) to report a vulnerability privately.

## License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/Slyverr/dirule/blob/main/LICENSE) file for details.

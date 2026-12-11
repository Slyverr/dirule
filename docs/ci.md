# CI and automation

Commit `dirule.toml` at the project root, then run `dirule check` from that directory. `check` never changes paths. It exits with status `0` when names comply, `1` when changes or conflicts are found, and `2` when Dirule cannot evaluate the check.

Use JSON when another tool needs the plan details:

```sh
dirule check --format json --color never
```

Successful JSON output goes to stdout. A check that finds violations also writes a versioned error document to stderr and exits with status `1`. See [JSON output](#json-output) for the documents and stable codes.

## GitHub Actions

The reusable workflow checks out the calling repository, installs a pinned Dirule release from crates.io, and runs `dirule check` on Ubuntu:

```yaml
name: Dirule

on:
  push:
  pull_request:

permissions:
  contents: read

jobs:
  check:
    uses: Slyverr/dirule/.github/workflows/dirule-check.yml@main
    with:
      dirule-version: "0.5.0"
```

The workflow version reference and CLI version are independent: use a full commit SHA instead of `@main` when you need to pin the workflow itself, and update `dirule-version` when upgrading the CLI. A failing check exits nonzero and fails the job.

For a custom job or runner, install Dirule and run the check directly:

```yaml
- uses: actions/checkout@v7
- uses: dtolnay/rust-toolchain@stable
- name: Install Dirule
  run: cargo install --locked --version 0.5.0 dirule
- name: Check project paths
  run: dirule check --color never
```

## Pre-commit

To check the whole project before each commit, add a local hook to `.pre-commit-config.yaml`:

```yaml
minimum_pre_commit_version: "4.4.0"
repos:
  - repo: local
    hooks:
      - id: dirule-check
        name: Check project paths with Dirule
        entry: dirule check --color never
        language: unsupported
        types: [file]
        always_run: true
        pass_filenames: false
```

Install Dirule separately and make sure it is on `PATH`. This hook checks the configured target as a whole; it does not limit the check to staged paths.

## JSON output

This section describes output version 1.4. Commands with `--format` accept `human` or `json`. A successful JSON result is one document on stdout with a `schema_version` field. Dirule never puts two JSON documents in one stream. Argument parsing errors, commands without `--format`, and `presets export`, which writes TOML, use plain-text errors.

When a command fails after its arguments are parsed, JSON mode writes one error document to stderr and exits with the status it reports:

```json
{
  "schema_version": "1.4",
  "error": {
    "code": "command_error",
    "kind": "command",
    "message": "command failed",
    "exit_code": 2
  }
}
```

- `code` is `check_failed` when `check` found changes, check-only violations, or conflicts (exit `1`), or `command_error` when the command could not complete (exit `2`). Success exits `0`.
- `kind` classifies the failure: `check_failure`, `configuration`, `configuration_selection`, `target`, `scan`, `apply`, `journal`, `preset`, or the fallback `command`. Added in 1.2.
- `message` is for display and may change between releases. Branch on `code`, `kind`, and `exit_code`.

When `check --format json` finds violations, stdout has the plan result and stderr has the `check_failed` document.

`apply --format json` writes its result to stdout. Without `--yes`, it first prints a human-readable preview to stderr and asks for confirmation; in a non-interactive session the confirmation error goes to stderr as JSON, so stderr is not JSON-only then. In automation, preview with `plan --format json` and apply with `apply --yes --format json`. Quick operations behave the same way with `--apply`.

### Conflicts

Each plan conflict has a stable `kind`, the target-relative `path`, sorted `related_paths` listing the moves involved, a display `reason`, and a `suggestion`. Paths use `/` on every platform. Added in 1.1.

```json
{
  "kind": "duplicate_destination",
  "path": "archive/report.txt",
  "related_paths": ["Archive/report.txt", "Report.txt", "archive/report.txt"],
  "reason": "multiple entries have the same planned destination",
  "suggestion": "Adjust the rules so each entry maps to a unique destination."
}
```

- `duplicate_destination`: several entries have the same destination.
- `destination_occupied`: the destination exists and no planned move frees it.
- `file_destination_parent`: a file's destination is also the parent of another destination.
- `unsafe_parent`: a destination's parent can't be safely traversed or created.
- `dependent_move`: the move depends on another move that is skipped because of a conflict.

### Diagnostics

Plan results have a `diagnostics` array (added in 1.3). Each diagnostic has a stable `kind`, a target-relative `path` (`null` when it isn't valid Unicode), a display `message`, and a `suggestion`. The older `findings` array of message strings remains for compatibility.

- `skipped_symlink`: a symbolic link, which Dirule skips.
- `skipped_non_regular_entry`: neither a regular file nor a directory.
- `skipped_non_unicode_path`: a path that can't be represented as Unicode.
- `skipped_git_non_unicode_path`: a Git-tracked path with non-Unicode bytes.
- `check_only_violation`: a check-mode rule expects a different path. Added in 1.4.

Branch on `kind` for conflicts and diagnostics; `reason`, `message`, and `suggestion` may change. Arrays are in a stable order for the same target and config.

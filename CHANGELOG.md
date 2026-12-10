# Changelog

## Unreleased

## Version 0.5.1

### Fixed

- `dirule check` no longer starts configured language servers. It only reports path compliance, so a missing server no longer turns a non-compliant tree into exit status 2.
- Plans report a conflict when a directory would be moved inside itself, instead of failing during apply.
- A language-server wrapper that leaves helper processes running no longer keeps Dirule waiting after the server is stopped.
- Language-server edits that start at the same position are applied in the order the server sent them.
- Preset names that are Windows device names, such as `con` or `nul`, are rejected.
- In `dirule ask` conversations, a turn stopped by a limit keeps the results of tools that already ran, so the next message no longer fails because a tool call has no result.

## Version 0.5.0

### Added

- Configure language servers to update source references when paths are renamed. Plans show returned edits, and apply journals them so undo can restore both paths and document text.

- Reusable GitHub Actions workflow that installs a pinned Dirule release and checks project paths.
- Copyable examples for project naming rules, check-only rules, and custom sorting categories.

## Version 0.4.1

### Added

- Install the CLI from crates.io with `cargo install --locked dirule`.

## Version 0.4.0

### Added

- Experimental `dirule ask` can use OpenAI-compatible Chat Completions or native OpenAI Responses profiles to inspect targets and rule sources, preview operations, and—with approval—create a project config, apply changes, or undo a journaled run.
- Start a multi-turn Ask conversation by running `dirule ask` without a prompt in a terminal. Keep conversation context in memory for the session with `/help`, `/reset`, `/status`, and `/quit`; models can end an interactive session when the user clearly asks to leave.
- Per-rule `mode = "check"` policies that report naming violations without applying those rules' renames.
- Bare `dirule sort` that previews sorting with every category in the effective catalog.

### Improved

- Present Ask model and tool activity with colored progress, clear labels, and separated Markdown responses.
- Show live `dirule ask` progress for model turns, tool calls, and approval pauses.

## Version 0.3.0

### Added

- List the effective built-in and user-defined sort categories with `dirule categories list`.

### Fixed

- Reject category extensions with multiple leading dots instead of silently normalizing them.

### Improved

- Expose application previews through read-only accessors so callers cannot replace the reviewed plan or its paired scan snapshot.

## Version 0.2.1

### Fixed

- Preserve comments and formatting when editing an existing TOML configuration.

### Improved

- Defer `.diruleignore` matcher setup until a Git-tracked path needs recovery.

## Version 0.2.0

### Added

- Preview-first `sort` and `rename` commands that reuse the existing planner, apply flow, and undo journal.
- Multi-selector sorting with built-in and user-configurable file categories.
- Target-aware configuration discovery from a local `dirule.toml` or one global preset bound to the exact target.
- Target-wide `ignore` patterns that exclude matching paths even when Git tracks them.
- Project-level `.diruleignore` exclusions for tracked and untracked paths, while VCS-ignored untracked paths remain excluded.
- Structured plan findings, conflict details, and command errors in JSON output.

### Fixed

- Valid rename chains and cycles no longer conflict with destinations vacated by other planned moves.
- Scans skip Git metadata paths and return findings in stable order.

### Improved

- Name the starter rule accurately for both files and directories.
- Reduce scan and conflict-planning overhead on large targets and configurations with many path patterns.

## Version 0.1.0

### Added

- CLI commands to initialize and validate configs, preview and check plans, apply changes, manage presets, and inspect or undo journaled runs.
- Ordered, versioned TOML rules with glob matching, named captures, destination templates, built-in case transforms, custom acronyms, entry-kind filters, and exclusions.
- Ignore-aware scanning and conflict-safe file and directory renames. Dirule changes paths without rewriting file contents.
- Human-readable and JSON output, terminal color controls, and shell completion generation.
- Common short options for targets, configs, presets, output formats, and non-interactive confirmation.

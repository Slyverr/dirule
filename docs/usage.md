# Usage

## Preview and apply configured rules

`plan` shows the changes a selected configuration would make. `check` succeeds when paths comply and reports failure when changes or conflicts are found, without changing files. `apply` previews again, asks for confirmation, and applies the approved plan.

```sh
dirule plan
dirule check
dirule apply
```

Use `--config FILE` or `--preset NAME` to select a configuration explicitly, and `--target PATH` to choose the directory. `--yes` skips the apply prompt for non-interactive use; it does not bypass conflict or safety checks. Use `--on-conflict skip` to apply unrelated safe moves while skipping conflicts and moves that depend on them. Dirule never overwrites an existing path.

## Sort and rename without a project config

Quick operations preview by default and do not load `dirule.toml` or a preset. Add `--apply` to request changes; Dirule asks for confirmation unless `--yes` is also supplied.

```sh
dirule categories list
dirule sort --target ~/Downloads
dirule sort pdf --target ~/Downloads
dirule sort images videos documents --target ~/Downloads
dirule sort --by extension --target ~/Downloads --recursive
dirule rename kebab-case --target src/
```

`sort` accepts multiple extensions or categories. With no selectors it previews every category in the effective catalog, including user categories and built-in overrides. Extensions match case-insensitively; direct files are selected by default, and `--recursive` includes nested files. Files that match no category stay in place. The built-in categories are `images`, `videos`, `audio`, and `documents`; they match explicit extension lists, not MIME types or file contents, and route files to their configured folders. `sort --by extension` places each file with a final extension in its own bucket. `rename` transforms file and directory names with `snake-case`, `kebab-case`, `camel-case`, or `pascal-case`; `--recursive` includes nested entries.

Users can add categories or replace built-in category definitions with `categories.toml` in Dirule's user config directory:

- Linux and other Unix systems: `$XDG_CONFIG_HOME/dirule/categories.toml`, falling back to `~/.config/dirule/categories.toml`.
- macOS: `~/Library/Application Support/dirule/categories.toml`.
- Windows: `%APPDATA%/dirule/categories.toml`.

For example:

```toml
version = "1.0"

[[categories]]
name = "ebooks"
extensions = ["epub", "mobi"]
destination = "reading/books"
```

See the [custom download categories example](../examples/download-categories/README.md) for a ready-to-adapt catalog and commands.

Quick operation details:

- An extension selector moves matches into a target-level `<extension>s/` folder, so `sort pdf png` uses `pdfs/` and `pngs/`. A category name wins over an extension with the same spelling; write `.name` to select the extension.
- The built-in categories move files to `media/images/`, `media/videos/`, `media/audio/`, and `documents/`.
- `sort --by extension` makes one folder per final extension. Files without an extension, including dotfiles such as `.profile`, stay in place.
- With `--recursive`, `sort` collects nested files into the target-level folders. Two files with the same name are reported as a conflict.
- Category names start with a lowercase letter and use lowercase letters, digits, or hyphens. Extensions are ASCII letters or digits, with an optional leading dot. Destinations are relative paths under the target using `/`. Defining a built-in name replaces that category's extensions and destination.
- The catalog is validated before scanning. A malformed file, an unknown `version`, or selected categories that send one extension to different destinations are errors.
- Quick operations change paths only, never overwrite existing paths, and use the same conflict handling, journal, and undo as configured rules. They ignore the config's `ignore` list.

Quick sorting and renaming operations change paths only. Project-configured rules can also request source-reference edits from matching configured language servers. Dirule shows those edits in the plan and records them with the rename so undo can restore the previous document text. See the [configuration guide](configuration.md#language-server-reference-updates) for setup and limits.

## Presets

Save a project config as a reusable user preset, then select it for another target:

```sh
dirule presets save downloads
dirule plan --preset downloads --target ~/Downloads
dirule presets list
dirule presets export downloads > downloads.toml
dirule presets remove downloads
```

By default, `presets save` reads `dirule.toml` from the current directory. Use `--config FILE` to save another config. To apply a preset to a different folder, pass `--target PATH`; this overrides the target stored in the preset. To import a preset on another machine, export it and save the TOML file there with `dirule presets save downloads --config downloads.toml`. Existing presets are not overwritten. Removing a preset asks for confirmation; use `--yes` in a non-interactive run.

Presets are stored as `NAME.toml` under `dirule/presets/` in the same user config directory as `categories.toml`. Names use ASCII letters, digits, `_`, or `-`.

## Review and undo applied runs

Every successful apply records filesystem moves in Dirule's user state directory and prints a run ID. Inspect and undo a run with:

```sh
dirule runs list
dirule runs show RUN_ID
dirule undo RUN_ID
```

Undo reverses the run's renames in reverse order. It asks for confirmation; use `--yes` in a non-interactive session. Before changing anything, Dirule checks that every moved entry is unchanged at its destination and that every original path is free. If not, it changes nothing. It removes only empty destination-parent directories that the run created. Running undo again on an undone run reports that it is already undone.

Runs are stored outside the target, in Dirule's user state directory:

- Linux and other Unix systems: `$XDG_STATE_HOME/dirule/runs/`, falling back to `~/.local/state/dirule/runs/`.
- macOS: `~/Library/Application Support/dirule/runs/`.
- Windows: `%LOCALAPPDATA%/dirule/runs/`.

If that directory can't be written, apply fails before changing anything. `plan`, `check`, a declined or rejected apply, and an apply with nothing to do create no run. On Unix the run files are readable only by their owner.

The journal does not copy renamed files, but it stores complete before-and-after text for source documents changed by LSP reference updates so undo can restore them. It is recovery history, not a general file backup.

Each step is recorded before and after it happens, so a run interrupted by a crash stays listed as interrupted. It can be undone when the journal and the filesystem show which moves finished; if that is unclear, Dirule leaves it untouched. An interrupted undo can be run again. A run whose rollback failed is listed as partially recovered.

## Output for scripts

Commands that support `--format` accept `human` or `json`. JSON output is versioned and intended for scripts. Use `--color auto|always|never` to control terminal colors; automatic color also honors `NO_COLOR` and `TERM=dumb`.

The [JSON output](ci.md#json-output) section of the CI guide describes the documents, error codes, and exit statuses.

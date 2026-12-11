# Configuration

Project rules live in `dirule.toml` at the target's root. Start with `dirule init`, then edit the generated file. `dirule validate` checks and compiles the selected config without scanning the target. This page describes configuration format 1.5.

## Example

```toml
version = "1.5"
name = "Downloads"
target = "."
ignore = ["generated/api/**", "vendor/**"]

[acronyms]
entries = ["iOS", "eBay"]

[[rules]]
name = "Archive invoices"
match = "Invoices/<year>-<vendor>-<title>.pdf"
kind = "file"
to = "template:Archive/${year}/${vendor|kebab-case}/${title|kebab-case}.pdf"

[[rules]]
name = "Normalize directories"
match = "**/*"
kind = "directory"
to = "builtin:kebab-case"

[[rules]]
name = "Normalize remaining files"
match = "**/*"
kind = "file"
exclude = ["**/*.md"]
to = "builtin:kebab-case"
```

`version` is required. `name` labels the configuration. `target` defaults to `.`. `ignore`, `acronyms`, and `lsp` are optional. `rules` is an ordered, non-empty array. Unknown fields, kinds, namespaces, transformations, malformed patterns, and invalid templates are errors that name the field or rule.

## Rules

Each rule has a `name`, a `match` pattern, and a `to` destination. Rules run in declaration order against original paths: the first rule matching an entry's path and `kind` owns it, and later rules never see its planned destination. A kind mismatch or a matching per-rule `exclude` does not claim the entry, so later rules can still match it. Unmatched entries keep their paths.

- `kind` accepts `file`, `directory`, or `any` and defaults to `any`.
- `exclude` lists patterns, with the same syntax as `match`, that skip entries for this rule only. Excluding a directory does not exclude its descendants.
- `mode` accepts `apply` or `check` and defaults to `apply`.

A `check` mode rule claims entries like any other rule and reports the destination it expects, but never renames them, including during `apply`. `check` fails while any check-mode rule has an unmet destination. Other apply-mode rules still run, and a check-mode directory does not virtually move its descendants; children continue from the path that will actually remain.

```toml
[[rules]]
name = "Require kebab case in CI"
match = "src/**/*.rs"
mode = "check"
to = "builtin:kebab-case"
```

## Patterns

Patterns match the complete path relative to the target, use `/` on every platform, and are case-sensitive by default. They are globs with named captures, not regular expressions.

| Syntax | Meaning |
| --- | --- |
| `*` | Zero or more characters within one path component. |
| `?` | One character within one path component. |
| `[abc]`, `[a-z]` | One character from a set or range. |
| `[!abc]` | One character outside a set. |
| `{jpg,png}` | One alternative; nested alternatives are unsupported. |
| `**` | Zero or more path components. |
| `(?i)`, `(?-i)` | Switch case-insensitive matching on or off for the rest of the component. |
| `<name>` | Capture one or more characters within a component, ending at the next literal delimiter or `/`. |
| `\*` | Literal `*`; in TOML, use a literal string such as `match = '\*'`. |

- `*`, `?`, character classes, and captures do not cross `/`; `**` does.
- `**/` can match zero directories, so `**/*.pdf` matches both `invoice.pdf` and `archive/invoice.pdf`.
- Capture names are unique per pattern and use `[A-Za-z_][A-Za-z0-9_]*`.
- Adjacent captures, and captures next to `*` or `?`, are invalid because their boundaries are ambiguous: `<year>-<title>.pdf` is valid, `<first><last>.txt` is not.
- Captures inside alternatives are unsupported; an alternative is one value.

## Destinations

`to` has the form `builtin:NAME` or `template:PATH`. Only the first colon separates the namespace, so later colons belong to the value.

A built-in transformation renames the entry in place. For files it transforms the stem and keeps the extension. For directories it transforms the name, keeps a leading dot, and descendants follow the new path. The transformations are `snake-case`, `kebab-case`, `camel-case`, and `pascal-case`.

A template gives the complete target-relative destination:

- `${path}`, `${parent}`, `${name}`, `${stem}`, and `${extension}` insert values from the entry, and each capture such as `<year>` provides `${year}`.
- `${path}` and captures come from the original path, `${parent}` from the planned parent, and `${name}`, `${stem}`, and `${extension}` from the original name.
- `${extension}` has no dot and is empty when there is none. The extension is the suffix after the last dot, except that a leading dot alone is not one.
- `${value|kebab-case}` applies one built-in transformation before inserting the value. It produces the same output as `builtin:kebab-case` for the same input.
- `$$` inserts a literal `$`. There is no other escaping or nesting.
- `/` in a template creates subdirectories. Templates must be relative; absolute paths and `.` or `..` components are rejected. `${path}` and `${parent}` may contain `/`; other values and captures must be a single component.
- Unknown values, missing captures, multiple filters, and unknown transformations are errors.

## Word splitting and acronyms

All transformations and template filters split names into words the same way:

- Between a lowercase letter and an uppercase one: `MyConfig` is `My` + `Config`.
- Before the last capital of an uppercase run that starts a lowercase word: `HTTPServer` is `HTTP` + `Server`, and `MyXMLParser` is `My` + `XML` + `Parser`.
- At letter and digit transitions, and at punctuation, which is replaced by the output style's separator.

`snake-case` and `kebab-case` lowercase the words and join them with `_` or `-`. `camel-case` lowercases the first word and capitalizes the rest; `pascal-case` capitalizes every word. Neither adds a separator. Leading and trailing punctuation creates no empty words, scripts without case keep their letters, and a dotfile keeps its leading dot.

The `[acronyms]` table is project-specific and empty by default. Its `entries` add exact alphabetic spellings that the rules above cannot infer, such as `iOS` in `iOSGuide`. Entries apply to every transformation and filter, match only at word boundaries, and longer entries win. Duplicates are rejected. There is no bundled dictionary; uppercase runs such as `HTTP` already work without one.

## Ignoring paths

Dirule respects VCS ignore rules: nested `.gitignore` files, `.git/info/exclude`, Git's global excludes file, and `.ignore` files outside Git. In a Git repository, ignored untracked paths are skipped while tracked paths stay eligible. If Git is not available inside a repository, planning fails instead of missing tracked paths. Git metadata (`.git`) is never scanned, and a target inside it is rejected. Hidden files are not skipped for being hidden.

Two more layers exclude paths:

- `.diruleignore` at the target root uses ignore-file patterns and applies to tracked and untracked paths. Negation is not supported, and it cannot bring back a VCS-ignored path.
- The top-level `ignore` list uses rule pattern syntax. Matching files and directories, with all their descendants, are never scanned or planned, even when Git tracks them. It does not stop a rule from choosing a destination under an ignored path. Quick operations do not use it.

An unreadable or malformed ignore file stops planning. Dirule never edits ignore files.

## Selecting a config

- `--config FILE` and `--preset NAME` load exactly that source and take precedence. They can't be combined, and nothing is merged.
- Otherwise Dirule reads `dirule.toml` in the target directory: `--target`, or the current directory. A present but invalid local config is an error, with no fallback.
- If there is no local config, Dirule selects the one user preset whose `target` is an absolute or `~/` path resolving to the same directory, including through symlinks. Several matches are an error. Relative preset targets such as `.` never match this way.
- Parent directories are never searched.
- `--target` overrides the config's target. Relative targets and `--config` paths resolve from the current directory, and `~` expands to the home directory without shell evaluation.
- `validate` has no `--target`; it uses the current directory, accepts `--config` and `--preset`, and never needs the target to exist.

## Language-server reference updates

Configure language servers to update source references when a planned rename changes a filename. For example:

```toml
[lsp]
reference_updates = "required"

[[lsp.servers]]
command = "rust-analyzer"
args = []
root_markers = ["Cargo.toml"]

[lsp.servers.languages]
rs = "rust"
```

`reference_updates` accepts `required`, `best-effort`, or `off` and defaults to `required`. The policy is project-wide; individual servers do not override it. It applies to file extensions mapped by configured servers, and each extension can belong to one server; other paths remain ordinary path-only renames. With `required`, planning fails if a matching server is missing, cannot start, does not support renames, or returns an unsupported edit. `best-effort` keeps the path plan and shows a warning when reference updates are unavailable. `off` skips LSP requests.

`languages` maps file extensions to LSP language identifiers; one TypeScript server can map `ts` to `typescript` and `tsx` to `typescriptreact`. `command` is an executable name looked up in `PATH`, an absolute path, or a path relative to the config file. Arguments are passed directly without a shell.

Before requesting edits, Dirule opens the scanned source files that are being renamed in the server session. This gives servers that build their project view from opened documents enough context to find references. The server receives those source texts through its local stdio process; choose a server command you trust.

`dirule plan` starts each matching server and requests `workspace/willRenameFiles`; its preview includes the returned source edits. `dirule check` never starts language servers, because it only reports whether paths comply. `dirule apply` applies those edits with the path changes and journals both, so `dirule undo RUN_ID` restores the previous paths and source contents if they have not changed since the apply.

`root_markers` are searched upward from each renamed path to find the workspace root. Dirule groups rename requests by that root, which supports several language projects under one target; if no marker is found, the target is used. This also works when the config comes from a global preset. Run `dirule lsp status` to check whether configured executables can be found; it does not start them. `plan` is the command that tests whether a server can handle a real rename request.

Edits are limited to regular text files inside the target; edits elsewhere and resource operations are rejected. References that the server does not report, such as dynamic imports or generated code, are not updated, so review the plan before applying.

## Planning and safety

- Dirule builds one plan from all rules before changing anything, and `plan` and `check` never change files.
- The target directory itself is never renamed. Missing destination parents are created during apply.
- Existing paths are never overwritten. A destination counts as free when another planned move vacates it; move chains and cycles go through temporary sibling paths. Other occupied destinations, shared destinations, and moves that depend on them are conflicts.
- Apply aborts on conflicts unless `--on-conflict skip` is given, which applies independent moves and skips the conflicts, moves that depend on them, and descendants of a skipped directory.
- Case-only renames work on case-insensitive filesystems.
- Apply checks again that the target, sources, and destinations have not changed since planning. If a move fails, completed moves are rolled back and created directories removed; any rollback failure is reported.
- Symlinks are skipped and never followed. Names that are not valid Unicode are skipped and reported. On Windows, reserved characters, trailing spaces or periods, and reserved device names are rejected as destinations.

## Format versions

Every config declares `version` as a quoted `major.minor` string. Dirule migrates older configs step by step to the current format when it reads them, without changing their meaning or the file, and rejects versions it doesn't know. Fields added in later versions take their earlier behavior: `kind = "any"`, empty `exclude` and `ignore` lists, `mode = "apply"`, and, from 1.4 to 1.5, `lsp.reference_updates = "required"` with no servers.

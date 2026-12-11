# Contributing

Dirule is a Rust Cargo workspace. Keep contributions focused and update the user documentation when behavior changes. For a larger change, or one that changes CLI or configuration behavior, open an issue first so the approach can be agreed before you write it.

Versioning, the changelog, and releases are in [docs/releasing.md](docs/releasing.md). Vulnerabilities are reported privately as described in [.github/SECURITY.md](.github/SECURITY.md). Coding agents also follow [AGENTS.md](AGENTS.md).

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).

## Workspace boundaries

- Put rule data, matching, transformations, validation, and planning in `dirule-core`.
- Put traversal and filesystem operations in `dirule-fs`.
- Keep CLI parsing and output in `dirule`.
- Put frontend-neutral configuration, preset, preview, and apply services in `dirule-app`; do not add CLI or UI dependencies there.
- Add a dependency to the narrowest crate that needs it. Prefer a maintained library over a custom parser or filesystem implementation when it fits the required behavior.
- `dirule-fs` depends on `dirule-core`, and `dirule-app` coordinates both. Frontends may depend on these crates for public types but should not duplicate their behavior. Avoid dependency cycles.

The CLI is Dirule's only user interface at this stage. Prefer portable standard-library behavior, and isolate platform-specific filesystem guarantees inside `dirule-fs` when they are required.

## Filesystem safety

Calculate and validate a complete plan before changing any file. Never overwrite an existing path. Respect the project's ignore rules, skip symlinks unless a later design explicitly supports them, and revalidate sources and destinations when applying a plan. Keep path matching and transformations in `dirule-core`; filesystem traversal must not decide rule semantics.

## Rust style

Use Rust 1.88 or newer for local development and validation. That is the minimum supported Rust version; [docs/releasing.md](docs/releasing.md#minimum-supported-rust-version) covers when it can change.

Use blank lines to separate distinct steps in function bodies and type declarations. Keep related declarations and operations together, and keep the import block contiguous. Do not add blank lines mechanically between every statement; use them to make logical transitions easier to scan. Run `cargo fmt` for standard Rust formatting.

## Validation

Run the checks relevant to the change from the workspace root:

```sh
cargo fmt --all -- --check
cargo check --workspace --locked
cargo test --workspace --locked
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo deny check
```

For changes to rule behavior, cover the behavior and its edge cases. For filesystem changes, also cover conflicts, ignored paths, and failure paths. State which checks ran when reporting the change.

## Tests

Put integration tests for public behavior in the crate's `tests/` directory and group larger suites by behavior. For a multi-file suite, use one integration-test entry point with sibling modules, such as `tests/cli_flow.rs` and `tests/cli_flow/`; keep shared fixtures in that suite's `common.rs`. Exercise public APIs as a downstream caller would, or invoke the real CLI in an isolated temporary project. Keep focused unit tests beside the implementation only when they need private behavior that cannot be covered meaningfully through the public API; do not expose internals just to test them. Avoid duplicating the same behavior at both levels or collecting crate-wide behavior tests in `lib.rs`.

Prefer real deterministic logic over mocks. Use mocks or fakes at genuine external boundaries when they make a test more reliable; use temporary directories for filesystem behavior and invoke the CLI for end-to-end command behavior.

## Benchmarks

Run the Criterion benchmarks with:

```sh
cargo bench -p dirule-core --bench core
cargo bench -p dirule-fs --bench scan
cargo bench -p dirule-fs --bench apply
```

`core` covers config parsing, pattern matching, transforms, and planning. `scan` covers traversal with VCS and configured ignores, and `apply` covers destination validation and renames with and without journaling.

To claim a performance change, save a baseline with `-- --save-baseline NAME` on the base commit and compare the candidate with `-- --baseline NAME`, on the same machine and toolchain, close together in time. Report both commit IDs, and repeat the comparison when load or outliers make it unclear. Short runs are exploratory only. Do not commit Criterion output.

## Documentation

Each fact has one canonical document. Other files link to it instead of repeating it.

- User documentation lives in `README.md`, `docs/`, and `examples/`; `docs/releasing.md` is the one maintainer guide there. For a user-visible change to behavior, commands, configuration, or workflows, update the affected pages in the same change. Code and tests are authoritative for implemented behavior; the guides document the contracts users rely on, such as the configuration format and JSON output versions.
- The consumer-facing Agent Skill at `skills/dirule/SKILL.md` teaches agents to use Dirule in other projects. Review it when CLI or assistant behavior, configuration, presets, categories, or filesystem safety workflows change, including provider data flow and approval gates. It carries a compact summary of the `dirule.toml` format, because the CLI help does not describe it. Keep that summary and its examples in step with the configuration guide, and link to the user docs for everything else rather than copying the full reference.
- Contributor and maintainer rules live in this guide and in [docs/releasing.md](docs/releasing.md). [AGENTS.md](AGENTS.md) holds only what is specific to coding agents and links here for everything else.

## Configuration schema version

The `dirule.toml` `version` is the configuration schema version, separate from the release version. Bump it at most once per release, from the latest version users have seen, and group every unreleased schema change into that one bump; never add a version per feature or commit. Before bumping, check released versions, release branches, and published examples. If users may already have configs with an intermediate version, keep a migration from it; otherwise migrate straight from the last exposed version. Each migration is one step from one version to the next and keeps the config's meaning; a change that alters existing meaning needs a new major version. Update the migration tests, shipped examples, and the configuration guide in the same change.

## Changelog

Every user-visible change adds an entry under `## Unreleased` in [CHANGELOG.md](CHANGELOG.md), in the same commit as the change. Headings and wording are described in [docs/releasing.md](docs/releasing.md#changelog). Do not add a version heading or bump versions; that is part of a release.

## Commits

Use this first-line format:

```text
type(scope): summary
```

Use one of these types: `feat`, `fix`, `perf`, `refactor`, `test`, `docs`, `ci`, `chore`.

For a change inside one crate, the scope has exactly two parts: the crate and one broad affected area. Do not add nested module or file paths. For a change that is not inside one crate, use a single-part scope from this table, or no scope where the table says so:

| Change | First line |
| --- | --- |
| Release commit | `chore(release): prepare vX.Y.Z` |
| Dependency updates across the workspace, Nix inputs, or Actions | `chore(deps): summary` |
| GitHub workflows | `ci(workflows): summary` |
| Issue and pull request templates, funding, and other `.github` files | `chore(github): summary` |
| Repository-wide documentation | `docs: summary` |
| Tests across several crates | `test: summary` |

Examples:

```text
feat(dirule-core/transform): add kebab-case conversion
fix(dirule-fs/scan): preserve tracked ignored files
chore(dirule/deps): add clap for argument parsing
chore(deps): update dependencies
docs: clarify project setup
```

A one-line commit is enough when it explains the change. Add a body only when it adds useful context: a short paragraph, followed by bullets when listing distinct changes helps. Omit an empty or repetitive body. Stage only files that belong to that commit, and keep experiments or unrelated edits out of it.

If the latest commit is local and unpushed, and current work is a missed piece of that same change, fold it into that commit with a soft reset instead of adding a fixup commit. Do this only when the work truly belongs together; keep unrelated changes separate.

## Pull requests

- Open pull requests against `main`, including fixes for an older release. Maintainers cherry-pick fixes onto release branches.
- Keep a pull request to one coherent change. Several commits are fine when each one is a reviewable step that builds on its own.
- Fill in the [pull request template](.github/pull_request_template.md). The description summarizes the change, how it was validated, and its release impact. Keep design discussion in the linked issue.
- Pull requests are merged with rebase, so history stays linear and every commit lands on `main` as written. Write each commit message as it should appear there.

## CI and workflows

| Workflow | Runs on | Does |
| --- | --- | --- |
| `CI` (`ci.yml`) | Pull requests, pushes to `main` and release branches, manual runs | Format, check, test, and Clippy on Rust 1.88 and on stable for Linux, macOS, and Windows, plus the Nix package and install smoke tests. Documentation-only changes skip the expensive jobs. |
| `Dependency audit` (`dependency-audit.yml`) | Dependency changes, weekly | Runs `cargo deny check`. `deny.toml` sets the policy: known advisories, allowed licenses, banned and duplicate crates, and crates.io as the only source. |
| `Publish crates` (`publish-crates.yml`) | Pull requests (dry run), called by `Release` | Checks the tag, tests, and publishes missing crate versions to crates.io. |
| `Release` (`release.yml`) | Pull requests that change code, dependencies, or release settings (build only), version tags | Builds archives, installers, and checksums for every target. On a version tag it also publishes the crates, then creates the GitHub Release. |
| `Dirule path check` (`dirule-check.yml`) | Called by other repositories | Runs `dirule check` in the calling repository; see [docs/ci.md](docs/ci.md). |

A green CI run never publishes anything. Only a version tag does, as described in [docs/releasing.md](docs/releasing.md#what-the-tag-does).

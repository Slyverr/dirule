# Releasing

When Dirule gets a new version and how a release is made. Only maintainers prepare releases, push version tags, and publish. Everyone else records user-visible changes under `Unreleased` in [CHANGELOG.md](../CHANGELOG.md) and leaves versions and tags alone. The rest of the contributor workflow is in [CONTRIBUTING.md](../CONTRIBUTING.md).

## Versioning

Dirule uses one version for all five workspace crates. The crates are published together in lockstep because the `dirule` CLI depends on the others.

During `0.x`, compatibility is not guaranteed. A minor release may change CLI or configuration behavior, and the changelog says what users need to do. Dirule moves to `1.0.0` when the CLI and configuration are stable enough to support a compatibility promise. After that, SemVer applies: major for breaking changes, minor for compatible features, patch for compatible fixes.

A breaking change, before or after `1.0.0`, gets a `### Changed` entry that says exactly what users must change. When it is cheap to do, keep the old behavior working with a warning for one minor release before removing it.

### Minimum supported Rust version

The minimum supported Rust version (MSRV) is the `rust-version` in the workspace `Cargo.toml`, and the `Verify (Rust X.Y)` CI job tests it. Raising it needs a minor release and a `### Changed` entry, never a patch. Raise it only when a dependency or language feature needs it, and update `rust-version`, the MSRV job in `.github/workflows/ci.yml`, and the Rust version in [CONTRIBUTING.md](../CONTRIBUTING.md#rust-style) in the same commit.

The `dirule.toml` schema version is separate from the release version. Its bump and migration rules are in [CONTRIBUTING.md](../CONTRIBUTING.md#configuration-schema-version).

## When to release

A change does not get its own release. Changes collect under `Unreleased` and ship together, so history has one release commit per release, not one per fix.

Each change sets the lowest level the next release can have. The release uses the highest level among the changes under `Unreleased`:

| Change on `main` | Next release |
| --- | --- |
| Fix for a user-visible bug | Patch |
| Security fix, including an advisory in a dependency that ships in the published crates | Patch |
| New command, option, preset, or other user-facing capability | Minor |
| Intentional change to CLI or configuration behavior, or a config schema bump | Minor |
| Raising the minimum supported Rust version | Minor |
| Documentation, CI, tests, refactors, benchmarks, or dev-only dependencies | None needed |

There is no release calendar. Release when one of these is true and CI passes on `main`:

- A security fix is on `main`. Release it right away.
- A fix is on `main` for a regression in the latest release, data loss, or a bug that blocks normal use. Release it soon instead of waiting for more changes.
- The changes under `Unreleased` form a coherent set that is worth shipping.

Changes that need no release on their own still go out with the next release when they are user-visible, such as a documentation page users follow.

## Changelog

Every user-visible change adds one entry under `## Unreleased` in the same commit. Write it for users: what changed and what they need to do, not how it was built. Use only the headings that have entries:

- `### Added`: new capabilities.
- `### Changed`: intentional behavior changes, with any action users need to take.
- `### Improved`: better behavior, output, or performance for existing capabilities.
- `### Fixed`: bug fixes.
- `### Security`: fixes for advisories that affect users of the published crates.

## Preparing a release

A release is one commit followed by a tag at that commit. The commit is on `main`, or on a release branch for a patch to an older minor version (see [Release branches](#release-branches)).

1. Confirm the version from the table above and the entries under `Unreleased`.
2. Make the release commit, `chore(release): prepare vX.Y.Z`, with these changes:
   - The workspace version in `Cargo.toml` and every inter-crate dependency version in `crates/*/Cargo.toml`.
   - `Cargo.lock`, refreshed with `cargo check --workspace`.
   - `CHANGELOG.md`: a `## Version X.Y.Z` heading under a fresh, empty `## Unreleased` section.
   - The published-version pins users copy: the `dirule-version` default in `.github/workflows/dirule-check.yml` and the two examples in `docs/ci.md`.
3. Run the workspace checks from [CONTRIBUTING.md](../CONTRIBUTING.md#validation) and confirm the release plan with the `cargo-dist` version pinned in `dist-workspace.toml`:

   ```sh
   cargo install cargo-dist --version 0.33.0 --locked
   cargo dist plan --tag=vX.Y.Z --output-format=json
   ```

4. On Linux x86_64, smoke-test the release archive:

   ```sh
   cargo dist build --tag=vX.Y.Z --target=x86_64-unknown-linux-gnu --artifacts=local
   (cd target/distrib && sha256sum -c dirule-x86_64-unknown-linux-gnu.tar.xz.sha256)
   smoke_dir="$(mktemp -d)"
   trap 'rm -rf "$smoke_dir"' EXIT
   tar -xJf target/distrib/dirule-x86_64-unknown-linux-gnu.tar.xz -C "$smoke_dir"
   "$smoke_dir/dirule-x86_64-unknown-linux-gnu/dirule" --version
   ```

5. Open a pull request with the release commit against `main`, or the release branch. Merge it only after every check passes, including the `Release` builds for all targets.
6. Tag the merged commit and push the tag:

   ```sh
   git tag -s vX.Y.Z -m "Dirule vX.Y.Z"
   git push origin vX.Y.Z
   ```

7. Check that the `Release` run published every crate to crates.io and created the GitHub Release. If it failed, see [When a release run fails](#when-a-release-run-fails).

## What the tag does

The `vX.Y.Z` tag is the only release trigger. A branch push or a green CI run never publishes anything. Pull requests that change code, dependencies, or release settings build the release archives for all targets without publishing them, so a target that no longer builds fails there instead of after the tag. The release commit changes `Cargo.toml`, so its pull request always runs these builds.

The `Release` workflow builds the archives, installers, and checksums, then calls `Publish crates`. That workflow verifies the tag matches every workspace version and points to a commit on `main` or on the matching `release/vX.Y` branch, tests on Linux, macOS, and Windows, and publishes only crate versions that are not already on crates.io. The GitHub Release is created only after publishing succeeds, so re-running a tag never uploads a version twice. Prerelease tags such as `v0.6.0-rc.1` create a GitHub prerelease and skip crates.io.

## When a release run fails

Check what was already published before you change anything: the versions on crates.io and the repository's Releases page.

- **Nothing was published.** A build, test, or check failed before any crate was uploaded. Fix the cause in a new commit on the same branch, then move the tag to that commit: delete it with `git push origin :refs/tags/vX.Y.Z` and `git tag -d vX.Y.Z`, and tag the new commit with the same version. This is safe only because no user can have installed that version yet.
- **Some crates were published.** Never move or delete the tag. If the failure was in the workflow or a service and the code is fine, re-run the failed jobs; publishing skips the versions that are already on crates.io. If the code needs a fix, release it as the next patch version.
- **The published release is broken.** Crates.io does not allow deleting a version. Release a fixed patch version. If the broken version can lose data or is a security risk, also yank it with `cargo yank --version X.Y.Z` for each crate, so new installs skip it; existing lockfiles keep working. Yanking needs a crates.io API token, because Trusted Publishing only covers uploads.

Every target's build runner is set under `[dist.github-custom-runners]` in `dist-workspace.toml`, and the workflow reads that table on each run. If GitHub retires a runner image and a build job cannot start, change that target's runner there in a pull request; its release builds show whether the new runner works, and no workflow regeneration is needed.

## Release branches

`main` holds the work for the next release. Most of the time a fix lands on `main` and ships in the next release from `main`.

When a released version needs a fix but `main` already has changes that are not ready to ship, make the patch on a release branch:

1. Fix the problem on `main` first, so the next release includes it.
2. If `release/vX.Y` does not exist yet, create it from the latest tag of that minor version, for example `git switch -c release/v0.5 v0.5.1`, and push it.
3. Cherry-pick the fix onto `release/vX.Y` with `git cherry-pick -x`, so the commit records where it came from. Only fixes go on a release branch, never features.
4. Release from that branch as described in [Preparing a release](#preparing-a-release), with the next patch version.
5. On `main`, add the new `## Version X.Y.Z` section to `CHANGELOG.md` in a `docs: add vX.Y.Z to the changelog` commit, and remove the entries it shipped from `Unreleased`. Leave the versions on `main` unchanged.

A release branch is created only when a patch needs it, and only maintainers push to it. Pull requests with a fix target `main`, and maintainers cherry-pick the fix. Delete the branch once the next minor release ships, because only the latest release line gets fixes.

## Dependency updates

Dependabot opens grouped pull requests every week for Cargo and GitHub Actions, and every month for Nix inputs. Merge them when CI passes, or combine several into one `chore(deps): update dependencies` commit.

The `Dependency audit` workflow runs `cargo deny` on dependency changes and every week. When it fails on `main`, fix it before other work: update or replace the affected dependency, or record a reviewed exception in `deny.toml`. Then use the table above to decide whether the fix needs a patch release.

## Publishing setup

The five crates publish through crates.io Trusted Publishing, so no registry token belongs in the repository or in GitHub secrets. Each crate has a trusted publisher set to this GitHub repository, workflow `release.yml`, and environment `crates-io`. The tag workflow exchanges GitHub's OIDC identity for a short-lived token.

A new crate needs one manual first upload before a trusted publisher can be configured. From a checkout of that version, review the packages, then authenticate with a crates.io API token (`cargo login` reads it from stdin) and publish once:

```sh
cargo package --workspace --list --locked
cargo publish --workspace --dry-run --locked
cargo publish --workspace --locked
```

The generated cargo-dist workflow keeps `contents: write` only on the job that creates the GitHub Release, and the release job does not inherit repository secrets. `cargo-dist` cannot express that split itself. To regenerate `.github/workflows/release.yml`, temporarily remove `allow-dirty = ["ci"]`, run `cargo dist generate --mode ci`, restore the permission split, remove secret inheritance, restore the pull-request `paths` filter and `concurrency` block at the top of the file, then restore `allow-dirty = ["ci"]`.

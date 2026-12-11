# Agent instructions

Dirule is a Rust workspace for a local-first filesystem rules CLI. This file holds only what is specific to coding agents. Everything else has one canonical home, and these rules apply to you as written there:

- [README.md](README.md): what Dirule does and how users run it.
- [CONTRIBUTING.md](CONTRIBUTING.md): workspace boundaries, filesystem safety, validation, tests, documentation, the config schema version, commits, and pull requests.
- [docs/releasing.md](docs/releasing.md): versioning, when a change needs a release, the changelog, and publishing.
- [.github/SECURITY.md](.github/SECURITY.md): private vulnerability reports.

Read the parts that apply before you change anything. When a rule here and a linked guide seem to disagree, follow the stricter one and point out the conflict.

## Approval

The person directing you decides what changes and what becomes public. These rules hold even when a change looks small or obviously right:

- A request to review, check, audit, or discuss is a request for findings. Report them and stop. Do not edit files, create branches, commit, or push.
- Commit, push, create or delete branches, open or update pull requests, merge, comment on issues or pull requests, bump versions, or push tags only when you are asked to do that step.
- Never prepare a release, add a version heading to the changelog, push or move a tag, or create or change a release branch unless a maintainer asks for that release. [docs/releasing.md](docs/releasing.md) says who releases and how.
- When you find something outside the task, such as a bug, a failing check, or a stale document, report it instead of fixing it.

## Public text

Commit messages, pull request descriptions, and issue or pull request comments are public and permanent.

- Write commits in the format from [CONTRIBUTING.md](CONTRIBUTING.md#commits) and pull request descriptions from the template. They describe the change only.
- Never put your conversation, review notes, answers to the person you work for, or open questions in them. Those stay in your conversation.
- Do not add tool footers such as "Generated with" lines, or co-author trailers, unless the person you work for asks for them.
- Keep secrets, tokens, local paths, and private data out of commits and public text.

## Source of truth

- Follow the current instructions of the person directing you, and preserve unrelated working-tree changes, including staged and experimental work.
- Source code and tests describe what is implemented. Do not describe planned behavior as available.
- The user guides in `docs/` state the contracts users rely on, such as the configuration format, JSON output, and undo safety. Keep code, tests, and those pages in agreement, and treat a change to them as a user-visible change.
- Do not turn a CLI experiment, generated output, or an uncommitted prototype into accepted product direction or a commit without the person's direction.

## Consumer-facing skill

`skills/dirule/SKILL.md` is an installable skill for agents that use Dirule in other projects. It is not guidance for changing Dirule itself. When to review and update it is described in [CONTRIBUTING.md](CONTRIBUTING.md#documentation).

## Path checks

- Before changing paths in this repository, inspect the proposed moves with `cargo run -p dirule -- plan --format json`.
- Verify the result with `cargo run -p dirule -- check --format json`. `check` never changes files. Status `0` means the names comply, `1` means the plan contains changes or conflicts, and `2` means Dirule could not evaluate the check; treat `2` as an error, not a pass.
- Configured project rules can use language servers to propose code-reference edits with a rename. Review those edits in the plan and run the relevant project checks after applying.

## Work and validation

Inspect the affected crate and the relevant spec before changing behavior. Make the smallest coherent change, and avoid comments that repeat the code.

Run the checks from [CONTRIBUTING.md](CONTRIBUTING.md#validation) that fit the change, and report exactly which ones ran and their results. Do not claim a check passed unless you ran it.

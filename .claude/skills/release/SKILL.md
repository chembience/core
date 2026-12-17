---
name: release
description: Prepare a release branch, or start the next development cycle, with ./release; never pushes, merges, tags or publishes. Invoke as /release prepare|start <version>.
argument-hint: "[prepare|start] [version]"
disable-model-invocation: true
allowed-tools: Bash(./release check), Bash(./release prepare *), Bash(./release start *)
---
# Release

Request: `$ARGUMENTS`. Expected: `prepare <version>` or `start <version>`; ask for whatever is
missing. Versions look like `X.Y.Z` or `X.Y.Z-preN`.

Read the "Releases" section of `AGENTS.md` first; it holds the rules. `./release` does all the
mechanical work, so never edit version strings, CHANGELOG headings or the README release table
by hand.

## Preconditions

Stop and report if one fails; do not stash, discard or commit changes to get past it.

- On the development branch (`develop`) with a clean tree (`git status --short` is empty).
- `./release check` passes.
- `prepare` only:
  - `[Unreleased]` in `CHANGELOG.md` has entries.
  - The documentation drift review described in `AGENTS.md` is done. If it finds drift, propose
    the fixes; they must be committed (with a CHANGELOG entry), when the user asks, before
    preparing.
- `start` only: the previous release has been merged.

## Run

- `prepare`: confirm the release date with the user (default: today). For a stable version,
  propose the one-line `--summary` for the README table from `[Unreleased]` and confirm it.
  Then `./release prepare <version> [--summary "..."] [--date YYYY-MM-DD]`. It creates
  `release/<version>`, runs `./release check` and `./test`, and commits.
- `start`: `./release start <version>`. It commits on the current branch.

Do not pass `--no-test` or `--no-branch` unless the user asks. If the script fails, report its
output; after a failed `./test` the changes are left uncommitted for inspection.

## Report and handoff

Report the branch, the commit, and any checks `./test` reported as SKIPPED. Then stop. After
`prepare`, these steps stay with the maintainer:

1. Push `release/<version>` and open a pull request into `main`; let CI pass.
2. Merge, then publish the GitHub Release `v<version>` (marked as pre-release for `-preN`).
   Publishing pushes the Docker Hub images and mints the Zenodo DOI; neither can be undone.
3. Merge `main` back into `develop`, then run `/release start <next-version>`.

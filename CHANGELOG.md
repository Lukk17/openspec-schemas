# Changelog

All notable changes to this repo and the schemas it ships.

Entries under `## [Unreleased]` describe changes since the last tagged release. Before triggering the release
workflow, rename `## [Unreleased]` to `## [vX.Y.Z] - YYYY-MM-DD` and open a fresh `## [Unreleased]` block at the top.

## [Unreleased]

### Changed

- README: shortened the intro, added status badges and a docs map, removed em-dashes, and promoted section headings to
  `###` with horizontal-rule dividers per the project markdown standard.
- `e2e-runbooks`: the example backing stores in the schema README and in the proposal template's setup cost classes
  are named by category (databases, object stores, vector stores, caches) instead of by vendor. The lists were always
  illustrative, and the README now uses the same "backing services" phrasing that `schema.yaml`, `proposal.md` and
  `test-spec.md` already used, so a reader cannot mistake one project's stack for a requirement of the schema.
- Formatting pass across everything this repo authors, matching the one the top-level README already had: no em dash
  or en dash anywhere, no bold or italic in the schema docs, the scaffold READMEs and the templates, and plain link
  text instead of backticked link text. The generated `.agents/`, `.claude/`, `.opencode/`, `.codex/` and `.kilocode/`
  trees and the two imported `docs/` pages are left alone, because they are overwritten on the next import.

### Fixed

- `e2e-runbooks`: the `tasks-template` spec back-link and copy path both pointed one directory too high. The template
  lands in `e2e/testing/templates/`, so its `{N}-{capability}-test.md` link resolved inside `templates/` where no spec
  exists, and its `runs/<UTC-timestamp>_...` copy target resolved to `e2e/testing/templates/runs/`. Both now name the
  path from the project root. Found by diffing a consumer project's generated copies against the template behind
  them: the generated copies had been corrected by hand, the template had not.
- `e2e-runbooks`: `run.md` claimed the spec back-link depth was an intentional difference from `tasks-template.md`.
  Both files land one directory below `e2e/testing/`, so both need the same `../`. That sentence is what held the
  defect above in place, so it is corrected rather than restated.
- `e2e-runbooks`: two further paths that were wrong relative to the file holding them. The runs-directory README told
  the reader to promote records into `runs/<YYYY-MM>/` from inside `e2e/testing/runs/` itself, and the CI sketch in
  `INTEGRATION.md` named a bare `runs/` from a loop that runs at the project root.
- README: the Git row of the prerequisites table still described the install as `git clone --depth 1 + cp -r`, which
  the two-command `git fetch` plus `git checkout` rewrite replaced. It now matches the Install section below it.

## [v0.1.0] - 2026-05-28

### Added

- `e2e-runbooks` schema: artifact pipeline of **proposal → test-spec → tasks-template → run**. Each capability test
  gets an immutable spec, an immutable tasks template, and one timestamped run record per execution. Assertions are
  behaviour-only (HTTP status, response body content, persisted state in backing services), never log substrings.
- One-time scaffold step that creates the consumer project's `e2e/` directory tree on the first proposal in a
  project, and appends a `.gitignore` snippet so run records stay local while their `README.md` stays tracked.
- Dual-write of every artifact into both the OpenSpec change directory (audit trail) and the `e2e/testing/` working
  tree (the asset future runs consume).
- `Concurrency` section in proposal and test-spec templates with three fields: `Mutates:` (resources the test writes
  to, deletes from, or invalidates), `Conflicts with:` (other tests this one cannot run alongside even when
  `Mutates:` lists do not overlap), `Serial:` (literal `true` or `false`: `true` means the test must run alone).
- `INTEGRATION.md` sections explaining how the main agent schedules a sweep. It asks the user how many runners to
  spawn in parallel, then groups tests by what they touch so two specs with non-overlapping `Mutates:` lists can run
  at the same time, overlapping specs run one after the other, and `Serial: true` specs run alone.
- Companion `e2e-runner` subagent in [Lukk17/agent-standards](https://github.com/Lukk17/agent-standards) at
  `.claude/agents/e2e-runner.md` and `.opencode/agents/e2e-runner.md`, the recommended delegate for driving a
  sweep. Owns the runner contract (Start/End UTC, Duration, tokens, Verdict) and the run-record dual-write into
  `e2e/testing/runs/`.
- CI pipeline (`.github/workflows/validate.yml`) that validates every schema, round-trips a `new change` for each,
  and checks template structure (section count, Concurrency fields present) on every push and PR. Manual release
  workflow (`.github/workflows/release.yml`) that publishes a GitHub Release with notes extracted from this file.

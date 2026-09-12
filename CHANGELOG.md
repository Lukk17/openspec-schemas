# Changelog

All notable changes to this repo and the schemas it ships.

Entries under `## [Unreleased]` describe changes since the last tagged release. Before triggering the release
workflow, rename `## [Unreleased]` to `## [vX.Y.Z] - YYYY-MM-DD` and open a fresh `## [Unreleased]` block at the top.

## [Unreleased]

## [v0.2.0] - 2026-09-12

Minor bump rather than a patch. The schema bundle moved inside this repository and the install commands changed with
it, so the install printed in the current README does not work against `v0.1.0`, and the `v0.1.0` install does not
work against this tag. The artifact DAG itself is unchanged: no artifact id renamed, no `requires` reordered, no
field removed.

### Upgrading from v0.1.0

1. Re-run the install at this tag. The bundle lives at `openspec/schemas/<name>/` in this repository now, not at
   `<name>/` in the root, and the install is a `git fetch` of a tag plus a `git checkout` of that one path, not a
   full `git clone --depth 1` plus `cp -r`. Both commands are in the README Install section. The old
   `cp -r <clone>/e2e-runbooks openspec/schemas/` finds nothing at this tag, and the new
   `git checkout FETCH_HEAD -- openspec/schemas/e2e-runbooks` finds nothing at `v0.1.0`, so the two flows are not
   interchangeable in either direction.
2. Nothing moves in your own project because of that. The installed path was `openspec/schemas/<name>/` under both
   flows, so the re-run overwrites the bundle in place and `git diff --staged` shows the content change alone.
3. Move the tasks templates you already have into `e2e/testing/templates/`. A file at
   `e2e/testing/{N}-{capability}-tasks.template.md` belongs at
   `e2e/testing/templates/{N}-{capability}-tasks.template.md` now. The specs, `{N}-{capability}-test.md`, do not
   move: they stay directly under `e2e/testing/`. The scaffold will not do this for you, because it is gated on
   `e2e/README.md` being absent: a project scaffolded at `v0.1.0` skips it silently and never gets the new
   directory, so copy `templates/scaffold/templates-readme.md` to `e2e/testing/templates/README.md` by hand too.
4. Add a `Concurrency` section to the specs you already have. `test-spec.md` carries seven fixed sections now rather
   than six, and the sweep orchestrator reads `Mutates:`, `Conflicts with:` and `Serial:` from every spec before it
   spawns a runner, so a six-section spec written against `v0.1.0` gives it nothing to schedule on and no basis for
   deciding what may run alongside that test.
5. Read the retrospective note on the `v0.1.0` section below before assuming what that tag gave you. The
   `Concurrency` profile, the sweep orchestration and the companion `e2e-runner` subagent are all described there,
   and none of them is in that tag's tree. This is the first tag whose tree contains them.

### Changed

- The schema bundle moved from `<name>/` at the repository root to `openspec/schemas/<name>/`, the exact path it
  occupies in a consumer project, so installing is a path-mirrored checkout rather than a copy into a different
  place. Anybody pinned at `v0.1.0` has to re-run the install at this tag, see Upgrading above.
- Install is two commands: a `git fetch --depth 1` of a tag, then a `git checkout FETCH_HEAD --` of one directory.
  That replaces the `git clone --depth 1 --branch <tag>` plus `cp -r` plus `rm -rf` sequence and its separate
  PowerShell variant. The same two commands run on every platform, and the files land in the working tree and
  staged, so `git diff --staged` is the review step before committing.
- `e2e-runbooks`: the `tasks-template` artifact's out-of-tree copy lands in `e2e/testing/templates/` instead of flat
  alongside the specs in `e2e/testing/`. Specs, run records and the `.gitignore` policy are unchanged. `run.md` now
  names that directory as the template source when a sweep re-runs an existing test without a fresh change.
- README: shorter intro, status badges, a docs map, and section headings promoted to `###` with horizontal-rule
  dividers, per the project markdown standard.
- `e2e-runbooks`: the example backing stores in the schema README and in the proposal template's setup cost classes
  are named by category (databases, object stores, vector stores, caches) instead of by vendor. The lists were always
  illustrative, and they now use the same "backing services" phrasing that `schema.yaml`, `proposal.md` and
  `test-spec.md` already used, so a reader cannot mistake one project's stack for a requirement of the schema.
- No em dash and no en dash anywhere this repo authors, and no bold or italic in the schema docs, the scaffold READMEs
  and the artifact templates, plus plain link text instead of backticked link text. AGENTS.md and this file keep their
  bold, where the emphasis is structural in an externally governed format. The generated `.agents/`, `.claude/`,
  `.opencode/`, `.codex/` and `.kilocode/` trees and the two imported `docs/` pages are left alone, because the next
  import overwrites them.

### Added

- `e2e-runbooks`: a `templates/scaffold/templates-readme.md`, so every scaffolded directory is self-describing. That
  takes the one-time scaffold from seven steps to eight. `INTEGRATION.md` states the dual-write as a mapping table
  plus a directory tree instead of a diagram.
- Kilo Code configuration for contributors working in this repository: `.kilocode/kilo.jsonc`, an `mcp.json`, a
  preflight rule carrying the AGENTS.md delegation gate (Kilo has no event-hook mechanism, so the gate ships as a
  rule that loads into context on every task), and four `opsx` workflow files. This installs nothing into a consumer
  project and changes no schema.

### Fixed

- `e2e-runbooks`: four paths resolved relative to the wrong directory, so an agent following them linked to a spec
  that is not there and wrote run records into a directory nothing creates. The `tasks-template` spec back-link and
  its `runs/<UTC-timestamp>_...` copy target (that template lands in `e2e/testing/templates/`), the promotion path in
  the runs-directory README, and the bare `runs/` in the `INTEGRATION.md` CI sketch all name the path from the project
  root now. A project that installed an earlier tag picks the correction up by re-running the two-command install at
  the new tag.
- `e2e-runbooks`: `run.md` no longer claims the spec back-link depth is an intentional difference from
  `tasks-template.md`. Both files land one directory below `e2e/testing/`, so both carry the same `../`.
- README: the Git row of the prerequisites table still described the install as `git clone --depth 1` plus `cp -r`,
  which the two-command `git fetch` plus `git checkout` rewrite replaced. It now matches the Install section below it.

## [v0.1.0] - 2026-05-28

**Retrospective note, added when v0.2.0 was cut.** This file did not exist at the `v0.1.0` tag. It was first written
days after that tag, so this section was reconstructed after the fact and it credits `v0.1.0` with work that landed
after it. The tag points at commit `c98cec4`, and four things described below are absent from its tree: the
`Concurrency` section in the proposal and test-spec templates (`test-spec.md` had six sections there, not seven), the
`Sweep orchestration` and `Concurrency analysis` sections of `INTEGRATION.md`, the companion `e2e-runner` subagent,
and the release workflow's CHANGELOG-sourced notes (the `v0.1.0` workflow could not source notes from this file,
because this file was not there). The CI template-structure check is in the same position: `validate.yml` existed at
that tag with the round-trip step, and its section-count and Concurrency-field checks came later. `v0.2.0` is the
first tag whose tree holds all of it. The entries stay here rather than moving into `v0.2.0`, because they describe
one design that was finished in May, and restating them under `v0.2.0` would claim they were designed in this cycle.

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

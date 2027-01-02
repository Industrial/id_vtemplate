# Changelog

## Unreleased

Every test is an id_vbdd scenario, and the template carries the gates for it:

- `spec/unit/{cli,app,live}.vlt`: each module's scenarios (having / when / then), compiled
  inside the module by `id_vbdd::module!`; `spec/e2e/cli.vlt` runs the binary
  (`tests/e2e.rs`). No `test` blocks are left; `tests/suite.rs` and `tests/vlt/` are gone.
- Every public item has a doc comment (`#![warn(missing_docs)]`).
- devenv: `voltaic` (3.1.0) and `vbdd` from flake inputs; scripts `bdd`, `lint`, `docs`;
  hooks `vlt-fmt`, `vbdd-lint`, `bdd-fast`. id_vcov moves to v0.2.0.
- CI: jobs `bdd` and `lint`; the `main` ruleset requires all seven jobs, and
  `bin/onboard --check` compares a repository's live ruleset with it.
- `bin/same-codegen`: src's generated Rust, test code left out, compared with a base commit.
- `docs/` (index `docs/README.md`), and README.md/AGENTS.md sections with fill markers
  for a new tool to write (`devenv shell -- docs` lists those left).

## 0.2.4

### Fixes and other changes

- chore(deps): bump 6 dependencies to their latest releases (#15) (c0a6521)

## 0.2.3

### Fixes and other changes

- chore(deps): bump 6 dependencies to their latest releases (#12) (b20caa0)

## 0.2.2

### Fixes and other changes

- chore(deps): bump 4 dependencies to their latest releases (#9) (73f163f)

## 0.2.1

### Fixes and other changes

- chore(deps): bump 3 dependencies to their latest releases (#6) (c74c5a1)

## 0.2.0

### Features

- feat: the gates are moon tasks, cached across worktrees; MIGRATING step 5 (#3) (6a3b13b)
- feat: the template carries BDD: scenarios, docs skeleton, hooks, CI bdd+lint, ruleset (#1) (837321a)

### Fixes and other changes

- docs: MIGRATING.md, the recipe from the id_voomkiller pilot (#2) (446213e)

## 0.1.0

The id_v* repository template: `vtemplate [NAME]` greets, on the shape every
id_v* tool keeps (pure cli, capabilities, program, live edge), with its flake,
devenv, CI, coverage gate at 95%, release workflow, `bin/onboard` and `bin/rename`.

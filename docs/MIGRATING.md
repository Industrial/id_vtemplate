# Migrating an existing id_v* repository to scenarios

This guide takes an existing repository that has Voltaic `test` blocks to the state where every
test is an id_vbdd scenario, every public item is documented, scenarios gate coverage, and `main`
requires all seven checks. It is written from the pilot, Industrial/id_voomkiller (821 lines of
`.vlt`, 51 test blocks in `src/`, 5 in `tests/vlt/`, already at 100% coverage), and from what
actually happened there on 2026-12-31: [#26](https://github.com/Industrial/id_voomkiller/pull/26)
(fmt), [#27](https://github.com/Industrial/id_voomkiller/pull/27) (docs) and
[#29](https://github.com/Industrial/id_voomkiller/pull/29) (scenarios).

Tool versions: id_vbdd 0.4.1 (`vbdd convert`, `lint`, `mutants`; the unit layer; on id_effect
0.13), id_vcov 0.2.0, Voltaic `=3.1.0`, and this template's main.

**The unit-layer API is frozen for the 0.4.x line.** The mission planned 0.3.x, but the layer was
released as 0.4.0. Frozen: `having`, `when`, `when_try`, `then`, `scenario`, `outline`,
`outline_named`, `rule`, `feature`, `raw`, the checks (`eq`, `ne`, `is_true`, `is_false`, `ok`,
`err`, `err_has`, `some`, `none`, `contains`, `lacks`, `len`, `matches`, `all`, `fail`), `check`,
and `id_vbdd::module!(pub m)` / `module!(pub m, world = X)`. A 0.4.x release may add to these. It
does not rename or remove any of them, so specs written against 0.4.0 keep compiling.

## The order

```mermaid
stateDiagram-v2
  [*] --> baseline: R-AC1, before any change
  baseline --> fmt: PR 1 (style), proven with voltaic hash --normalised
  fmt --> docs: PR 2, bin/same-codegen empty
  docs --> bdd: PR 3, bin/same-codegen empty
  bdd --> moon: PR 4, the gates as cached moon tasks
  moon --> seam: only if 95% needs a capability seam
  moon --> ruleset: once main passes all seven
  seam --> ruleset
  ruleset --> [*]: equilibrium doctor
```

Each step is one PR, and each PR merges before the next one is pushed. The merges are squash
merges, so rebase the next branch with
`git rebase --onto origin/main <last commit of the merged branch>`. Work on the next step locally
while CI runs on the last one.

## 0. Setup

```sh
export GH_TOKEN=$(gh auth token --user Industrial)
cd /data/Code/rust && gh repo clone Industrial/id_vfoo && cd id_vfoo
mkdir -p $HOME/.dotfiles/.tmp/bdd/id_vfoo   # baseline and logs live here, not in the repo
```

The repository's own devenv has no `vbdd` until the bdd PR, and it may have no `voltaic` either.
Use the template's tools in the meantime: `cd ../id_vtemplate && devenv shell -- which vbdd
voltaic id_vcov` prints their store paths. Put those on PATH in a small `env.sh`.

Every cargo or nix command goes through the build slot:
`bash $HOME/.dotfiles/.tmp/vtools/build-slot.sh devenv shell -- <cmd>`. This guide writes that as
`build-slot.sh`.

## 1. Baseline (R-AC1), before anything else

```sh
git rev-parse HEAD > $HOME/.dotfiles/.tmp/bdd/id_vfoo/baseline.rev
mkdir -p target
build-slot.sh devenv shell -- coverage
devenv shell -- id_vcov check --lcov target/cov.lcov --format json > $HOME/.dotfiles/.tmp/bdd/id_vfoo/baseline.json
```

id_vcov 0.2.0 spells the flag `--format json`. It refuses `--json` with "--json needs a value".
Copy `target/cov.lcov` next to the JSON as well.

The baseline names `.vlt` lines by number, and the docs PR moves them: each new `-- |` line
shifts every line below it. Remap the baseline onto the current sources before you run
`id_vcov check --baseline`:

```sh
python3 $HOME/.dotfiles/.tmp/bdd/id_voomkiller/scripts/remap.py . "$(cat baseline.rev)" baseline.json baseline-remapped.json
id_vcov check --lcov target/cov.lcov --baseline baseline-remapped.json
```

`remap.py` diffs each file from old to new (difflib) and moves every line number along with its
text. A line in a removed test block maps to nothing. That is correct, because test code was
never counted. The script prints how many covered lines moved in each file, so a reader can check
the mapping.

## 2. PR 1: `voltaic fmt` on src, alone

```sh
git checkout -b style/voltaic-fmt origin/main
voltaic hash --normalised src/*.vlt > hash-before.txt
voltaic fmt src/*.vlt                      # src only: specs are exempt
voltaic hash --normalised src/*.vlt > hash-after.txt
diff hash-before.txt hash-after.txt        # must be empty: the owner's proof for a fmt commit
cp ../id_vtemplate/bin/same-codegen bin/   # in its own commit: chore: bin/same-codegen from id_vtemplate
bin/same-codegen origin/main               # empty on voomkiller; it may differ elsewhere
build-slot.sh devenv shell -- check
```

On id_voomkiller, fmt changed four files (import order, and `$` before a last argument). Both
proofs came back empty.

same-codegen can show differences after a fmt run. On id_vbdd it did: some brackets changed, and
guard clauses were generated as `match`. For a fmt-only commit, the hash proof is the one that
counts. Put both proofs in the PR body.

fmt gets its own PR so that same-codegen stays empty against main for the next two PRs.

## 3. PR 2: docs (same-codegen empty)

1. Put `-- |` on every pub item, and also on every pub field, variant and trait method. The gate
   is the generated code's `missing_docs` lint. A doc that runs over several lines has `-- |` on
   every line. A variant's doc goes above that variant. The first variant's doc goes above its
   `=`:

   ```voltaic
   -- | What one check did.
   pub data Tick
     -- | Under the threshold: nothing done.
     = Idle
     -- | Past the threshold, and this process was killed.
     | Killed Reading ProcessInfo
   ```

   A plain `--` note that is not documentation goes above the doc block, separated from it by a
   blank line.

   Module header comments stay `--`, because an inner doc in an `include!`d file does not
   compile. The module's doc is its `///` line in `src/lib.rs`.
2. In `src/lib.rs`, add `#![warn(missing_docs)]` and a `///` line on each `pub mod`.
3. `vbdd lint --docs src` lists the pub items and fields that are still undocumented. It does not
   report variants or trait methods. Only rustc reports those, so run clippy.
4. Write the README sections:
   - **Install**
   - **Usage**: whichever of CLI, MCP tools and Library exist, with every flag of `--help` and the
     exit codes.
   - **Configuration**
   - **Examples**

   Rewrite AGENTS.md for this repository: what it is for and must never do, layout, commands,
   rules, gotchas, releases. Add `docs/` (an index and design.md) when there are several
   subsystems.
5. Leave CHANGELOG.md alone: no hand-written entry and no `## Unreleased`. equilibrium's release
   PR writes the section from the conventional commits. It inserts that section *below* an
   `Unreleased` heading, so a hand-written `Unreleased` heading would sit above every release
   forever.

Gate: `bin/same-codegen origin/main` empty, `voltaic fmt --check src/*.vlt`, then `check`.

On id_voomkiller, one script made all the doc comments, as exact text replacements that each had
to match once. It took the findings from 95 to 0.

## 4. PR 3: scenarios (same-codegen empty)

### 4a. Template sync

| File | Change |
|------|--------|
| `Cargo.toml` | `id_vbdd = { version = "=0.4.1", default-features = false }` in deps, the same with `features = ["unit"]` in dev-deps; `"spec/**"` in `include`; `[[test]] name = "e2e" path = "tests/e2e.rs" harness = false` when there is a binary |
| `build.rs` | the template's, which compiles `src`, `spec/unit` and `spec/e2e` |
| `src/lib.rs` | `id_vbdd::module! { /// doc ... pub m }` for each tested module (`vbdd convert` writes these), plus the template's `#![allow(clippy::…)]` list, because specs trip `redundant_closure` and similar lints |
| `tests/e2e.rs`, `spec/e2e/cli.vlt` | from the template, with the binary name replaced; remove the old `tests/suite.rs` and `tests/vlt/` |
| `devenv.nix` | the template's `pinned` helper; `id_vbdd`, `voltaic`, `jq` and `git`; the scripts `bdd`, `lint`, `docs` and `coverage` (with `cov.txt`); the hooks `vlt-fmt`, `vbdd-lint` and `bdd-fast`. Keep the repository's own wording, such as its VM test. Once the docs are written, `lint` runs `vbdd lint --docs .` over the whole tree, not only `src` |
| `flake.nix`, `flake.lock` | the inputs `id_vbdd` (at a tag) and `voltaic` (`v3.1.0`), then `nix flake lock` |
| `nix/package.nix` | add `../spec` to the fileset, or the Nix build cannot compile the specs; add `../README.md` too when a scenario reads it (the pilot's `e2e/help/readme` failed only in `check-nix` until it was there) |
| `.github/workflows/ci.yml` | the `bdd` and `lint` jobs and the coverage summary step. Push it over the **ssh** remote, because the token has no workflow scope |
| `.github/rulesets/main.json`, `bin/onboard` | copied from the template |

The id_vbdd version must sit on the same id_effect line as the repository, because types do not
unify across id_effect versions. The owner decided on 2026-12-31 that every repository is on
id_effect 0.13. id_vbdd v0.4.0 depended on 0.14; v0.4.1 is on 0.13, so pin v0.4.1 or later, and
move a repository that has drifted to 0.14 back to 0.13. Never bump a repository to 0.14 to fit
id_vbdd.

### 4b. `vbdd convert`

```sh
vbdd convert src/*.vlt        # every test block goes to spec/unit/<m>.vlt as `raw`; module!(m) in lib.rs
```

convert also moves the `@cfg test` helpers and imports out of src, so src is left with no test
code. That is what keeps same-codegen empty.

Its output is a starting point, not a spec that compiles. On voomkiller it did not import the
traits whose methods the tests call (`MemoryProbe`, `ProcessTable`, `Killer`, `Journal`), which
gave E0599, and it left unused imports. Either fix those, or do what the pilot did: go straight to
the structured rewrite, so the raw scenarios never run.

### 4c. Raw → structured

Each module gets a world `W` with `@derive Debug Clone Default` and a `-- |` doc on every field.
Every field needs a `Default`. If a domain type has none (voomkiller's `Reading`), hold it as its
parts (`used`, `total`) or in an `Option`.

| Old test | Scenario |
|----------|----------|
| setup lines (`f = fakes …`, a fixture value) | `having "…" (\w -> W { field = …, ...w })` |
| the call under test | `when "…" step`: one named step function `W -> W` for each kind of call (`parsed`, `checked`, `journalled`), so every scenario reads the same way |
| `assert! a == b`, `assert_eq!` | `then "…" (\w -> eq actual expected)`; several asserts become `all ([…])` |
| `assert! x.is_err ()`, `matches!` | `err_has (&r) "text"`, `none`, `is_true (matches!(…))` |
| N asserts of one function over different inputs | one `outline` over typed rows: `outline "units" "…" ([(0, "0 B"), (1024, "1.0 KiB")]) (\row -> [having … (move \w -> …row.0…), when …, then … (move \w -> eq … row.1)])` |
| an effect run with `run_test` and `assert_exit_success` | the `when` runs the effect and stores its result as a value (`Result Tick DaemonError`, through a `settled` helper over `Exit`), with what the recording fakes saw (`killed`, `lines`), so a `then` reads plain fields |
| a test-only helper in src (`@cfg test`) | a private function in the spec |
| an integration test of the binary | a scenario in `spec/e2e/cli.vlt`, whose `runs` step spawns `CARGO_BIN_EXE_<bin>` |

On voomkiller, 56 test blocks became 90 scenarios, counting each outline row (88 at the first
green run, plus two rows added for mutants):

| Module | Tests | Scenarios |
|--------|-------|-----------|
| policy | 25 | 41 |
| cli | 3 | 11 |
| ports | 1 | 2 |
| daemon | 10 | 10 |
| live | 12 | 12 |
| binary | 5 | 11 (including the README check) |

The `--help` ↔ README check (R-AC7) is one e2e scenario:

1. Read `concat!(env!("CARGO_MANIFEST_DIR"), "/README.md")` and run `--help`.
2. Collect every word of the usage that starts with `-`, plus the subcommands, with punctuation
   trimmed.
3. Check `eq (missing …) (Vec::new ())`. Also check a lower bound on how many words it found, so
   an empty usage cannot pass.

### 4d. Voltaic 3.1.0 traps hit while writing specs

- Call a nullary function with `()`: `past ()`, not `past`. This holds inside a constructor too:
  `Tick::Killed (past ()) (…)`.
- A record spread of a call needs brackets: `W { processes = crowd (), ...(reading w 0 0) }`.
- A method after a closure argument attaches to the closure (VLT0115). Either name the closure's
  work as a function (`.map bare`) or bracket the call.
- Matching on a field behind `&W` moves out of it (E0507). Bind `run = w.run.clone ()` first.
- Step lambdas need no type annotation, because `module!` gives `having`, `when` and `then` typed
  to `W`. A step that uses an outline row needs `move \w -> … row.0 …`.
- The e2e spec can `import <crate>::cli::USAGE`, because tests/e2e.rs is an integration test of
  the library.

### 4e. Gates, locally, before any push

```sh
voltaic fmt --check src/*.vlt && vbdd lint . && vbdd lint --docs .
bin/same-codegen origin/main                          # empty: R-AC4
build-slot.sh devenv shell -- check                   # clippy -D warnings, every scenario, package
build-slot.sh devenv shell -- coverage
id_vcov check --lcov target/cov.lcov --baseline baseline-remapped.json   # R-AC3
id_vcov check --lcov target/cov.lcov --format json > target/cov.json
build-slot.sh devenv shell -- vbdd mutants \
  --run 'cargo test --locked -q --no-run 2>&1 && timeout 90 cargo test --locked -q 2>&1' \
  --cov target/cov.json --sample 20 --seed <PR number>                  # R-AC5
build-slot.sh devenv shell -- check-nix               # the Nix build runs the specs too
```

`vbdd mutants` edits `src/` in place and restores it at the end:

- Do not touch the tree while it runs.
- **Give each run a timeout** (`timeout 90` after a separate `--no-run` build). A mutant can
  make a scenario run forever: on voomkiller, `total == 0` flipped to `!=` turned
  `daemon/schedule/stops` into a daemon that never fails, repeating on virtual time without end.
  The pilot's first two runs hung on that mutant until they were terminated. A run that times
  out fails, which counts the mutant as killed.
- If a run is killed, run `git checkout src/`: the pilot's killed runs left that mutant in
  policy.vlt.
- Start the run as its own unit (`systemd-run --user --unit=… --collect …`), not as a tool's
  background job. With the timeout, 20 mutants took about 5 minutes on voomkiller.

The pilot's first draw (seed 28) killed 15 of 18 compiled mutants. Two outline rows (exactly
1 MiB and 1 GiB) killed two of the survivors, which made it 17 of 18 (94.4%). The last one,
`refresh_processes_specifics … true -> false` (keep dead processes), is equivalent: `listed`
drops every pid that /proc can no longer name an owner for, so a dead process never reaches the
victim list. That reason goes in the PR body. One mutant (`Send + 'static` → `-`) did not
compile, and it is not counted. voomkiller has only 19 mutation candidates, so `--sample 20`
draws all of them whatever the seed: the PR's own seed (29) gave the same 17 of 18.

Raise `coverage.toml` to what the scenarios reach, rounded down. Never lower it.

### 4f. Commits and hooks

The hooks run on every commit, and prek stashes unstaged changes while they run. **Each commit
must therefore build on its own.** The pilot used four commits:

1. `test: every test is an id_vbdd scenario` (the sync, the specs and src together)
2. `ci: bdd and lint jobs; the main ruleset …`
3. `docs: scenarios …`
4. `ci: coverage gate …`

Commit inside `devenv shell` with `VBDD_HOOK_WRAP="bash $HOME/.dotfiles/.tmp/vtools/build-slot.sh"`,
so that `bdd-fast` takes a build slot.

The negative control (R-AC9) is done once per repository:

1. Stage a `test "x"` block in a src file and commit.
2. `vbdd-lint` must fail the commit (`src/cli.vlt:32: test-block: test "x"`).
3. Unstage the file and restore it.

**Shared target dirs:** after build.rs changed, cargo kept running the *old* build script in both
build slots, even after `touch build.rs`. The error was `couldn't find file
…/out/spec/unit/policy.rs`, and the build output still named `tests/vlt`. Running
`cargo clean -p <crate>` inside the slot fixed it. The same thing happened in the hook's slot on
the first commit.

## 5. PR 4: moon, the gates cached across worktrees

The gates become [moon](https://moonrepo.dev) tasks, and moon shares its cache between every
git worktree of a checkout. A gate whose inputs have not changed since a run anywhere on the
machine (the main checkout, another agent's worktree) is replayed, output included, instead of
run again. A fresh worktree then no longer starts cold. A repository migrated before this step
existed gets it as a PR of its own.

| File | Change |
|------|--------|
| `.moon/workspace.yml` | copied from the template as it is: the one project `repo`, the hasher's ignore patterns, `casOutputsCache` and `unstable_sharedWorktreeCache` |
| `moon.yml` | copied from the template. Then make each task's `script` the repository's own devenv script body, word for word (voomkiller's `lint` runs `vbdd lint --docs .` where the template runs `--docs src`). A script that reads a file outside the `sources`, `tree` and `toolchain` groups, such as a fixture or a NixOS test under `nix/`, needs that file in its `inputs`. A gate that reads the network or the host gets `options: { cache: false }` |
| `devenv.nix` | the template's `moon` derivation, `moon` in `packages`, and `MOON_BASE = "HEAD"` in `env`. Each gate script becomes `exec moon run repo:<gate>`; `bdd` keeps `if [ $# -gt 0 ]; then export VBDD_SCENARIO="$1"; fi`, and `$VBDD_SCENARIO` is an input of the task, so each glob is cached on its own. The `bdd-fast` hook runs `${moon}/bin/moon run repo:test` in place of `cargo test --lib -q` |
| `.gitignore` | `.moon/cache/` |
| `AGENTS.md`, `README.md` | the template's moon paragraph under the commands, and the `moon.yml` row in the layout table |

CI, the job names and the ruleset do not change: the jobs still run `devenv shell -- <gate>`,
which now runs the gate through moon. A runner starts with an empty cache, so CI runs every
gate in full, as before.

moon's input globs do not consult `.gitignore`. A `**/*` input hashed `target/`, `.devenv/` and
moon's own logs on the pilot, so two checkouts never shared a hash. Name inputs by directory,
as the template's groups do, and keep the workspace's `ignorePatterns` (with their leading
`**/`: `target/**` alone matched nothing).

Prove the cache across two worktrees before the push. A worktree of the real checkout would
rewrite the shared `.git/hooks` when devenv starts in it, so use a throwaway clone and a
worktree of that:

```sh
git clone -q --branch <branch> . ../id_vfoo-probe
git -C ../id_vfoo-probe worktree add -q --detach ../id_vfoo-probe-b HEAD
for w in ../id_vfoo-probe ../id_vfoo-probe-b; do
  (cd $w && for g in check bdd lint coverage 'moon run repo:test' check-nix; do
    build-slot.sh devenv shell -- $g 2>&1 | grep -E 'Tasks:|cached'; done)
done
rm -rf ../id_vfoo-probe ../id_vfoo-probe-b
```

In the second worktree every gate must say `Tasks: 1 completed (1 cached)`. When one does not,
`moon hash <left> <right>` (the hashes are in `.moon/cache/states/repo/<gate>/lastRun.json` of
each worktree) names the input that differs.

Without `MOON_BASE`, every CI job failed on the pilot's first push: in CI moon looks up the
changed files against `GITHUB_BASE_REF`, and `git diff main HEAD` fails on the shallow clone
`actions/checkout` makes (`fatal: ambiguous argument 'main'`). Reproduce it locally with a
`git clone --depth 1 --branch <branch> file://$PWD` and `CI=true GITHUB_ACTIONS=true
GITHUB_EVENT_NAME=pull_request GITHUB_BASE_REF=main GITHUB_SHA=$(git rev-parse HEAD)` in front of
`devenv shell -- lint`. A gate requested by name runs whatever changed, so comparing HEAD with
itself costs nothing.
moon reports a failing script by its first word (`Process set failed`), so read the gate's own
output above that line. `moon run repo:<gate> --force` re-runs a gate whatever the cache
holds.

On voomkiller ([#31](https://github.com/Industrial/id_voomkiller/pull/31)), moon's own task
times were, cold in the clone and then in its second worktree: `check` 31.0 s and 37 ms, `bdd`
4.5 s and 23 ms, `coverage` 19.3 s and 16 ms (`target/cov.txt` restored), `test` 2.9 s and
16 ms, `lint` 42 ms and 21 ms, `check-nix` 3.1 s (warm store) and 13 ms. The first attempt used
`**/*.{vlt,rs,md}` for `lint` and `**/*` for `check-nix`; neither ever hit in the second
worktree, for the `.gitignore` reason above.

## 6. Seam (only if 95% needs it)

voomkiller did not need a seam: it was at 100% before and after. For a repository that does:

- A line that no scenario can reach without the real world gets a capability in `ports.vlt`, with
  a live and an in-memory implementation. It never gets an exclusion.
- The seam PR is the only PR allowed to change non-test codegen. Its body explains the behaviour
  diff line by line.
- Live-critical tools also record an id_vledger replay verdict.

## 7. Ruleset and doctor (R-AC8, R-AC10)

Do this only once `main` passes all seven checks, that is, once the bdd PR has merged with `bdd`
and `lint` green:

```sh
bin/onboard Industrial/id_vfoo           # settings, topic, the main ruleset (7 checks)
bin/onboard --check Industrial/id_vfoo
gh api repos/Industrial/id_vfoo/rulesets/<id> --jq '.rules[]|select(.type=="required_status_checks")'
equilibrium doctor Industrial/id_vfoo
```

With a user token, doctor reports its `app` line as a warning ("the token is not an app
installation's"). That check needs equilibrium's own app token, which agents cannot read. Every
other line must be `ok`.

On voomkiller, `bin/onboard` updated the existing `main` ruleset in place (30121803) from five
required checks to seven, and `--check` agreed with the file. The first doctor run, minutes
after the merge, failed `version: Cargo.toml 0.1.7, newest tag v0.1.6`: equilibrium's release PR
had merged, but its tag was not pushed yet. Five minutes later every line was `ok` except the
`app` warning. If you see that version failure, wait for the tag and run doctor again before
calling it a failure.

## The brief for a wave agent

> You migrate Industrial/<repo> to scenarios. Read id_vtemplate's docs/MIGRATING.md and follow it
> step by step; the repo leaf standard (R-AC1..R-AC10) is the AC. Clone into
> /data/Code/rust/<repo>, and keep the baseline and logs in $HOME/.dotfiles/.tmp/bdd/<repo>/.
> Capture the baseline before any change. Then open four PRs in order, each merged before the
> next is pushed:
>
> 1. `voltaic fmt` on src, with the `voltaic hash --normalised` proof and bin/same-codegen.
> 2. Docs: `-- |` on every pub item, field, variant and trait method, `#![warn(missing_docs)]`,
>    the README sections, AGENTS.md and docs/. same-codegen must be empty.
> 3. The template sync, `vbdd convert`, the structured rewrite (having/when/then, outlines for
>    repeated tests) and the README `--help` scenario. Coverage must be ≥ 95 with the remapped
>    baseline met. `vbdd mutants --sample 20 --seed <PR#>` must kill ≥ 90%; list each survivor
>    with "equivalent because …" or kill it. same-codegen must be empty.
> 4. moon: `.moon/workspace.yml` and `moon.yml` from the template, the devenv scripts and the
>    bdd-fast hook through `moon run repo:<gate>`, the commands unchanged. Every gate must report
>    `(1 cached)` in a second worktree of a throwaway clone.
>
> Only after that, run `bin/onboard Industrial/<repo>` and `equilibrium doctor`. Run every
> cargo/nix command through build-slot.sh. Use the Industrial GH_TOKEN only, and push workflow
> files over ssh. No root, no host switch, no tags or releases. Work locally first: CI confirms,
> it is not the test loop. Record each gate with `maestro evidence record`. Report the PR links,
> CI, coverage against the baseline, same-codegen for each PR (and the hash proof), the mutants
> score, the moon cache proof (each gate's time cold and in the second worktree), and the
> ruleset and doctor output.

## Time, measured on the pilot

Agent wall clock on drakkar with warm shared targets, CI not counted:

| Step | Time | Per test |
|------|------|----------|
| clone, read, baseline coverage | 1 min | |
| fmt PR (fmt, hash proof, same-codegen, check) | 2 min | |
| docs PR (95 doc findings, README, AGENTS, docs/) | 4 min | |
| template sync + convert | 4 min | |
| structured rewrite of 56 tests into 88 scenarios, to first green | 3 min | ≈ 3.4 s |
| gates and fixes (clippy allows, stale build script), commits | 4 min | |
| the whole bdd step (sync to committed) | ≈ 11 min | ≈ 12 s |
| `vbdd mutants`, 20 mutants, full `cargo test`, with the timeout | ≈ 5 min per run (3 runs: two hung, one more after the new rows) | |
| from clone to the bdd branch ready to push | ≈ 60 min | ≈ 1 min |
| moon PR (files from the template, the two-worktree proof) | ≈ 10 min | |

The mission estimated about 1 agent-hour per 10–15 tests. That is pessimistic for a repository
that already has fakes behind capabilities and full coverage. The pilot spent seconds per test,
and fixed costs dominated: the PRs, the CI round trips (about 10 minutes each, NixOS VM test
included) and the ruleset.

A repository without capability seams, or far below 95%, will not look like this. Budget its
coverage top-up and seam work separately.

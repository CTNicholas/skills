# Phase 3: Implement (after the yes)

Work in checkpoints and run the relevant gates after each one. Each step wires
its own commands into `check` as it's built, so `check` is green at every
commit.

## 3.0 Branch, gates and formatting

- **Branch**: create `agent-friendly` from the current HEAD, in a new worktree
  if the working tree has uncommitted changes.
- **Plan file**: commit the approved plan as `AGENT_FRIENDLY_PLAN.md`. Add what
  later steps need from the audit (hotspots, hazards, the safety-net list,
  today's test counts, and today's locality with the exact `cochange.py`
  command), then a checkbox for each step from 3.0 to 3.11 and each feature.
  Tick a box in the commit that finishes it, and note any call you make without
  asking and any temporary worktree you create. This is how the run survives a
  summary; Phase 4 deletes it.
- **Commands**: name and invoke them the way the repo's task runner expects;
  `toolchains.md` has an invocation table per runner. Wire `typecheck`,
  `format-check`, `lint` and the existing tests into `check` now, and add `fix`
  as its own command. `lint` uses the current config for now; if the repo has no
  linter, it joins in 3.3. The rest join `check` in the step that builds them
  (table below).
- **Formatter**: if there's none, add the default one. If `format-check` fails
  on the current tree, reformat everything once, in its own commit, so the
  reformat doesn't bury real changes in review.
- **Agent worktrees**: Claude Code puts its worktrees inside the repo, in
  `.claude/worktrees/`. Ignore that folder in git, the linter, the formatter,
  the test runner and the checker. Otherwise one agent's unfinished work fails
  another agent's `check`.
- **Format on edit**: unless agent edits are already formatted automatically,
  add the `format-changed` script (`checks-and-scripts.md` §4) and register it
  as a post-edit hook for each agent tool in use (`toolchains.md`,
  "Format-on-edit hooks"). Test each hook with a misformatted file. Tools with
  no post-edit hook rely on `fix` and on `format-check` in `check` and CI.
- **AGENTS.md rules**: write the rules half now (layout, dependency rules,
  anatomy, conventions, verification; `contract.md` §2–3). Write anything
  inventory-like later. Handle any `CLAUDE.md` as `contract.md` §1 says, because
  it can hide AGENTS.md from Claude Code.

The full set of roles:

| Role            | Does                                                                                               | Added in           |
| --------------- | -------------------------------------------------------------------------------------------------- | ------------------ |
| `typecheck`     | types or compilation across the whole project                                                      | 3.0                |
| `format-check`  | the formatter in check mode                                                                        | 3.0                |
| `fix`           | linter autofix, then the feature map's table (from 3.4), then formatter write                      | 3.0                |
| `lint`          | the linter, with warnings failing                                                                  | 3.0, strict in 3.3 |
| `dev-local`     | runs the app with its local services, no secrets (if it runs as a process)                         | 3.1                |
| `test-baseline` | unit and integration tests, and no fewer of them than on the base commit                           | 3.2                |
| `e2e`           | end-to-end flows against keyless local services                                                    | 3.2                |
| `check-all`     | `check` + `e2e`                                                                                    | 3.2                |
| `structure`     | the boundary checker, with `graph` and `owner` modes                                               | 3.4                |
| `check-feature` | `check`, scoped to one feature or path; takes seconds                                              | 3.4                |
| `new-<kind>`    | the scaffolder                                                                                     | 3.7                |
| `check`         | `typecheck`, `lint`, `format-check`, `structure` and `test-baseline`, cheapest first, failing fast | grows each step    |

## 3.1 Keyless local runs

- For each external service, wire its local dev server, emulator, container or
  mock (`toolchains.md`, "Keyless local backends"). `dev-local` starts them with
  the app; `e2e` and integration tests run against them. No keys anywhere.
- Make local runs **parallel-safe**:
  - take ports from env, with a free-port fallback
  - give each worktree its own local database or emulator state, and its own
    temp and build directories (frameworks that lock a build directory need a
    separate one per server)
  - put these directories in the ignore files
- For services with no local option, tests that need them skip locally with a
  conditional skip and a message naming the service, and AGENTS.md lists them as
  cloud-only with the exact command to run them with real keys.
- If a local option exists but its runtime (Docker, a CLI) isn't available on
  this machine, wire it anyway, mark the affected runs as unverified, and say so
  in the final report.
- Verify with `curl` or a smoke test.

## 3.2 Tests first

Before any file moves:

- **Runners**: install the default for each empty role (unit, component, e2e).
  Use what's already there otherwise.
- **Pin today's behaviour**, following the safety-net list from Phase 1:
  - e2e, API or CLI-level tests for each feature's main flows. They go through
    the UI, HTTP or command line, so they don't depend on file paths and stay
    unchanged through the move. They're the main safety net.
  - unit tests for every module headed for core or building blocks, and for pure
    logic the move touches (models, parsers, helpers).
  - test what the code does today, including bugs; list bugs as follow-ups
    rather than fixing them now.
- Put the new tests where the current layout keeps tests (or a top-level
  `tests/` if there are none). They move into feature folders in 3.5.
- Run everything until it's green and stable (run e2e twice to catch flakes).
  Wire `test-baseline`, `e2e` and `check-all` (`checks-and-scripts.md` §3), then
  commit. Record that commit's hash in the plan file, in a small commit of its
  own, as the migration's test base: from here on,
  `test-baseline --base <commit>` must pass, so the count can only go up.

## 3.3 Linter and suppressions

Now that tests protect behaviour:

- Switch to the strict config (the framework's preset, warnings failing), and
  triage every finding:
  - fix it properly where you can
  - turn off rules that don't fit the codebase, with the reason as a comment in
    the lint config
  - for deliberate patterns, add a single-line suppression on exactly that line,
    with the reason inline (for example
    `// eslint-disable-next-line rule -- reason`, `# noqa: E501  # reason`,
    `#[allow(x, reason = "…")]`)
- If a legacy codebase has too many reasonless suppressions to triage now,
  grandfather them in a generated allowlist that may only shrink.
- Run the tests after each batch of fixes.

## 3.4 Boundary checker and FEATURE_MAP.md

- Build the checker before migrating, because it's the map you migrate against.
  Include the `graph` (feature dependencies, forward and reverse) and `owner`
  (file → feature and doc) modes: the docs, the review skill and agents all rely
  on them in place of hand-written tables. Rules and output format:
  `checks-and-scripts.md` §2.
- Create `FEATURE_MAP.md` next to AGENTS.md (`contract.md` §5), with an empty
  Features table between its markers, every planned feature in the "Not yet
  migrated" table (legacy path → target folder), and the same legacy paths in
  the checker's config. The checker ignores legacy paths until they're gone or
  empty.
- Negative-test every rule: create a violation, confirm it fails with a message
  that says what to do, then remove it.
- Wire `structure`, `check-feature`, `graph` and `owner`; `structure` joins
  `check`, and its `--write-map` mode joins `fix`.

## 3.5 Migrate feature by feature

Order: core → building blocks → features → composition → thin entry. For each
checkpoint:

1. Move the code with `git mv`, so history survives.
2. Update import paths in code and tests mechanically (with the language server,
   a codemod or the IDE's move refactoring). Change no assertions.
3. Run the typecheck and the full test suite. The e2e tests pass unchanged; the
   unit tests pass with only their imports changed.
4. Move that feature's tests into its folder (the test-placement convention from
   `choosing-structure.md` §7), one test file per module. Tests inside a feature
   import its modules directly; only code outside the feature uses the public
   surface. Run `test-baseline --base <commit from 3.2>`: green, and no tests
   lost.
5. Write the feature's `FEATURE.md` (`contract.md` §4: the summary and "Also
   called" from the plan, then behaviour by sub-feature). Delete its "Not yet
   migrated" row in `FEATURE_MAP.md`, then run `fix`, which adds it to the
   Features table.
6. Apply the comments policy to the moved files. Explanations go to:
   user-observable behaviour → `FEATURE.md`; invariants → a test whose name
   states the invariant; tooling reasons → the config file, or AGENTS.md
   "Tooling notes" if there's no config line to put them on. Config files keep
   their comments.
7. Run `check`, then commit the checkpoint.

After the last checkpoint, delete the empty "Not yet migrated" table and run
`check-all` and a build.

- Fix cycles by moving the shared piece down to core, never by widening a rule.
- Never add a type escape or suppression to make a move compile (`toolchains.md`
  lists the syntax per language). Fix the type at its source (for example, by
  moving a shared type to core). If that would change behaviour, leave the file
  where it is, keep it in "Not yet migrated", and list it in the final report.
- Behaviour must not change during the move. If a test fails after a move, the
  move is wrong, not the test.
- Mechanical moves and comment stripping can go to cheaper subagents, if your
  tool has them, with exact file lists. Verify their output mechanically, with a
  diff that ignores comments, imports and whitespace. Known failure modes: blank
  lines left where comments were (inside type definitions and empty `catch`
  blocks), behaviour "fixed" to satisfy a test, and imports rewritten as deep
  paths.

## 3.6 Contract docs

Follow `contract.md`:

- finish `AGENTS.md` (aim for under ~150 lines), linking to `FEATURE_MAP.md` at
  the top
- finish `FEATURE_MAP.md`: the shared code and building-block rows,
  cross-cutting notes
- nested `AGENTS.md` files for rules that only apply to some paths
- the worked example, or a follow-up if there's no real change to base it on

The governing rule: never write in prose what a command can print or a checker
can verify. When moving existing prose, move it verbatim, then grep the original
lines against the new files to prove nothing was lost.

## 3.7 Scaffolder

Its output must pass every check and follow every convention: agents copy
scaffolded code more than anything else. It takes the feature's one-sentence
summary, writes `FEATURE.md`, rebuilds the map's Features table, and runs
`format-changed` on every file it writes. Spec in `checks-and-scripts.md` §6.

## 3.8 Other scripts

Build the scripts the audit showed a need for (seed/reset, inspect, env-check).
The rules for every script are in `checks-and-scripts.md`.

## 3.9 CI and gate protection

Follow `ci-and-review.md`. CI runs the same `check` command agents run (never a
separate list of steps), plus e2e against the keyless local services. Watch for
the path-filter trap described there. If a CODEOWNERS file exists, add the gate
files (`ci-and-review.md` §3) with its owners.

## 3.10 Review skill and AI reviewer config

Generate a review skill for this repo from `assets/review-skill-template.md`.
Fill it with the repo's commands, docs, nested rules, hotspots, and the specific
hazards the audit found. Put it in the review skill location from the Defaults
in SKILL.md. When you're done, grep the result for `{{`: nothing should remain.
Then add thin config for the AI reviewer that's already configured, or the one
picked in Phase 2, as described in `ci-and-review.md`. Reviewers should spend
their budget on what `check` can't see, and any finding that keeps recurring
should become a check.

## 3.11 Coverage on demand

Add `test-coverage`, but not as a gate. Agents run it on the feature they
touched and read the unexecuted lines. A global threshold is easy to game and
slows every run. If the tests start the app as a separate process, collect that
process's coverage too (for Node, run it under `c8` or set `NODE_V8_COVERAGE`);
otherwise tested code shows as never run.

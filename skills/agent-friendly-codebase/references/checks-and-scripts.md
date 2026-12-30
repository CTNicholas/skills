# Checks and scripts

## Contents

1. Rules for every script
2. The boundary checker
3. Test baseline
4. Format on edit
5. Scoped check and fix
6. Scaffolder
7. Graph and owner lookups
8. Other candidate scripts

## 1. Rules for every script

Every script is a tool an agent will call blind, from a prompt. Build each one
so that a single run answers the question or does the job, and the output
explains itself.

- **No extra dependencies**: use the repo's primary language and its standard
  library (`toolchains.md`), so the script never breaks on a dependency bump.
- **One concern per script**, exposed through the task runner and named the way
  that runner expects (`toolchains.md`). For example, npm uses `lint:structure`
  and just uses `check-feature`. Agents find commands in the task runner, not by
  reading `scripts/`.
- **Exit code 0 or 1, and nothing else** (`format-changed` is the exception; see
  section 4).
  - Each failure prints one line in the form
    `path:line: rule-id — what's wrong. Fix: what to do.`, then a count of
    failures.
  - Success prints one line with the numbers checked
    (`Structure check passed (113 files, 9 features)`). Never exit silently.
- **Print the next steps** when the script can't finish the job itself. Prefer
  having the checker enforce a step over having a script edit shared files,
  which is fragile. The one exception is a block that a script writes in full,
  between markers, like FEATURE_MAP.md's Features table (section 2).
- **Validate inputs** (names that follow the language's naming convention, a
  feature that exists) and print usage on bad arguments. Refuse to overwrite
  files. Be idempotent where possible.
- **Deterministic and fast** (a few seconds at most), so the script can sit
  inside `check`.
- **No secrets and no network**, unless that's the script's whole purpose.
  Derive everything from the tree and from machine-readable tool output.
- **Negative-test it**: create the condition it should catch, confirm it fails,
  then remove the condition. A checker that has never failed has never been
  tested.
- **Document it in AGENTS.md** with one line: command, purpose, when to run it.
- **Keep policy out of prose**: if a rule matters, a script enforces it.

## 2. The boundary checker

Exposed as the `structure` role (`lint:structure` in npm). Keep its settings
(layers, feature roots, allowed deep imports, exemptions, sync pairs) in a small
config block at the top of the script or in a JSON file next to it, so a rule
change is a reviewable one-line diff. Where an ecosystem tool handles import
rules well (import-linter, depguard, ArchUnit, packwerk, deptrac,
dependency-cruiser), use it for those rules and keep the repo script for the
rest. Both run under the same command.

### Rules

Implement the rules that apply to the chosen structure.

| Rule id          | Enforces                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `layer`          | Import direction between layers. Resolve aliases and relative imports to a real path first.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `public-surface` | Code outside a feature imports only that feature's public surface. List any allowed deep imports explicitly in the config (for example, route files importing server handlers).                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `cycle`          | No cycles between features (a DFS over feature → feature edges). Only Go packages and Cargo crates get this for free: modules inside one crate, package or JVM module can still form cycles.                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `surface-shape`  | The public surface is explicit: no `export *`, no `from x import *`, and an explicit `__all__` where the language has one. In codebases where client and server code share a tree, nothing server-only is re-exported into a surface that client code imports.                                                                                                                                                                                                                                                                                                                                                                                    |
| `test-infra`     | Production code never imports shared test infrastructure (fakes, mocks, helpers).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `anatomy`        | Every feature folder has its required files: public surface, a non-empty test folder (or test files), and a non-empty `FEATURE.md`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `test-placement` | Tests follow the chosen convention, and no test file sits outside it once the migration is done. Every core and building-block module has a matching test, meaning a test file named after the module in the conventional place. Type-only, constants-only and config modules can be exempted in the config, by name.                                                                                                                                                                                                                                                                                                                             |
| `feature-map`    | `FEATURE_MAP.md` exists next to AGENTS.md. The Features table matches what `--write-map` would write; compare cells with whitespace collapsed, because the formatter pads tables. Every feature's FEATURE.md has a summary, and one over ~150 characters is listed as a warning, without failing. Every composition piece, building block and core module has exactly one row, and every link resolves. Match paths exactly, so `features/chat/FEATURE.md` doesn't also match `features/chat-admin/`. Rows are sorted within each table. The "Not yet migrated" table matches the legacy paths in the checker's config. Spec in `contract.md` §5. |
| `suppressions`   | Every suppression in code (lint disables, `@ts-expect-error`, `# type: ignore`, `#[allow]`, `//nolint`; syntax per language in `toolchains.md`) carries an inline reason. Type escapes (`as any`, `cast`, `!`) aren't suppressions: ban the risky ones with a lint rule, or leave them to review. Where the tool supports a reason field (`-- reason` in ESLint, `reason = "…"` in Rust), use it; otherwise use a trailing comment. A legacy allowlist, if one exists, may only shrink.                                                                                                                                                           |
| `comments`       | Covers source files only. No comments are allowed except suppressions (with their same-line reason), magic comments (both listed in `toolchains.md`), and doc comments on public APIs where the language's tooling uses them (Go exported identifiers, Rust `///`, a published library's docstrings). Use the language's tokenizer where it ships one.                                                                                                                                                                                                                                                                                            |
| `no-claude-md`   | There's no `CLAUDE.md`, `.claude/CLAUDE.md` or `GEMINI.md`; the contract is AGENTS.md. The one exception is a `CLAUDE.md` containing only `@AGENTS.md`, inside a larger repo that has its own `CLAUDE.md` (`contract.md` §1).                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `legacy`         | Removed directories (`components/`, `utils/`, `tests/unit/`…) must not reappear.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `conventions`    | Repo-specific rules the audit found. For example: no `data-testid` outside tests, no unconditional `.only` or `.skip` committed (conditional skips for cloud-only services, such as `test.skipIf` or `pytest.mark.skipif`, are allowed when the service is listed in AGENTS.md), no `process.env` outside the config module, no `console.log` in production code.                                                                                                                                                                                                                                                                                 |
| `sync`           | Named blocks copied between files stay identical. Each block sits between `<!-- sync:<name>:start -->` and `<!-- sync:<name>:end -->`, and the config lists its source and its copies. Compare the lines between the markers after stripping leading whitespace. Used for the completeness checklist, the review hazards, and rules copied for a second tool (`contract.md`, `ci-and-review.md`).                                                                                                                                                                                                                                                 |
| `size` (warn)    | Source files over ~300 lines are listed as warnings, without failing (tests and generated files excluded). Guidance: one main concept per file; move pure logic into its own module. Alternatively, a ratchet: existing large files may shrink but not grow.                                                                                                                                                                                                                                                                                                                                                                                      |

### Messages that say what to do

Every message names the fix, not just the rule:

```
features/chat/composer.tsx:12: layer — features/ may not import views/conversation. Fix: move the shared piece to lib/, or pass it in as a prop.
views/sidebar/sidebar.tsx:8: public-surface — imports features/channels/channel-row (internal). Fix: export ChannelRow from features/channels/index.ts and import it from there.
src/app/features/billing/service.py:4: public-surface — imports app.features.orders.repository (internal). Fix: add what you need to app/features/orders/__init__.py and __all__, then import from app.features.orders.
internal/platform/db/tx.go:9: layer — platform may not import internal/orders. Fix: move the shared type into internal/platform, or invert the dependency with an interface.
FEATURE_MAP.md:14: feature-map — the channels row doesn't match features/channels/FEATURE.md. Fix: run `<fix>`. If the row is the one that's right, copy its text into the FEATURE.md first.
FEATURE_MAP.md: feature-map — lib/ids.ts has no row. Fix: add it to the Shared code table, in sorted position.
features/reactions/FEATURE.md:1: feature-map — no summary under the heading. Fix: add one sentence saying what a user can do with it.
src/app/core/cache.py:31: suppressions — `# type: ignore` has no reason. Fix: fix the type, or write `# type: ignore[code]  # <why>`.
```

### Modes

These are required: the docs and the review skill call them in place of
hand-written tables. Expose them as their own task-runner commands (`graph`,
`owner`).

- `--graph`: prints all feature → feature edges, which the checker computes
  anyway.
- `--graph <feature>`: prints what one feature depends on.
- `--graph <feature> --reverse`: prints who depends on that feature, which is
  what breaks if its public surface changes.
- `--owner <path>…`: prints the owning feature (or layer) and its FEATURE.md for
  each path.

One more mode writes: `--write-map` rebuilds FEATURE_MAP.md's Features table
from the FEATURE.md files. `fix` and the scaffolder run it, so it needs no
command of its own. It shares its code with the `feature-map` rule, so the two
can't disagree:

- The summary is the first paragraph under the `#` heading, joined into one
  line, because the formatter may wrap it. "Also called" is the paragraph that
  starts with `Also called:`; without one, the cell is empty.
- Escape any `|`, and sort the rows by feature name.
- Replace everything between `<!-- features:start -->` and
  `<!-- features:end -->`, so conflict markers left by a merge go too. If either
  marker is missing, change nothing and fail.
- If a feature has no summary, change nothing and fail with the rule's message.

### During migration

Rules apply only to directories in the new structure. Legacy paths (the ones in
FEATURE_MAP.md's "Not yet migrated" table) are ignored until they're gone or
empty, and then removed directories are added to the `legacy` rule. The
`test-placement` rule ignores the tests written first (Phase 3.2) until their
feature has moved. So `structure` passes at every checkpoint of the migration.

## 3. Test baseline

Exposed as the `test-baseline` role (`test:baseline` in npm). It runs the tests,
then fails if there are fewer of them than on the commit this work started from.
Don't commit the counts to a file: every branch that adds tests would edit the
same line, so parallel agents would conflict on it.

- **Base commit**: `git merge-base HEAD origin/<default-branch>`, or whatever
  `--base <ref>` names. Write the default branch's name into the script, because
  `origin/HEAD` is often unset in clones and CI. Use the local branch if there's
  no remote. The migration passes the commit from Phase 3.2.
- **Counts for HEAD**: run the tests with the runner's machine-readable output
  and read the counts (`toolchains.md` lists the fields for each runner). For
  e2e runners with a `--list` mode, use it, so the count needs no browser.
- **Counts for the base**: check the base commit out in a temporary
  `git worktree` outside the repo, count there, then remove it. Prefer the
  runner's list mode; run the tests only if it has none. Reuse the installed
  dependencies when the lockfile hasn't changed, and install otherwise (the one
  time this script may use the network). A runner the base doesn't have yet
  counts as 0. If the base can't be counted for any other reason, fail and say
  why.
- **Cache the base counts** in an ignored directory, in a file named after the
  commit, so each base is counted once. When HEAD is the base commit (the
  default branch), there's nothing to compare: say so, and save HEAD's counts
  there if the working tree is clean. Uncommitted tests would make the saved
  count wrong.
- **Fewer than the base → fail** with both numbers for the runner: "unit: 41
  tests, but 44 on the base commit. Fix: restore the missing tests. If you
  removed them on purpose, add a `Tests-removed: 3 <why>` trailer to a commit
  and say so in the PR".
- **Deliberate removals**: add up the trailers between the base and HEAD
  (`git log <base>..HEAD --format='%(trailers:key=Tests-removed,valueonly)'`)
  and allow that many fewer. A trailer with no reason fails.
- **It needs history.** On a shallow clone, fail with the command that fetches
  the rest, rather than skipping the comparison.
- Never repeat the counts in prose.

## 4. Format on edit

A `format-changed` script formats the files an agent just edited, and no others.
Every agent tool's post-edit hook calls the same script (`toolchains.md`,
"Format-on-edit hooks"), so the logic lives in one place.

- **Input**: the hook's JSON on stdin, or paths as arguments (so humans and
  tests can call it directly). Each tool sends the edited paths differently, so
  read all of these:

  | Tool                    | Where the paths are                                                                                                                                                 |
  | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | Claude Code, Gemini CLI | `tool_input.file_path`                                                                                                                                              |
  | Cursor                  | `file_path`                                                                                                                                                         |
  | Codex                   | `tool_input.command` is a patch that can touch several files: the paths after `*** Add File: `, `*** Update File: ` and `*** Move to: `                             |
  | GitHub Copilot          | `toolArgs`, which can be a JSON string: a path, or a patch like Codex's. Its docs don't name the path field, so log one real payload and check before relying on it |

  Resolve a relative path against the payload's `cwd`, then the first entry of
  `workspace_roots`, then the current directory. If there's no path, do nothing.

- **Which copy of the repo**: work from the root of the checkout that holds the
  edited file (`git -C <its folder> rev-parse --show-toplevel`), not from the
  tool's project folder. The agent may be working in a worktree, and the project
  folder can still point at the main checkout.
- **Formatting**: run the repo's formatter on those files only, for file types
  it handles (`prettier --write --ignore-unknown <file>`, `ruff format <file>`,
  `gofmt -w <file>`, `rustfmt <file>`…). Skip deleted files, files outside the
  repo and its worktrees, and ignored paths (build output, lockfiles, generated
  code).
- **Never block the agent**: exit 0 even when the formatter fails (for example,
  on a syntax error mid-edit), and print one line to stderr saying what failed.
  Print nothing to stdout, because some tools read it as JSON. `check` catches
  anything left unformatted.
- **Fast**: never format the whole repo.
- **Test it** by piping a sample payload for each configured tool at a
  misformatted file, including a patch that touches two files and a file in a
  worktree, and by calling it with a path argument.

## 5. Scoped check and fix

- **`check-feature <feature|path>`** is a small script, not a chained task (most
  runners can't pass an argument to every step of a chain). It resolves the
  argument to a feature folder, then runs:
  - the linter, formatter check and tests, limited to that folder
  - the full structure check (it's fast, and boundaries are global)
  - the typecheck, incrementally if the toolchain supports it

  It ends with: "Scoped check passed. Run `<check>` before declaring done." The
  point is a loop of seconds, because agents run fast loops far more often than
  slow ones.

- **`fix`** runs the linter's autofix, rebuilds the feature map's Features table
  (`--write-map`, §2), then runs the formatter in write mode, over the whole
  repo or a given path. The formatter goes last because the other two can leave
  unformatted output. It covers edits the hooks didn't see (other tools,
  scripts, humans).

## 6. Scaffolder

Exposed as `new-<kind> <name> "<one sentence>"`, named per runner (for example
`npm run new:feature -- reactions "React to a message with an emoji and see who reacted."`,
or `just new-feature orders "Place, track and cancel orders."`).

- Validate the name against the language's naming convention, derive any other
  casings (such as PascalCase) from it, and refuse to overwrite anything.
- Require the one-sentence summary, and refuse to run without it. Every feature
  must be describable in one sentence a user would understand (Phase 1).
- Generate the full anatomy: public surface, one main file, a test that passes
  and asserts something real, and a FEATURE.md from the template (`contract.md`
  §4), with the sentence as its summary.
- Run `--write-map` to add the feature to FEATURE_MAP.md, and pass on its
  message and exit code if it fails.
- Run `format-changed` on every file it writes, including FEATURE_MAP.md, so its
  output passes `format-check` without a hook having seen it.
- **The output must pass every check and follow every convention.** If the
  contract prefers role or label queries over test ids, the generated test uses
  a role query. If comments are banned, the template has none. Scaffolded code
  is the example agents copy most, so one wrong convention there spreads to
  every new feature.
- Print the remaining steps: describe the behaviour in FEATURE.md, with an "Also
  called" line if users have another name for it, write the first real test,
  import the feature only through its public surface, run `check`.
- Verify in a throwaway worktree: scaffold, run the full `check`, then discard
  the worktree. A `check-scaffold` step can do the same in CI, so the templates
  can't drift away from the rules.

## 7. Graph and owner lookups

These replace hand-maintained tables:

| Question an agent has                                               | Command                     | Replaces                  |
| ------------------------------------------------------------------- | --------------------------- | ------------------------- |
| Which feature owns this file, and which FEATURE.md should I update? | `owner <path>`              | ownership columns in docs |
| What does this feature depend on?                                   | `graph <feature>`           | "may import from" columns |
| What breaks if I change this feature's public surface?              | `graph <feature> --reverse` | guessing                  |

## 8. Other candidate scripts

Build only the ones the audit shows a need for. Leave out anything the framework
or test runner already does well.

| Script           | Answers or does                                                                 |
| ---------------- | ------------------------------------------------------------------------------- |
| `dev-local`      | Runs the app and its local services with no secrets (when it runs as a process) |
| `seed` / `reset` | Puts the local backend or database into a known state for manual checks         |
| `inspect <id>`   | Dumps local backend state (rooms, documents, rows, queues) for debugging        |
| `env-check`      | Lists which env vars are set or missing, and what each one unlocks              |
| `test-coverage`  | Coverage for one feature, run on demand, never as a gate                        |

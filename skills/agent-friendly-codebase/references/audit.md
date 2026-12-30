# Phase 0: Audit (read-only)

Phase 0 changes nothing in the repo. Anything that needs to write files (such as
a scaffold test) runs in a throwaway `git worktree`. Write down what you find,
with evidence (paths and command output):

- **Git state**: current branch, whether the working tree has uncommitted
  changes, and the default branch.
- **Stack**: languages, frameworks, package or workspace manager, runtime
  versions, task runner, test runners, formatter, linter, typechecker, build.
  Note every empty role: no unit runner, no component tests, no e2e, no
  formatter, no linter.
- **CI**: which workflows exist, whether they cover this code path, whether any
  check is a required status (rulesets or branch protection, via `gh api` when
  you have access), and whether CODEOWNERS exists.
- **Agent tooling**: `AGENTS.md`, `CLAUDE.md` (also `.claude/CLAUDE.md`,
  `CLAUDE.local.md`, and any in a parent folder), `GEMINI.md`, `.claude/`
  (settings, hooks, skills), `.cursor/` (rules, hooks, `BUGBOT.md`), `.codex/`,
  `.agents/skills/`, `.github/copilot-instructions.md`, `.github/instructions/`,
  `.github/hooks/`, `.gemini/`, `.coderabbit.yaml`. Note whether agent edits are
  already formatted automatically (post-edit hooks), and which AI reviewer, if
  any, is configured.
- **What this session may do**: the run commits, creates worktrees outside the
  repo, installs packages, starts local servers, and writes to `.claude/`,
  `.cursor/`, `.codex/` and `.agents/`. Note anything that's blocked or needs
  approval each time. For example, Codex's default sandbox keeps `.git`,
  `.agents` and `.codex` read-only, and blocks the network.
- **Shape**: the current layout and where logic actually lives;
  framework-mandated directories; entry points (routes, handlers, commands,
  `main`); existing module or package boundaries and anything already enforcing
  them; generated, vendored and migration code.
- **History**: `cochange.py . [--root <app>] [--depth N]` reports three things:
  - hotspot files
  - which areas change together
  - current locality: the share of recent commits that touched exactly one area

  An "area" is a directory at the depth where features would sit (often 1, or 2
  under `src/`). Files that always change together belong in one feature, and a
  file that changes alongside everything is a hotspot.

- **Features**: user-facing capabilities, found from routes, screens, commands
  and endpoints, cross-checked against the co-change clusters. Note the other
  names users and the team give each one (UI copy, issue titles, docs), for the
  "Also called" lines in each FEATURE.md.
- **Tests**: files and tests per runner, using machine-readable counts (see
  `toolchains.md`). Note skipped tests, flaky markers, and whether tests run
  against a real local backend or mocks. List each feature's main user flows and
  which of them no test covers today.
- **External services**: every backend, API and SaaS the app calls (database,
  auth, realtime, payments, email, storage, AI), and whether each one has a
  local dev server, emulator, container or mock that needs no keys
  (`toolchains.md`, "Keyless local backends"). Note whether the local runtime it
  needs (Docker, a CLI) is available on this machine.
- **Running in parallel**: can two copies of the test suite (and the app, if it
  runs as a process) run at once in two worktrees? Look for fixed ports, a
  shared local database or emulator state, shared build or cache directories,
  and global temp paths.
- **Shared code and hotspots**: helpers, types and config that several features
  need; any `utils` junk drawer; files that every change touches (route tables,
  DI containers, central types, i18n catalogues, a single changelog, global
  styles). Each one is a merge-conflict risk for parallel agents.
- **Comments**: a rough count, and what they explain (behaviour, tooling quirks,
  invariants, stale TODOs).
- **Lint**: run the linter (or the default preset in a throwaway worktree) and
  count the findings.
- **Open work**: open PRs and active branches (`gh pr list`,
  `git branch -r --sort=-committerdate`). The move will conflict with them.
- **Manual toil**: what an agent currently does by hand, such as setting up env,
  seeding data, inspecting backend state, or working out which file owns a
  behaviour. These are the candidates for extra scripts.

**If a contract already exists**, also check for drift. These are the failure
modes that show up after a repo has been made agent-friendly once:

- `check` exists, but CI doesn't run it or it isn't a required status. When
  present, this is the top finding: checks only run if an agent remembers to run
  them.
- AGENTS.md is long and mirrors the code: inventories, dependency columns, lists
  of shared modules, counts in prose. Compare every count with reality; they're
  usually already wrong.
- A `CLAUDE.md` duplicates or contradicts AGENTS.md.
- `FEATURE_MAP.md` is missing, lists files, dependencies or status, or has rows
  that don't match the features and their docs.
- `FEATURE.md` lists files, counts, or implementation details instead of
  user-observable behaviour.
- Rules that only matter for some files (test locators, migrations, one package)
  sit in the root AGENTS.md instead of a nested one.
- Agent edits aren't formatted automatically.
- Scaffold output contradicts the rules. In a throwaway worktree, scaffold a
  feature, run the full `check`, and read the generated code against the
  conventions.
- There's no fast scoped check or `fix` command, or checker messages say what's
  wrong but not what to do.
- Large files (over ~300 lines) in features, and which of them are growing.
- The worked example is missing, or it points at paths that no longer exist.
- Reviewer config is missing, or is long and restates what `check` already
  enforces.
- Suppressions in the code have no reason attached.

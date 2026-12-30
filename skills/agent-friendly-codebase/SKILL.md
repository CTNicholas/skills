---
name: agent-friendly-codebase
description: >-
  Audit a codebase in any language or framework and restructure it so many AI
  agents can build, test and verify changes in parallel without colliding. Puts
  every feature in its own folder (boundaries chosen from the code and its git
  history), writes a test suite first and keeps it green through the move, and
  adds an AGENTS.md contract, a separate FEATURE_MAP.md, a FEATURE.md per
  feature, one check command with scoped and fix variants, formatting after
  every agent edit, keyless local runs, CI, and a repo-specific code-review
  skill with AI reviewer config. Fire and forget: audits, shows one plan, asks
  one yes or no (plus which AI reviewer, if none is set up), then does the rest.
  Use when asked to make a repo agent-friendly or agent-ready, compartmentalise
  features, set up for parallel agents, or audit agent readiness.
disable-model-invocation: true
---

# Agent-friendly codebase

The target is a codebase where an agent can:

1. **Find** the one folder that owns a behaviour.
2. **Change** it without editing files another agent is editing, and without
   colliding at runtime (ports, databases, build directories).
3. **Learn** the rules from a short contract plus docs that sit next to the
   code.
4. **Prove** the change is correct and complete with one command, and iterate
   with a faster scoped one.
5. **Get reviewed** on what the checks can't catch, by a reviewer that knows
   this repo.

Every decision in this skill serves one of those five. When something comes up
that the skill doesn't cover, choose whatever serves them best for _this_ repo,
and record the call in the final report. The folder names in the examples are
illustrations, not the goal.

## How this skill runs

- **One question, then fire and forget.** Audit, decide everything using the
  defaults below, show a short plan, and ask once: go ahead, yes or no. If the
  repo has no AI reviewer configured, the same prompt also asks which one to set
  up. After a yes, ask nothing else. When something unexpected comes up, make
  the call that best serves the five goals, keep going, and list the call in the
  final report.
- **Nothing changes before the yes.** Phases 0 to 2 are read-only.
- **Read each phase's file when you start that phase** (see Phases). The steps
  are only in those files, so don't work from memory. A long run gets summarised
  along the way, and a summary drops them: after one, re-read the file for the
  phase you're in, and `AGENT_FRIENDLY_PLAN.md` on the branch if Phase 3 has
  started, before doing anything else.
- **Tests before moves, and nothing is pushed.** No file moves until the tests
  that pin today's behaviour are green. All work stays on a local branch.
- **Never trim the core.** Every repo gets feature folders, `AGENTS.md`,
  `FEATURE_MAP.md`, a `FEATURE.md` per feature, a test suite, one `check`
  command, formatting after every edit, CI and a review skill. Scale only the
  extras (composition and building-block layers, scaffold kinds, extra scripts)
  to what the repo needs.

## Defaults

These replace questions. Where the repo already has an established choice, keep
the repo's.

| Topic                 | Default                                                                                                                                                                                                                                                                                                                          |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Features              | One folder per feature, in the ecosystem's idiom: `features/<name>/`, a Go package, a Django app, a crate, a workspace package. Existing modules that are technical layers (`handlers/`, `services/`, `components/`) or hold several features are split. Framework-mandated directories stay, as a thin entry layer.             |
| Docs                  | `AGENTS.md` (the contract), `FEATURE_MAP.md` (a separate file next to it) and `FEATURE.md` in every feature folder. No `CLAUDE.md`: agents read `AGENTS.md`. If a `CLAUDE.md` exists, move anything still true into `AGENTS.md` and delete it.                                                                                   |
| Tests                 | Per role (unit, component, e2e): the runner the repo already has. For an empty role: Vitest for JS/TS unit tests, Testing Library on the repo's unit runner for components, Playwright for e2e in web apps, and the ecosystem's standard runner elsewhere (`toolchains.md`). Tests are written before anything moves.            |
| Formatting            | The formatter already in the repo; if there's none, Prettier for JS/TS and the ecosystem's standard formatter elsewhere. It runs automatically on every file an agent edits, through post-edit hooks, and `format-check` runs in `check` and CI.                                                                                 |
| Linting               | The repo's linter, or the framework's preset if there's none, with warnings failing.                                                                                                                                                                                                                                             |
| Comments              | None in source files. Explanations move to `FEATURE.md`, `AGENTS.md` or test names. Keep doc comments on public APIs where the language's tooling uses them (Go exported identifiers, Rust `///`, a published library's docstrings). Magic comments and suppression reasons are always allowed.                                  |
| Local runs            | Keyless wherever the services allow it: each external service the app uses is wired to its local dev server, emulator, container or mock. Flows with no local option are listed as cloud-only.                                                                                                                                   |
| Branch                | A new branch, `agent-friendly`, from the current HEAD; in a separate worktree if the working tree has uncommitted changes, so they're never touched. One commit per step. Nothing is pushed.                                                                                                                                     |
| Migration             | Feature by feature in this session. For very large repos (roughly 500+ source files), do the gates, tests, contract and the first features now, and leave the rest in `FEATURE_MAP.md`'s "Not yet migrated" table.                                                                                                               |
| CI                    | The CI system already in use; GitHub Actions if there's none and the repo is on GitHub.                                                                                                                                                                                                                                          |
| AI reviewer           | Whatever is already configured. If nothing is, it's the one question in Phase 2.                                                                                                                                                                                                                                                 |
| Agent tools           | Set up Claude Code, Cursor and Codex in every repo, because teammates use different tools and each one needs only a hook file and a way to find the review skill. Add any other tool the repo shows signs of (such as `.github/copilot-instructions.md` or `.gemini/`). Each tool's files are in `toolchains.md`, "Agent tools". |
| Review skill location | Wherever the repo already keeps skills; otherwise `.claude/skills/<repo>-review/`, with a link to it in `.agents/skills/` so that every tool finds it (`ci-and-review.md` §5).                                                                                                                                                   |
| Repo settings         | Never change rulesets, branch protection or app installs. The final report lists them as follow-ups with exact commands (making CI required, CODEOWNERS if there's none, installing the reviewer).                                                                                                                               |

## Modes

| The user wants                                          | Do                                                                                                                                                 |
| ------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| An audit ("how agent-ready is this?")                   | Phases 0 and 1, then present the plan as findings and stop. No question.                                                                           |
| To make the repo agent-friendly                         | All phases                                                                                                                                         |
| A repo that already has a contract (AGENTS.md, checker) | Phase 0 with the drift audit; the plan covers only the gaps                                                                                        |
| One app inside a larger repo                            | Scope everything to that path, match the parent's configs, and put nested files (AGENTS.md, FEATURE_MAP.md, reviewer config, CI filter) in the app |

## Phases

| Phase                 | Read this file now        | Changes the repo | Done when                                             |
| --------------------- | ------------------------- | ---------------- | ----------------------------------------------------- |
| 0. Audit              | `references/audit.md`     | no               | every finding has evidence                            |
| 1. Decide and 2. Plan | `references/plan.md`      | no               | the user has answered the one question                |
| 3. Implement          | `references/implement.md` | yes              | steps 3.0 to 3.11 are done and `check` is green       |
| 4. Verify and report  | `references/verify.md`    | fixes only       | every check in the file has run, and the report is in |

## Bundled files (read or run each one when a step points to it)

| File                               | Covers                                                                                                                                     |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `scripts/cochange.py`              | Phase 0 (hotspots, co-change, locality), Phase 1 (drawing boundaries), Phase 4                                                             |
| `references/choosing-structure.md` | Phase 1: archetypes, features, layers, boundaries, test placement, worked examples                                                         |
| `references/toolchains.md`         | Phase 0, 3.0 (commands, default tools, format-on-edit hooks), 3.1 (keyless backends), 3.2 (test runners), 3.3 and 3.5 (suppression syntax) |
| `references/checks-and-scripts.md` | 3.0 (format script), 3.2 (baseline), 3.4 (checker), 3.7 (scaffolder), 3.8 (scripts)                                                        |
| `references/contract.md`           | 3.0 (AGENTS.md rules), 3.4 (FEATURE_MAP.md), 3.5 (FEATURE.md), 3.6 (the rest)                                                              |
| `references/ci-and-review.md`      | 3.9, 3.10: CI, gate protection, review skill, AI reviewer config                                                                           |
| `assets/review-skill-template.md`  | 3.10: the review skill you generate for the repo                                                                                           |

`cochange.py` needs Python 3 and git, and nothing else. Run it from the target
repo as `python3 <this skill's folder>/scripts/cochange.py .`. It writes
nothing. On a shallow clone it warns you; fetch the full history first.

## Principles

- Tests before moves. The e2e tests written first are the proof that the move
  changed nothing.
- The code and its checks are the contract. Prose is the index to them. A list
  in prose is fine only when each item adds something the tree can't show.
  Counts and file lists never are.
- Anything a reviewer flags twice becomes a check.
- One convention per concern beats several reasonable ones.
- Script output is read by an agent with no context. Say what failed, where,
  why, and what to do next.
- Delegate mechanical work only when there's enough of it to split into
  independent pieces; otherwise do it directly. Either way, verify it
  mechanically.

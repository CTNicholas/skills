# Phases 1 and 2: Decide and plan (read-only)

## Phase 1: Decide (read-only)

Read `choosing-structure.md`, then decide everything yourself:

1. **Classify** the repo: UI app, service/API, CLI, library/SDK, monorepo, data
   pipeline, or a mix. For a mix, classify each part.
2. **Choose the features** and name them in the product's vocabulary, following
   the language's naming convention. Test each one: could one agent own it for a
   week without editing another feature's folder? Can you describe it in one
   sentence a user would understand? Write that sentence down: it becomes the
   summary in its `FEATURE.md`, which fills its row in `FEATURE_MAP.md`. Assign
   every source file to a feature or a layer. Where a file is ambiguous, pick
   the most likely owner and note it.
3. **Choose layers** from the ladder entry → composition → features → building
   blocks → core. Drop any layer the repo doesn't need, and name the rest in the
   ecosystem's idiom.
4. **Keep the framework's grain.** Framework-mandated directories stay as the
   entry layer. Where the language or framework has a module concept (packages,
   crates, Django apps, workspace packages), feature folders take that form, one
   per feature.
5. **Draw the boundaries on evidence.** Every feature gets its own folder; the
   evidence decides where the lines go. Write one or two candidate maps (paths
   in history → features) and score them with `cochange.py . --map <file>`. Pick
   the one with the best locality, then fix the boundaries the recurring
   multi-feature combinations point at (`choosing-structure.md` §6).
6. **Plan the safety net.** For each feature, list the main flows to pin with
   e2e, API or CLI-level tests. For every module headed for core or building
   blocks, and any pure logic the move touches, list the unit tests. These are
   written before anything moves.
7. **Pick the enforcement.** Use an established ecosystem tool for import rules
   where a good one exists, plus a small repo script for the rules no generic
   tool knows about (anatomy, docs, suppressions, sync).
8. **Size the migration** using the Defaults table in SKILL.md.

## Phase 2: Plan and the one question

Write the plan below. Keep it short (well under a page); it's for a yes or no,
not a design review. It must name every disruptive action, so the yes covers
them.

```markdown
# Agent-friendly plan: <repo>

## Today

- <stack>; tests: <runners and counts, or "none">; formatter: <tool or "none">;
  CI: <system or "none">; AI reviewer: <tool or "none">
- Locality: <x>% of the last <N> commits touched one area
- Hotspots: <files>
- Keyless: <services with a local option>; cloud-only: <services without one>

## Features

| Feature | What a user can do | Also called | Moves from |
| ------- | ------------------ | ----------- | ---------- |

## New layout

<tree, using the layer names chosen for this repo>

## What I'll do

1. Work on a new branch, `agent-friendly`<, in a separate worktree because you
   have uncommitted changes>. One commit per step; nothing is pushed.
2. Gates: `check`, `check-feature`, `fix` and the rest. <Formatter> runs after
   every agent edit<; the whole repo is reformatted once, in its own commit>.
   <Linter> with zero warnings (<n> findings to fix).
3. Keyless local runs against <local services>.
4. Tests first: <tools>; e2e for <n> flows and unit tests for <what>, all green
   before anything moves.
5. A boundary checker, then the move, feature by feature, keeping every test
   green. Each feature gets its tests, a FEATURE.md and a FEATURE_MAP.md row as
   it moves.
6. <n> comments removed from source files (explanations move to FEATURE.md or
   test names)<; CLAUDE.md folded into AGENTS.md and deleted>.
7. AGENTS.md, a scaffolder, CI and the review skill<, plus <reviewer> config>.

<Before you say yes: allow <what the audit found blocked>, or the run will stop
partway to ask for it.>

Predicted locality after the move: <y>%. <Anything unusual: an ambiguous file, a
big hotspot, open branches that will conflict.>
```

Then ask once, with the question tool if you have one (AskUserQuestion,
AskQuestion), or in a single message if you don't:

- **"Go ahead with this plan?"** Yes or no.
- **Only if no AI reviewer is configured**, in the same prompt: **"Which AI
  reviewer should I set up?"** Cursor Bugbot, GitHub Copilot code review,
  CodeRabbit, or the Claude Code GitHub Action (or none).

Handling the answer:

- **Yes**: go. If no reviewer was picked, set none up and list it as a
  follow-up.
- **No, with changes**: adjust the plan and ask the same question again.
- **A plain no**: stop. The plan stays as audit findings.

After a yes, don't ask anything else.

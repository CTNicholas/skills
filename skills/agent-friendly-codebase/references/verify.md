# Phase 4: Verify and report

Run these and report the actual numbers:

1. `check`, then `e2e` and a production build where they exist.
2. Tests: `test-baseline --base <commit from 3.2>` passes, every feature has
   tests in its own folder, and the e2e tests passed unchanged through the move.
3. Negative tests: one violation per checker rule. For the baseline, delete a
   test and expect a failure; add a commit with a `Tests-removed:` trailer and
   expect a pass; then undo both.
4. In a throwaway worktree: scaffold each kind, run the full `check` (it should
   pass), then discard the worktree.
5. `check-feature` on one feature, and `fix` on a deliberately misformatted
   file. Then change the summary in one `FEATURE.md`: `check` should fail until
   `fix` has updated the map. Undo it.
6. Format on edit: feed each configured hook a sample payload pointing at a
   misformatted file, and confirm the file is reformatted.
7. Two `check-all` runs at once, in two worktrees.
8. A `dev-local` smoke test, and e2e with no keys in the environment (or mark
   them unverified if a local runtime was missing).
9. Every new script except `format-changed` (step 6), with bad arguments (usage
   is shown) and good arguments.
10. CI: lint the workflow (`actionlint` if available).
11. A review skill dry run, against a small seeded diff with two problems: a
    behaviour change with no `FEATURE.md` update, and a formatting error. Ask
    for early feedback despite the red checks. Use a fresh session or a subagent
    if you can, so the reviewer doesn't know what was seeded; otherwise do it
    yourself, and say so in the report. It passes if the formatting error
    appears only under "Checks" and the `FEATURE.md` gap appears as a finding.
    Revert the diff.
12. AGENTS.md covers: the definition of done, the commands and when to run them,
    scoped runs, the completeness checklist, failure guidance, what can't be
    verified locally, and the worked example (or it's a listed follow-up). It
    contains no counts and no inventories that a command could print.
    `FEATURE_MAP.md` is a separate file with a row for every feature, block and
    core module, and each row tells an agent something the tree can't.
13. `cochange.py . --map <move map>` (the paths in history mapped to the final
    features), so the report has the predicted locality next to today's number.
    Run it in a temporary worktree of the commit the branch started from, with
    the audit's options: on the branch, it would count the migration's own
    commits.
14. Copy what the report needs from `AGENT_FRIENDLY_PLAN.md`, then delete the
    file and commit. Remove the temporary worktrees it lists. `git status`:
    clean, on `agent-friendly`, nothing pushed.

Then report:

- what moved where
- tests before vs after, and which flows the new tests pin
- which rules are now enforced, and by which check
- the suppressions triaged and comments removed
- locality before vs predicted after
- the scripts and hooks added, and the reviewer setup
- the calls you made without asking, and why
- anything unverified (missing local runtimes, cloud-only flows)
- follow-ups, each with the exact command or setting: push the branch and open a
  PR; make CI required once it has run on the default branch; CODEOWNERS if
  there was none; installing the AI reviewer or adding its secret; bugs the new
  tests pinned; anything left in "Not yet migrated"

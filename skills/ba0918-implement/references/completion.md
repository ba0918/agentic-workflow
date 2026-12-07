# Completion kinds

## Test: RED → GREEN → REFACTOR

No production code without a failing test first. Every transition is proven by running the
tests in a shell and reading the output; a claimed transition without a run is a violation.

**RED** — write one small test for one behavior. Name it for the behavior, not the
implementation. Run it and confirm it fails *because the behavior is not implemented*. These
are not the expected failure and do not count: typos, import or load errors, missing
dependencies, permission or network errors, unrelated pre-existing failures. If the new test
passes, it tests existing behavior — fix the test.

**GREEN** — write only the code that makes that test pass. Do not change the test. No
speculative abstraction, no "while I am here" improvements. Run the tests of the changed code,
selected with the test runner's own filtering: the new test passes.

**REFACTOR** — only after GREEN. Remove duplication, improve names, extract helpers; add no
behavior. Run the same tests again. If there is nothing to tidy, record what you looked at and why
no change was needed, then move on — do not rearrange structure just to have refactored.

Do not run the whole suite at every transition. Run it once before handing the work back:
nothing that passed before fails now.

A mock setup larger than the test logic is a red flag.

## Check

Run each command in order (where it comes from: SKILL.md's command order). Completion is all of
them succeeding in one pass. A failing command is fixed in the product, not by editing or replacing
the command; a command the plan names that cannot succeed as written (a name that does not exist,
a rejected flag) contradicts the plan — hand back to cycle.

## Artifact

Produce the document or file the step names. Run any format check the project has (a linter, a
schema validator). The artifact is complete when an
independent review could judge its meaning — not when it looks finished to you.

## External

Real hardware, a live service, a measurement. Before running anything, decide whether it is
safe, within your authority, and reversible; if any answer is no, stop and ask the person,
giving the exact command you would run. Afterwards keep only: the command, the decision-relevant numbers or
lines, and the pass/fail judgment. Full output and logs are not kept.

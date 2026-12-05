# Screen agreement

Read when the branch holds a screen agreement (at the agreement path SKILL.md's **Inputs** gives),
at a start and on a resume. It is an approved specification living only on this branch: every
commit that added or replaced it (the first is the branch's first) is an approval commit, so its
success conditions are in the scope.

## The comparison reviewer

Every full review and every diff review gets one comparison reviewer (the ba0918-review skill's
`references/comparison.md`, read before the first review), whatever the caller's reason says: the
reason does not name it. Give it the agreement, `sample/`, and `evidence/` paths. In a diff
review the comparison reviewer receives only comparison findings, and the other reviewers never
receive those.

**Comparison-only form**, when the caller's reason added no review: step 2 launches the comparison
reviewer alone and a findings file is created; its visible findings go through step 3's diff loop,
the comparison reviewer looking again after each fix. No quality reviewer, no optional seats, no
step 4. Only the agreement's success conditions and comparison findings use the findings file,
the diff loop, and the assumption check. The specification's success conditions take a run with
no review's path in full: one unmet goes to a fixer as a condition without a finding ID and is
confirmed from the fixer's results, the same one unmet twice ends the run as no progress at once
(ending 3), and "run more" sends it to a fixer again.
The terminal report says in its body, never under **look here first**, "no quality review was run"
and why the reason added none.

On a resume, the form is decided as at a start, from this start's reason and the agreement on the
branch; the findings file does not record it. On a comparison-only resume that inherits open
visible findings of another perspective, a reviewer of that perspective joins the diff reviews
until those findings are closed.

## Delegations and findings

- When a plan is written, plan gets `agreement.md` in the agreement path among the specification
  paths. implement and every fixer get the agreement path and the `sample/` path in it; paste into
  the fixer's prompt the ba0918-implement skill's `references/screens.md` as well.
- A comparison finding keeps its severity (`warn` or higher), its `fix_and_verify`, and its oracle:
  the forcing in **Judgment stays here** does not apply to it, except for a missing image below.
- Write the comparison reviewer's per-difference `judgments` into a list in `evidence/` and commit
  it. Put the differences judged outside the agreement, with their reasons, in the terminal report
  body.
- An agreement success condition is confirmed only with the built screen's image in `evidence/`.
  A missing image goes to a fixer like any unchecked condition. When implement or a fixer returned
  that screen's image as one it cannot produce, finalize the reviewer's finding for the missing
  image as `record_only` (open for the terminal report, not visible): the condition stays
  unverified, so the run ends with unverified remaining, never converged, and is not merged.

## Deleting the agreement path

The deleting commit removes the agreement path and the paths outside it in the list implement
committed there, reverts the other lasting changes that list names, and is done only when every
project check passes afterwards; whoever makes it reads that list.

On ending 1, unless an agreement success condition is unverified, delegate that commit to a
fixer, under its contract; then write the terminal report, naming the commit before the deletion
as where the evidence is. Other endings, and an unverified agreement condition, keep the agreement
path; the report says it remains, and when the person accepts the rest the main session makes the
deleting commit the same way.

# Screen agreement

Read when the branch holds a screen agreement (at the agreement path SKILL.md's **Inputs** gives),
at a start and on a resume. It is approved content living only on this branch, like the change
agreement: it was committed in the branch's first approval commit (a hand-back may add later
ones), and its success conditions are in the scope.

## The comparison reviewer

Every full review and every diff review gets one comparison reviewer (the ba0918-review skill's
`references/comparison.md`, read before the first review), whatever the caller's reason says: the
reason does not name it. Give it the agreement path, the path of `evidence/` in it, and the latest
approval commit. In a diff review the comparison reviewer receives only comparison findings, and
the other reviewers never receive those.

**Comparison-only form**, when the caller's reason added no review: step 2 launches the comparison
reviewer alone and a findings file is created; its visible findings go through step 3's diff loop,
the comparison reviewer looking again after each fix. No quality reviewer (except the resume case
below), no optional seats, no step 4. Only the agreement's success conditions and comparison
findings (on the resume below, also the inherited findings of another perspective) use the
findings file, the diff loop, and the assumption check. The change agreement's (or
specification's) success conditions take a run with no review's path in full: one unmet goes to a
fixer as a
condition without a finding ID and is confirmed from the fixer's results, the same one unmet twice
ends the run as no progress at once (ending 3), and "run more" sends it to a fixer again. When
such a fixer returns commits that took a screen's evidence again, run a diff review with the
comparison reviewer alone before confirming the agreement's success conditions or making the
deleting commit; its findings go through the diff loop above.
The terminal report says in its body, never under **look here first**, "no full quality review
was run" and why the reason added none.

On a resume, the form is decided as at a start, from this start's reason, whatever form the
previous run had; the findings file does not record it. On a comparison-only resume that inherits
visible findings of another perspective (quality, say), a reviewer of that perspective joins the
diff reviews while any visible finding of that perspective is open — inherited or raised by it
since; `record_only` findings do not keep it. The comparison reviewer cannot judge them: closing
inherited quality findings with the comparison reviewer alone is a counter-example. The terminal
report then also lists the inherited findings that reviewer evaluated.

## Delegations and findings

- When a plan is written, plan gets `agreement.md` in the agreement path beside the change
  agreement and specification paths. implement and every fixer sent for findings or conditions get
  the agreement path; paste
  into that fixer's prompt the ba0918-implement skill's `references/screens.md`, whose
  **Evidence** rule sets when evidence is taken again. The fixer making the deleting commit gets
  the fixer contract, the agreement path, and the rule of **Deleting the agreement path** below
  (read `removal.md` there; remove the agreement path and the paths under **Created**; revert
  each change under **Changed** as written; done only with every project check passing), never
  that reference, so it takes no evidence again.
- A comparison finding keeps its severity (`warn` or higher), its `fix_and_verify`, and its oracle:
  the forcing in **Judgment stays here** does not apply to it, except for the missing-image
  finding of a screen whose image was returned as impossible to produce (below).
- Write the comparison reviewer's per-difference `judgments` into a list in `evidence/` and commit
  it. Put the differences judged outside the agreement, with their reasons, in the terminal report
  body.
- An agreement success condition is confirmed only with the built screen's image in `evidence/`.
  A missing image goes to a fixer like any unchecked condition, except for a screen whose image
  implement or a fixer returned as one it cannot produce: finalize the comparison reviewer's
  missing-image finding for that screen as `record_only`; passing it to a fixer again is a
  counter-example. That screen's agreement success condition stays unverified, so the run ends
  with unverified remaining, never converged, and is not merged.

## Deleting the agreement path

Whoever makes the deleting commit reads `removal.md` in the agreement path (the ba0918-implement
skill's `references/screens.md` defines it). The commit removes the agreement path and the paths
under **Created**, reverts each change under **Changed** as written there, and is done only when
every project check passes afterwards.

On ending 1, and on unverified remaining when every unverified condition is the change
agreement's (or specification's) and the comparison passed, delegate that commit to a fixer, under
its contract, then write the terminal report, naming the commit before the deletion as where the
evidence is. The change agreement and a plan are deleted on ending 1 either way, in that commit or
in their own. Every other case
— unverified remaining with an agreement success condition unverified, or any other ending — keeps
the agreement path: the report says it remains, and when the person accepts the rest the main
session makes the deleting commit the same way. Counter-examples: keeping it when only change
agreement or specification conditions are unverified and the comparison passed; deleting it while an
agreement
condition is unverified.

# Screen agreement

Read when you were given a screen agreement's path: the directory holding `agreement.md` and
`sample/`. The agreement is an approved specification living only on this branch: its
success conditions are in your scope. Each screen in it is agreed to **layout** or to **appearance**.

## Order

1. Add the comparison check under `check/` in the agreement's directory, for screens agreed to
   appearance only, and commit it.
2. Build the screens.
3. Put the evidence in `evidence/` in the agreement's directory and commit it.

This order holds whatever order a plan gives.

## The comparison check

For each screen agreed to appearance, the check does these in order:

1. Render the screen sample again from its code in `sample/`, in the working environment. The
   baseline is the image in `sample/`, the one the person saw. When the re-rendered image differs
   from it, report that, keep the re-rendered image in `evidence/` as the baseline, and report it
   as a provisional answer.
2. Render the product's screen with the same content as the sample — the same display data and
   the same size — in that same environment, and capture it.
3. Compare the capture with the baseline by machine and write the pixel differences to
   `evidence/`.

It is a check that reports differences, not a test made to fail and then pass: no RED → GREEN.
Choose the capture and comparison tools for this project and report the choice as a provisional
answer.

## Evidence

For every screen in the agreement, put an image of the built screen in `evidence/` (a TUI: the
screen saved as text, with colour and emphasis when appearance was agreed). After every change to
a screen, take its image again and rerun the comparison check, so the pixel differences are
regenerated. Return each of the agreement's success conditions with its evidence
paths; whether a difference is a drift is the comparison reviewer's judgment, not yours, and
"compared with the sample" without an image confirms nothing. When you cannot produce the image,
return the condition unverified with why.

## Keeping it removable

Everything added for the comparison stays inside the agreement's directory or in paths you report.
Commit, inside the agreement's directory, a list of every path outside it the check needs and of
any lasting change elsewhere (a dependency added, test configuration) with how to revert it, and
report the same in your return: whoever deletes the directory later reads that list.

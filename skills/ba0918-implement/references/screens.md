# Screen agreement

Read when you were given a screen agreement (`visual-check/<name>/agreement.md`) and its
`sample/` path. The agreement is an approved specification living only on this branch: its
success conditions are in your scope, and it counts as the specification in the Evidence
conditions. Each screen in it is agreed to **layout** or to **appearance**.

## Order

1. Add the comparison check under `visual-check/<name>/check/`, for screens agreed to appearance
   only, and commit it.
2. Build the screens.
3. Put the evidence in `visual-check/<name>/evidence/` and commit it.

## The comparison check

For each screen agreed to appearance: render the product's screen with the same content as its
screen sample — the same display data and the same size — in the environment the sample is
rendered in, capture it, compare it with the sample image by machine, and write the pixel
differences to `evidence/`. It is a check that reports differences, not a test made to fail and
then pass: no RED → GREEN. Choose the capture and comparison tools for this project and report the
choice as a provisional answer.

The baseline is the image in `sample/`, the one the person saw. When rendering the sample again
here does not match it, report that, go on with the re-rendered image as the baseline, and report
it as a provisional answer.

## Evidence

For every screen in the agreement, put an image of the built screen in `evidence/` (a TUI: the
screen saved as text, with colour and emphasis when appearance was agreed). Take it again after
every change to a screen. Return each of the agreement's success conditions with its evidence
paths; whether a difference is a drift is the comparison reviewer's judgment, not yours, and
"compared with the sample" without an image confirms nothing. When you cannot produce the image,
return the condition unverified with why.

## Keeping it removable

Everything added for the comparison stays inside `visual-check/` or in paths you report. Report
every path outside `visual-check/` the check needs, and any lasting change elsewhere (a dependency
added, test configuration) with how to revert it. Asked to delete `visual-check/`: delete it and
the reported paths, revert the reported changes, and finish when every project check passes.

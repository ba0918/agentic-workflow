# Screen requests

Read for a screen request (SKILL.md's **Screens**). These rules cover the screens the request
adds, changes, or removes; the product's other screens are not agreed again.

## Three levels

| Level | What is agreed |
|---|---|
| screens and navigation | which screens exist, what each lets the person do, which screen leads to which, including what every screen reaches (global navigation) |
| layout | where things sit on each screen: how regions divide and controls line up; for a TUI, how the terminal divides |
| appearance | colour, font, spacing, how controls look; for a TUI, colour, emphasis, borders |

A later level assumes the earlier ones are settled. What a screen shows is in no level: it is
behavior, written in the specification (Where it is written).

## Screens and navigation: always asked

Ask them as round questions, with a flow diagram of the navigation between screens and a list of
what each screen lets the person do; never a clickable screen sample. They are never undecided,
never delegated, and never left as a proposal to confirm at approval: approval waits until the
person has answered them. Counter-examples: writing the screens as "a structure built from the
requirements, to confirm at approval"; leaving navigation between screens, or global navigation,
to the implementer.

## How far layout and appearance are agreed: shown in the first round

Decide the level of each screen yourself, with a reason. In the first round in which the request's
screens are known, show the decisions as one question that lists every screen with its level and
reason; the person passes it or changes it. The question shows your decision, so it always
carries a recommendation; its basis is the clue in the request text for that screen (the
person's stated intent). A screen whose request text gives no clue stays at screens and
navigation, with "no clue in the request" as its reason; the person passes that or raises it.
Counter-examples: deciding and only writing a delegated line ("an internal tool, so appearance is
not agreed"); one level for the whole request when it has three screens; asking the level of a
screen with no clue without a recommendation. When the product's technology cannot render a
screen to an image, say in that question that appearance cannot be agreed, and why. For a TUI,
appearance can be agreed only when a tool that saves the screen with its colour and emphasis and
compares saved screens has been verified in this brainstorm; otherwise say it cannot. When the
person specifies layout or appearance in a round for a screen not agreed that far, raise the
screen's level and make a screen sample.

## Screen samples

A **screen sample** is what you make to agree layout or appearance, shown to the person as an image
(a TUI: the screen saved as text). For appearance, build it with the product's rendering technology
— what draws the screen: a browser for a web product, gpui for a gpui product; the component library
and style system may differ — and only once the person or the existing code has settled that
technology. A sample in another technology agrees no appearance: agreeing a desktop app's
appearance from an HTML sample is a counter-example. For layout only, any technology will do.
Show a sample by at least writing the image's path in the question; display it when your tool can.

When a request changes a screen whose sample was deleted with an earlier agreement, start from
the product as it is: render and capture the current screen, and build the new sample from that,
only for the screens being changed. Re-making and agreeing again a detail screen that stays as it
is, when only the list screen changes, is a counter-example.

## Where it is written

The specification body gets, as requirements, the screens and navigation (verified by a test that
walks the agreed flow) and the **shown content**: what a screen shows — wording, data, order, and
the condition for showing a row or text (verified by tests of what is shown, with no sample).
Write shown content at the granularity the person decided — which data, under which condition,
and the wording when the person chose it — never every label on the screen.

Layout and appearance — where and how things are shown (position, colour, size) — never go in the
project's specification home: a requirement left there outlives the sample it points to, with no
way to verify it, and contradicts later small tasks that change a screen as specified. They go in
the **screen agreement**, written when any screen is agreed to layout or appearance (with screens
and navigation only, there is none), and are deleted with it at convergence. The specification
never points at the agreement or a sample path: after convergence it points at nothing.

| Example | Where |
|---|---|
| a list and a detail screen; choosing a row opens the detail | specification (screens and navigation) |
| hours worked shown as `125:30` | specification (shown content) |
| employees with a missed clock-in sorted first | specification (shown content) |
| "Check" shown on a row with a missed clock-in | specification (shown content) |
| "Check" in red | screen agreement (appearance) |
| the back button at the top left | screen agreement (layout) |

Counter-examples: "this screen looks like the sample in this commit" in a specification; the red
"Check" or the top-left button in a specification; the "Check" wording only in the agreement; a
specification linking to `agreement.md`; every heading, button, and column label copied into the
specification as requirements.

The screen agreement is approved like a specification but lives only on the working branch, as
`agreement.md` in the agreement path (the place the ba0918-cycle skill's **Inputs** defines, the
same one a later start without a path looks in), beside `sample/` holding the samples' code and
the images shown. Draft both in `.agents/tmp/` until approval. For each screen:

```markdown
# Settings screen agreement

## Settings screen

Level: appearance
Screen sample: sample/settings.png (1280 x 805)
Placeholder content: list row text, account name

- Success condition: an image of the built settings screen, drawn with the same content as the
  sample, matches sample/settings.png; every place that differs has been judged outside the
  agreement by the comparison reviewer
- Counter-example: confirming while spacing or text-size differences remain unjudged
- Verification: the comparison check in check/, and the comparison reviewer
```

A screen agreed to layout gets no comparison check: its success condition is that the comparison
reviewer judges the built screen's image to match the sample's layout, and its verification names
the comparison reviewer alone.

## Approval and the branch

Ask approval for the agreement and the sample images, giving their paths, together with the
specification diff; what is approved is the content of the files shown. After approval the main
session creates the branch, adds the agreement and `sample/`, unchanged, at the agreement path as
the branch's first commit, and passes the agreement path with that commit, an approval commit too,
to ba0918-cycle. The approval commit on the parent branch never holds them. With "specification
only", it still creates the branch and that commit, then ends, returning the branch name, that
commit, and the agreement path beside the specification paths, for a later "implement it" to run
ba0918-cycle on that branch: a sample left in `.agents/tmp/` is lost to a later "implement it" in
another session. When a brainstorm after a hand-back changes the agreement or a
sample, the main session adds a commit replacing them on the existing branch and passes it to
ba0918-cycle as an approval commit too.

Right after the commit that adds or replaces the agreement, the main session deletes the drafts
in `.agents/tmp/`. Keeping them there for the next request to reuse is a counter-example.

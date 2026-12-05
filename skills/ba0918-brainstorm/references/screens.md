# Screen requests

Read for a screen request (SKILL.md's **Screens**). These rules cover the screens the request
adds, changes, or removes; the product's other screens are not agreed again.

## Three levels

| Level | What is agreed |
|---|---|
| screens and navigation | which screens exist, what each lets the person do, which screen leads to which, including what every screen reaches (global navigation) |
| layout | where things sit on each screen: how regions divide and controls line up; for a TUI, how the terminal divides |
| appearance | colour, font, spacing, how controls look; for a TUI, colour, emphasis, borders |

A later level assumes the earlier ones are settled.

## Screens and navigation: always asked

Ask them as round questions, with a flow diagram of the navigation between screens and a list of
what each screen lets the person do; never a clickable screen sample. They are never undecided,
never delegated, and never left as a proposal to confirm at approval: approval waits until the
person has answered them. Write the answers into the specification body as requirements, verified
by a test that walks the agreed flow. Counter-examples: writing the screens as "a structure built
from the requirements, to confirm at approval"; leaving navigation between screens, or global
navigation, to the implementer.

## How far layout and appearance are agreed: shown in the first round

In the first round after it is known which screens the request has, put to the person, with your
reasons, how far layout and appearance are agreed for each screen; they pass it or change it.
Deciding it and only writing a delegated line ("an internal tool, so appearance is not agreed") is
a counter-example. When the product's technology cannot render a screen to an image, say in that
question that appearance cannot be agreed, and why. For a TUI, appearance can be agreed only when
a tool that saves the screen with its colour and emphasis has been verified in this brainstorm;
otherwise say it cannot. When the person specifies layout or appearance in a round for a screen not
agreed that far, raise the screen's level and make a screen sample.

## Screen samples

A **screen sample** is what you make to agree layout or appearance, shown to the person as an image
(a TUI: the screen saved as text). For appearance, build it with the product's rendering technology
— what draws the screen: a browser for a web product, gpui for a gpui product; the component library
and style system may differ — and only once the person or the existing code has settled that
technology. A sample in another technology agrees no appearance: agreeing a desktop app's
appearance from an HTML sample is a counter-example. For layout only, any technology will do.
Show a sample by at least writing the image's path in the question; display it when your tool can.
Keep samples (code and images) in `.agents/tmp/` until approval. An earlier sample may be read from
history for reference, but only the samples agreed in this request are compared against.

## Where it is written

Layout and appearance never go in the project's specification home: a requirement left there
outlives the sample it points to, with no way to verify it, and contradicts later small tasks that
change a screen as specified. Writing "this screen looks like the sample in this commit" in a
specification is a counter-example. They go in the **screen agreement**, written when any screen is
agreed to layout or appearance; with screens and navigation only, there is none.

The screen agreement is approved like a specification but lives only on the working branch, as
`agreement.md` in the place the project's instructions give, else in `visual-check/<name>/` (the
name the branch contains), beside `sample/` holding the samples' code and the images shown. Draft both in
`.agents/tmp/` until approval. For each screen:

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

## Approval and the branch

Ask approval for the agreement and the sample images, giving their paths, together with the
specification diff; what is approved is the content of the files shown. After approval the main
session creates the branch, adds the agreement and `sample/`, unchanged, in that place as the
branch's first commit, and passes that commit, as an approval commit too, and the agreement's path
to ba0918-cycle. The approval commit on the parent branch never holds them. With
"specification only", it still creates the branch and that commit, then ends, returning the branch
name and that commit beside the specification paths; a later "implement it" runs ba0918-cycle on
that branch, never a new one. A sample left in `.agents/tmp/` is lost to a later "implement it" in
another session. When a brainstorm after a hand-back changes the agreement or a sample, the main
session adds a commit replacing them on the existing branch and passes it to ba0918-cycle as an
approval commit too.

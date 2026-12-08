# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

A change that alters what a skill instructs — as opposed to rewording, reformatting or adding
examples — is a breaking change and is listed under `Changed` with a **BREAKING** marker.

## [Unreleased]

## [0.17.0] - 2026-12-09

### Changed

- **BREAKING** `ba0918-brainstorm` — it writes two layers, alike for code, skill text and
  documents. A permanent specification (`docs/spec/` by default) keeps only what the product cannot
  show: responsibilities, external contracts and invariants, permanent prohibitions, rejected
  alternatives and undecided items carried forward; it no longer takes the success condition /
  counter-example / verification form, this run's scope, or Delegated lines. A **change agreement**
  on the work branch (`docs/changes/<name>.md` by default) holds the result in one sentence, the
  requirements with success conditions, counter-examples and verification, built and unbuilt
  scope, Delegated with every `Decided:` line, and links to the governing permanent
  specifications. When no permanent item or glossary entry changes, nothing under the
  specification home is created or changed. An external interface the person accepted or
  corrected in the usage example goes to the permanent specification as a contract. The
  finishing review covers the change agreement beside the changed specifications.
- **BREAKING** `ba0918-brainstorm` — approval happens on the work branch: the main session creates
  the branch and its worktree first, and the change agreement, changed permanent documents and any
  screen agreement and samples are committed together as the branch's first commit, never on the
  parent branch; "specification only" makes that commit too and returns the branch, worktree,
  approval commit and paths. A revision after a hand-back is a new approval commit on the same
  branch. A brainstorm with nothing to build writes no change agreement, commits the permanent
  documents on the current branch and does not start cycle.
- **BREAKING** `ba0918-review` — conformance checks two things only, in code, skill text and
  documents alike: approved content missing or contradicted (the change agreement's requirements
  and `Decided:` lines, the permanent specifications' external contracts, invariants and
  prohibitions, what the branch does not build), and changes bundled in that support no requested
  requirement or verification failing the Evidence conditions. What the implementing side added to
  make a requested requirement work, and reported provisional answers, are no longer drift or
  deletion findings, and nothing is raised as absent from the specification or proposed for adding
  there, in cycle or in a direct diagnosis. The counterpart of code, plans, skill text and other
  documents is the branch's change agreement plus the governing permanent specifications.
- **BREAKING** `ba0918-review` — every reviewer is told that the approved documents (change
  agreement, permanent specifications, glossary, principles, screen agreement and samples) as they
  stand at the latest approval commit are approved content; only a later change to them is raised,
  to be reverted. The comparison reviewer, which also receives the latest approval commit, applies
  this to the screen agreement and samples and raises such a change as a comparison finding. In
  the Evidence conditions, "the specification"
  now includes the branch's change agreement (for iterate, the request); a test of a supplement
  supporting a requested requirement or of a reported provisional answer qualifies, and a product
  test already pinning behavior after its change agreement was deleted is not proposed for
  deletion only because no permanent specification describes it. A direct call also leaves the
  change agreement and the screen agreement unfixed, guiding to brainstorm. Review takes the
  approval commits and approved document paths as an input, and automatic profile selection leaves
  out what the approval commits changed in approved documents. A given scope no longer limits
  conformance to its requirements; it only keeps a requirement outside it, left unbuilt, from
  being a finding.
- **BREAKING** `ba0918-plan` and `ba0918-implement` — they take the committed change agreement
  plus the governing permanent specification paths (a specification with requirements not yet
  built only when the branch holds no change agreement). Every `Decided:` line in the change
  agreement's Delegated section is built as written; without a change agreement, the lines the
  approval diff added or changed are. A contradiction with any approved content (change
  agreement, specification, screen agreement) hands back to brainstorm. A requirement with no
  qualifying oracle is returned as unverified with how a person can confirm it or a check that
  could be added, no longer with a verification to add to the specification. Resuming reads the
  plan, else the change agreement or specification, with `git log`.
- **BREAKING** `ba0918-cycle` — it takes the approved change agreement (`docs/changes/<name>.md`
  by default) and the governing permanent specification paths; its scope is every requirement of
  the change agreement plus the screen agreement's success conditions. A specification passed
  without a change agreement still runs on the headings its approval diff added or changed. A
  missing approval commit is found in the branch's history from the commits adding or changing the
  change agreement, `agreement.md` or `sample/`. The default comparison base is the first approval
  commit when it is the branch's first commit, and automatic profile selection leaves out what the
  approval commits changed in approved documents. Review receives the approval commits and the
  approved document paths.
- **BREAKING** `ba0918-cycle` — on ending 1, unverified remaining included, a commit deletes the
  change agreement together with the plan before the terminal report; the permanent documents the
  approval changed stay. Endings 2–4 keep it. The terminal report no longer lists rules absent
  from the specification with proposals to add them there; an unverified condition carries how a
  person can confirm it or a check that could be added. The fixer's contract counts the change
  agreement in the Evidence conditions and hands back on a contradiction with any approved content.
- **BREAKING** `ba0918-using-workflow` and `ba0918-investigate` — an approved change agreement on a
  work branch, like an approved specification with requirements not yet built, enters
  `ba0918-cycle`; a medium-or-larger change gets a change agreement (and a permanent specification
  when needed) from `ba0918-brainstorm` before cycle. A second reviewer is added when a change
  agreement or specification must be matched and no machine check sees it.
- **BREAKING** `ba0918-iterate` — a change agreement left on the work branch by a cycle that ended
  without converging counts beside the specifications for condition 3, review's counterpart and
  the implementer's and fixer's hand-back, and the leftover change agreement and plan are deleted
  on ending 1 outside the enumeration cap. With a leftover change agreement or screen agreement,
  their approval commits are found in the branch's history and passed with the approved document
  paths to every review, and automatic profile selection leaves out what those commits changed.
  A request to build an approved change agreement or specification not yet implemented stops with
  no commit and guides to `ba0918-cycle`, the one case iterate guides there. With a specification,
  ending 1 checks the request against the contracts and prohibitions it touches, and success
  conditions only where an existing specification still has them.

## [0.16.0] - 2026-12-07

### Changed

- **BREAKING** `ba0918-review` — the third evidence condition is tightened to match
  `ba0918-verification`: the rule an oracle enforces must be stated by the specification for a
  reason other than giving the oracle something to enforce. A test, check or fixture that only
  enforces a rule written so that it has something to enforce is no longer evidence, so it is not
  added, kept in a change under review, or demanded.
- `ba0918-review` — reviewer prompts put the material that is the same in every review first (the
  reviewer rules, the Evidence conditions, read restrictions, output shape and profile text, or
  for the comparison reviewer its own rules and output shape) and this review's inputs after it
  (target, strength, counterpart, scope, review items, provisional answers, and the known findings
  of a full review or the open findings of a diff review), so a
  model's prompt cache can reuse the shared opening. What a reviewer receives is unchanged.
- **BREAKING** `ba0918-cycle` and `ba0918-iterate` — the fixer follows the same test scope as
  `ba0918-implement` since 0.15.0: at each step of the test-first cycle it runs only the tests of
  the changed code, selected with the test runner's own filtering, and runs the whole suite once
  before returning. A code finding that adds no behavior and whose oracle is existing checks
  passing (a `warn` cleanup, for example) no longer needs a new failing test; it is complete when
  those checks and the final whole-suite run pass.

### Fixed

- `ba0918-review` — the both-way conformance rule again says what tracing means: a part of the
  target traces to a counterpart heading when breaking that part would break the heading's
  behavior. The sentence had lost its subject and read as if the part's own behavior were meant.
- `ba0918-cycle` — the fixer's contract no longer points at "conditions 3 and 4" of the Evidence
  conditions, which are written as one paragraph without numbers; it now says what "the
  specification" means throughout those conditions.
- `ba0918-cycle` — when finalizing a `warn` finding, cycle replaces its oracle with all existing
  checks passing only when the oracle demands a new test or fixture. A `warn` oracle that re-runs
  an existing test, runs a static check or names what a person reads is kept, as the review skill
  allows.
- `ba0918-iterate` — on a branch holding a screen agreement, `removal.md` in the agreement path is
  outside the implementer's file cap, like the images in `evidence/`. The screen rules require
  committing and updating that file, so obeying them handed the task back as a file outside the
  enumeration.
- `ba0918-iterate` — the comparison base moves to the branch tip at start only when a findings
  file from an earlier run is on the branch. Run to add review to commits made without one, it
  keeps the default base, the common ancestor with the parent branch, so those commits are
  reviewed instead of falling outside the diff.
- `ba0918-using-workflow` — the one-line declaration must appear in the response text. Written only
  in the model's internal reasoning, the person never sees it, and it does not count as declared.
- `ba0918-using-workflow` — the entry table no longer says every row below the first fires only for
  what the line named. That holds for iterate (review, including the person asking for a reviewed
  loop) and brainstorm; cycle is entered on an approved specification with requirements not yet
  implemented even when the line adds nothing, and investigate on a defect or a question that
  needs reading. Checking that a finished change works is routed to `ba0918-review`'s diagnosis,
  not to `ba0918-investigate`.

## [0.15.0] - 2026-12-07

### Changed

- **BREAKING** `ba0918-implement` — the whole test suite no longer runs after implementing and
  after refactoring each behavior. At those transitions only the tests of the changed code run,
  selected with the test runner's own filtering. The whole suite runs once before the work is
  handed back, to confirm that nothing that passed before fails now. A project that relied on a
  whole-suite run at every step to catch a regression early now sees it at the end of the
  implementation instead.

## [0.14.0] - 2026-12-06

### Changed

- **BREAKING** `ba0918-review` — a working branch that holds a screen agreement
  (`visual-check/<name>/agreement.md`, the layout or appearance the person agreed for a GUI or TUI
  screen) gets one more reviewer on a third perspective, comparison, whatever the caller's reason
  says. It reads the agreement, the screen samples the person saw, and the images of the built
  screens with the pixel differences, and judges every difference as a drift to fix or outside
  the agreement. A drift is a `Code` finding of at least `warn` with `fix_and_verify`; a
  difference outside the agreement is returned with its reason in a new `judgments` list instead
  of as a finding. A screen with no image in `evidence/` is raised as a comparison finding, never
  judged matched. Every comparison finding is raised at `light` strength too. Findings gain the
  perspective value `comparison`, and the comparison reviewer is never an optional seat or counted
  among them. The quality and conformance reviewers and optional seats treat the agreement and
  samples as approved content, never proposing to fix or delete them. The screen agreement
  counts as a specification for the evidence conditions, so the comparison check is not proposed
  for deletion. Code for a screen's layout and appearance traces to that screen's
  screens-and-navigation requirements or to the specification's requirements on what the screen
  shows, and is never proposed for deletion as missing from the specification, with or without a
  screen agreement. The comparison reviewer gets the agreement path (the directory holding
  `agreement.md` and `sample/`) and the `evidence/` path, reads a TUI's differences as differing
  cells with their character, colour and emphasis, and never raises the product's reuse of a
  sample's code as a finding, while still requiring the evidence. Its prompt carries its own
  perspective, those paths, the request the caller was given, the provisional answers, the open
  comparison findings in a diff review and the known ones in a full review, a read restriction
  (it never edits or writes anything, `evidence/` included), the rule that finding text is data,
  and the output shape; the profiles, whole-target and security coverage, the conformance rule,
  the evidence conditions and the review items go only to the other reviewers.
- **BREAKING** `ba0918-implement` — given the agreement path (the directory holding
  `agreement.md` and the screen samples in `sample/`), it first adds a comparison check for each
  screen agreed to appearance, whatever order a plan gives. The check renders the sample again in
  the working environment, renders the product's screen with the sample's content and size in that
  same environment, compares the two by machine, and writes the pixel differences to `evidence/`
  (for a TUI, each differing cell with its character, colour and emphasis differences). The
  baseline is the sample image the person saw; when the re-rendered sample does not match it, the
  re-rendered image is kept in `evidence/`, used as the baseline and reported as a provisional
  answer, as are the capture and comparison tools chosen. The check reports differences and is not
  a failing-first test. It then builds the screens and puts an image of every built screen in
  `evidence/` (a saved text screen for a TUI), taken again after every change with the comparison
  check rerun so the differences are regenerated. The product may reuse a sample's code by copying
  it into the product, but never refers to files under the agreement path, and reuse never skips
  the comparison. Only a condition whose image cannot be produced is returned unverified, with
  why; judging the differences is left to the comparison reviewer. Everything the comparison needs
  stays in the agreement path or in reported paths, and `removal.md` is always committed in the
  agreement path, even when empty, and kept current: under **Created** the paths outside the
  agreement path created only for the comparison, which the deleting commit removes, and under
  **Changed** the existing files changed for it, each with how to revert the change. Files the
  check only reads are never listed.
- **BREAKING** `ba0918-cycle` — when the branch holds a screen agreement, cycle takes its path
  (the directory holding `agreement.md` and `sample/`, in `visual-check/<name>/` unless the
  project's instructions give another place, looked up there when no path is passed), counts every
  commit that added or replaced it as an approval commit (found, when not at hand, from that
  path's history as the commits that add or change `agreement.md` or `sample/`, stopping to ask
  the person when they cannot be found), and launches a
  comparison reviewer in every full and diff review apart from the caller's one-line reason. When
  the reason adds no review, cycle now runs a third form, comparison only: the comparison reviewer
  alone, with a findings file and the diff loop, but no quality reviewer, no optional seats and no
  second full review; the specification's success conditions follow the path of a run with no
  review in full (an unmet one goes to a fixer without a finding ID, and the same one unmet twice
  ends the run as no progress); when a fixer sent for one of them takes a screen's evidence
  again, a diff review with the comparison reviewer alone runs before the agreement's conditions
  are confirmed or the agreement deleted, and the terminal report says in its body that no full
  quality review was run and why. A resume picks its form the same way as a start, from this start's
  reason. In a diff review comparison findings go to the comparison reviewer only, and other
  findings never go to it; a comparison-only resume that inherits visible findings of another
  perspective adds a reviewer of that perspective to the diff reviews while any visible finding of
  that perspective, inherited or raised since, is open (`record_only` ones do not count), and the
  report lists the inherited findings it evaluated. When a plan is written, plan gets
  `agreement.md` among the specification paths; implement and the fixers sent for findings or
  conditions get the agreement path, and those fixers also get implement's screen rules, so they
  take the evidence again and rerun the comparison check after every change to a screen; the fixer
  making the deleting commit gets the agreement path and the deleting rule (read `removal.md`,
  remove the agreement path and the paths under **Created**, revert the changes under
  **Changed**, finish with every project check passing) but not those screen rules, so it takes
  no evidence again. Comparison findings keep their
  severity, action and oracle.
  Cycle commits the reviewer's per-difference judgments into `evidence/` and lists the differences
  judged outside the agreement in the report. An agreement condition with no screen image goes to
  a fixer; when implement or a fixer returned that image as one it cannot produce, the reviewer's
  finding for it is finalized as `record_only`, so the condition stays unverified, the run ends
  with unverified remaining and is not merged. On convergence, and on unverified remaining when
  only specification conditions are unverified and the comparison passed, a fixer deletes the
  agreement path (and the paths under **Created** in its `removal.md`, with the changes under
  **Changed** reverted) in a commit with every project check passing, and the report names the
  commit before it as where the evidence is. Unverified remaining with an agreement condition
  unverified, and the other endings, keep it: the report says it remains, and when the person
  accepts the rest the main session makes the same deleting commit, reading the same
  `removal.md`. In the merge conditions, a comparison-only run is judged by its findings file.
  When the conversation holds no one-line declaration as cycle starts, cycle puts one there as a
  line the person sees.
- **BREAKING** `ba0918-brainstorm` — a request that adds, changes or removes a GUI or TUI screen
  (not a one-shot command's output) now always asks for the affected screens and the navigation
  between them in rounds, with a flow diagram and a list of what each screen lets the person do,
  and writes the answers into the specification as requirements; they are never left undecided,
  delegated, or as a proposal to confirm at approval. What a screen shows (wording, data, order,
  the condition for showing a row or text) is also written in the specification as requirements,
  at the granularity the person decided, never as a copy of every label. In the first round in
  which the request's screens are known, one question shows, for each screen, how far layout and
  appearance are to be agreed, always as a recommendation grounded in the request's words; a
  screen with no clue in the request stays at screens and navigation, with that as its reason.
  Layout or appearance is agreed from a screen sample shown as an image (a saved text screen for a
  TUI); for appearance the sample is built with the product's rendering technology. Layout and
  appearance (position, colour, size) never go into the project's specification, and the
  specification never points at the agreement or a sample: they go into a screen agreement
  (`visual-check/<name>/agreement.md`, with the samples in `sample/`) that the person approves
  together with the specification. The specification's approval commit is made on the branch
  checked out during brainstorm. After approval the main session adds the agreement and samples
  as the first commit of the work branch, also when the person said "specification only", deletes
  the drafts in `.agents/tmp/` right after, and passes the agreement path (the directory holding
  `agreement.md` and `sample/`) with that commit to cycle as an approval commit. With
  "specification only" it returns the branch name, that commit and the agreement path beside the
  specification paths, and a later "implement it" runs cycle on that branch. A commit replacing
  the agreement or a sample after a hand-back is passed to cycle as an approval commit too, and
  the drafts are deleted the same way. The agreement lives in `visual-check/<name>/` unless the
  project's instructions give another place; cycle looks there whenever no path is given. A screen
  agreed to layout gets no comparison check: its success condition is the comparison reviewer
  judging the built screen's image to match the sample's layout, verified by that reviewer alone.
  A later
  request that changes a screen after its sample was deleted starts from the product as it is,
  with a new sample only for the screens being changed. The one-line declaration before cycle
  starts is put in the conversation as a line the person sees.
- **BREAKING** `ba0918-iterate` — a request that changes the screen list or the navigation between
  screens is no longer a small task, even when the person specified exactly how; it is sent to
  brainstorm. Changing a screen's layout or appearance exactly as specified still is. A change
  contradicting what the specification says a screen shows (wording, data, order, the condition
  for showing it) fails the no-contradiction condition and goes to brainstorm; wording or content
  the specification does not state, changed or added exactly as specified, stays small when all
  four conditions hold, and deciding new data or a new display condition is a specification
  decision. A small task never changes the specification, nor writes a layout or appearance change
  into it. The verdict line is put in the conversation as a line the person sees before the loop
  starts. On a branch that still holds a screen agreement, iterate runs the comparison reviewer and
  deletes the agreement path on convergence as cycle does, that commit not counting against the
  judgment's file list; its implementer gets the agreement path and implement's screen rules as a
  fixer does, and only files under the agreement path's `evidence/` may be touched without being in
  that list, a change adding any other file for the comparison still being handed back. Where
  the request differs from the agreement, the request wins.
- **BREAKING** `ba0918-using-workflow` — a change to the screen list or the navigation between
  screens adds brainstorm. Review is no longer never mandatory: when the work branch holds a screen
  agreement, cycle launches the comparison reviewer itself, apart from the one-line declaration,
  whose only reason to add review is still several interdependent change sites. A cycle whose
  declaration adds no review then runs the comparison reviewer alone. A change contradicting what
  the specification says a screen shows adds brainstorm too, and a direct edit never changes the
  specification, not even to record a layout or appearance change made as specified. The
  one-line declaration is put in the conversation as a line the person sees, before acting.

## [0.13.0] - 2026-11-29

### Changed

- **BREAKING** `ba0918-brainstorm` — a question in a round no longer always carries a
  recommended answer. A recommendation is attached only when something observed in the session
  shows that option is right (a file read, a command run, a measurement, current official
  documentation, or the person's own stated intent or condition), and it says what it rests on.
  Reasoning, memory, an unchecked report and an interpretation of the person's words are
  inference and do not earn a recommendation: the skill verifies first (reads, prototypes,
  measures, looks up current information), and the cost of verifying is not a reason to skip it.
  What verifying settles is not asked, unless a clue says the person cares about the point: that
  is still asked, with what was verified as the recommendation's basis.
  What still cannot be settled is asked with concrete options and no recommendation, with the
  reason and what would settle it. A term-confirmation question shows the reading as one option,
  not as the recommendation, and the usage-example question is asked the same way, with no
  recommendation.

## [0.12.0] - 2026-11-28

### Changed

- **BREAKING** `ba0918-brainstorm`, `ba0918-plan`, `ba0918-implement` — a brainstorm round now
  asks only three kinds of question: product direction, preference or a trade-off that reading
  and trying cannot settle; a decision whose later change means rebuilding what was built or the
  data accumulated; and a point where the request, a sample or the records show the person cares.
  Whether a requirement belongs in the specification is still always asked, and a question that
  cannot be classified is asked. Everything else, including edge behavior the person never
  mentioned (boundary values, where combined rules split the result, rare inputs), is decided
  without asking. This applies to ordinary rounds, ambiguous terms, scenarios, and the findings
  of the finishing review. What was decided without asking is written only in the
  specification's Delegated section, one line each with what was decided and its grounds,
  starting with `決定:` (`Decided:` in an English specification), and the approval request shows
  every such line. These lines are approved behavior: `ba0918-plan` plans them like requirements
  and `ba0918-implement` builds them as written instead of choosing again. When an external
  interface (command form, output format, exit codes, files written) was decided without asking,
  the last round before approval shows one usage example and asks whether it is right. After
  upgrading, expect fewer questions per brainstorm and a longer Delegated section to read at
  approval; the previous version asked about every point that shaped behavior.

## [0.11.0] - 2026-11-28

### Changed

- `ba0918-iterate` — the description no longer triggers on a bare request to fix or add
  something ("one more fix", "add this too", 「ちょっと直して」「これも足して」). It now names a
  reviewed loop on a small fix or addition, matching the body, which already sent a bare "fix
  it" to a direct edit.
- `ba0918-using-workflow` — the opening no longer states that the skill is resident and read
  every turn. It applies to each new request once loaded, so it reads correctly both where it
  is kept resident and where it is loaded on demand.
- **BREAKING** `ba0918-iterate`, `ba0918-using-workflow`, `ba0918-investigate` — iterate is now
  only the entry for a small task whose one-line declaration adds review (several interdependent
  change sites, or the person asked for review). A small task that needs no review is edited
  directly by the main session, with implementation delegated only for volume, and investigate
  recommends that instead of iterate. A defect whose place and change are clear from the start
  skips investigate. In iterate, review and fixing always run in separate contexts, while the
  judgment and implementation are delegated only when their own conditions hold.
- **BREAKING** `ba0918-cycle`, `ba0918-brainstorm`, `ba0918-using-workflow` — cycle runs no
  review when the caller's one-line declaration adds none. Such a run converges on the
  per-condition verification results alone, sends an unmet or unchecked success condition to a
  fixer, ends as no progress at once (without the assumption check) when the same condition stays
  unmet twice, and creates no findings file. Its terminal report says in the body, never under
  "look here first", that no review was run and why. A resume that finds a findings file continues
  as a reviewed run whatever the declaration says. With no findings file, the merge conditions on
  "look here first" and the success conditions are judged from the report alone. Before starting
  cycle, after an approval or when the person calls it directly, the main session states the
  one-line declaration from the approval commit's scope; cycle takes it as an input and, when the
  conversation holds none as it starts, states it in the same form before its first step.
- `ba0918-cycle` — when it stops on an exposed secret, it asks the person how to revoke and
  handle it, not whether to fix it now or leave it open.

## [0.10.0] - 2026-11-27

### Added

- `ba0918-cycle` can go on to merge. When a repository's own agent instructions (`AGENTS.md`,
  `CLAUDE.md` and the like, not the person's user-scope file) say cycle merges after converging,
  cycle pushes the branch, opens a pull request with the terminal report as its body and has the
  hosting service merge it once its checks pass. It merges only when the report's "look here
  first" list is empty, every success condition is confirmed, the checks pass and the change
  touches no path a person must see (publishing or version declarations, secrets, reaching
  outside, deletions whose users cannot be listed, CI workflow files, the project's instruction
  files, and the check scripts and hook configuration they name). The setting is read from the
  merge target's copy of the instructions, so a branch cannot grant itself the merge. Otherwise it
  leaves the pull request — except that it neither pushes nor opens one when the run paused on an
  exposed secret, the diff touches secrets, or the list carries a `security` item, unless the
  project's instructions say to leave a pull request in those cases too. Cycle does not wait for the merge: when the checks are still running,
  the report says auto-merge is set and the merge waits on them. Saying "no merge this time" at the start turns it off for one run. The same
  setting applies to `ba0918-iterate`.

### Changed

- **BREAKING** `ba0918-cycle` — takes the approved specification paths and the approval commit
  instead of a plan. The requirements under the headings that commit added or changed are the
  scope, and their success conditions become part of convergence: a condition the
  specification names no verification for, or whose verification could not be run, ends the run
  as "unverified remaining". Cycle has a plan written only when the work is
  more than one implementer holds at once or a person will take over midway, goes on without
  approval, has the plan rewritten when a delegate finds it contradicts the work (ending at once
  on no progress when the same contradiction returns after the rewrite), and deletes it in a
  commit on convergence. Implement and fixers are told not to add checks, approvals or
  reviews of their own, and only a contradiction with the specification (or a file outside
  iterate's list) hands back to brainstorm. The terminal report gives each success condition's
  state, gives every provisional answer with where its evidence is, and ends with a "look here
  first" list.
- **BREAKING** `ba0918-implement` — takes the specification paths, the scope and the branch, and
  a plan path only when one was written. Without a plan it reads the scope's requirements and
  chooses the order itself, and it builds nothing outside the scope. It reports each success
  condition as confirmed with its evidence or unverified with why, lists problems found outside
  the scope without fixing them, and gives every provisional answer with where its evidence is. A
  requirement with no way to verify it no longer stops the run. When no test command is fixed, it
  picks one by reading the repository and runs it to show it works, instead of handing back. A
  contradiction with the plan goes back to cycle, not to the person; only a contradiction with the
  specification goes back to brainstorm. It adds no check, approval or review of its own.
- **BREAKING** `ba0918-plan` — no longer asks the person to approve the plan. Cycle calls it only
  when the work is too large for one implementer or a person will take over midway, and a person
  may still call it directly. It takes the specification paths, the scope when there is one, the
  work branch and its worktree path (plus the hand-back reason and the existing plan on a
  rewrite), commits the plan on that branch under the branch's name, and returns the path with its
  provisional answers, each with where its evidence is. A requirement with no qualifying test and no declared human or
  platform check no longer goes back to brainstorm: it is returned as unverified, with a proposed
  verification to add to the specification.
- **BREAKING** `ba0918-iterate` — a request whose impact cannot be read (condition 4) is now
  guided to brainstorm in every case, never to plan, and guiding to cycle is a counter-example. Its
  reading of cycle follows cycle's new inputs: the request stands in for the specification and
  scope, no plan is ever written, convergence also needs the request (and any success condition it
  touches) to be met, and the terminal report says in one line whether it was. Cycle's merge
  setting applies to iterate under the same conditions.
- **BREAKING** `ba0918-brainstorm` — a round holds only questions of product direction, preference
  and trade-off. Facts the repository or a quick run can answer are checked first and given as
  the question's background. A question every answer to which keeps the agreed behavior, and
  that is cheap to change later (a name, a small default), is decided without asking and recorded
  as delegated with its reason. Whether a requirement belongs in the specification is still
  asked, and so is anything in doubt. After approval the main session creates the branch and
  worktree and starts `ba0918-cycle` with the specification paths and the approval commit, unless
  the person said "specification only".
- **BREAKING** `ba0918-review` — when a person calls review directly, the main session fixes the
  confirmed `auto_fix` and `fix_and_verify` findings without asking, then hands over the report
  with what it fixed and the checks it ran afterwards. It does not fix when the person said to
  only look, when the target is not its own working branch, or when the target is the principles,
  the glossary or a specification. Findings that are an exposed secret, or that need an
  irreversible operation to fix, still go to the person unfixed.
- **BREAKING** `ba0918-using-workflow` — a medium or larger change always goes to brainstorm
  first, with the existing specification's path when there is one, and an approved
  specification with requirements not yet implemented goes to `ba0918-cycle`; plan is no longer
  an entry or a station declared here. A new section limits what to ask the person to an
  irreversible, privileged or dangerous operation, a spreading accident, and direction,
  preference or trade-offs that reading and trying cannot settle. It applies to work that goes
  through no skill too: obvious problems in the requested target and in what this session
  changed are fixed without asking, and problems found outside that are only reported.
- **BREAKING** `ba0918-investigate` — the recommended next action sends a medium or larger change
  to brainstorm, with the existing specification's path when there is one, and an approved
  specification with requirements not yet implemented to `ba0918-cycle`. It no longer recommends
  plan.

## [0.9.0] - 2026-10-07

### Changed

- **BREAKING** `ba0918-plan` — a judgment the specification does not make (a new input kind, an
  acceptance boundary, error handling) is written into the plan as a provisional answer and shown
  with its overturn condition among the approval's judgment points, instead of going back to
  brainstorm. Plan-review findings that need a decision are fixed the same way; only a fix that
  would contradict the approved specification goes back. A requirement with no qualifying test and
  no declared human or platform check still goes back to brainstorm. `ba0918-brainstorm` states
  that specification silence is its own rule for writing, and that a term drift found after
  approval goes to the next brainstorm.
- **BREAKING** `ba0918-implement` — a judgment the plan and specification do not settle no longer
  stops the run: the implementer takes the answer with the strongest grounds, goes on, and reports
  it with its overturn condition. It stops for the person only on a confirmation the plan asks for,
  a spreading accident, or an irreversible, privileged or dangerous probe, and hands back upstream
  only on a contradiction with approved content or when no test command can be determined. When a
  step makes no progress after one changed approach, it writes the assumptions its attempts shared,
  swaps the topmost once, and hands back with them only if that fails too. An ecosystem's standard
  test tool that needs no install is used as a provisional answer. Its report returns its own
  provisional answers and the plan's, each with its overturn condition and where the rule it added
  lives, so cycle can pass them to every review.
- **BREAKING** `ba0918-cycle` — the loop stops for the person only just before an irreversible,
  privileged or dangerous operation, or on a spreading accident; a `security` finding is fixed in
  the loop unless it states an exposed secret or its fix needs such an operation. Judgments nothing
  approved settles are taken as provisional answers and reported with their overturn conditions;
  fixers hand back only on a contradiction with approved content. Before ending on no progress,
  cycle writes the assumptions the fixes shared, swaps the topmost once per run, and records the
  attempt in the findings file. A new no-progress condition stops on new findings near a fix twice
  in a row. Cycle takes optional review items and passes them, with the provisional answers so far,
  to every full and diff review. The terminal report adds provisional answers, a proposal to add
  to the specification for each rule absent from it and each rule a provisional answer added, and
  each attempt's assumptions.
- **BREAKING** `ba0918-iterate` — the implementer hands back only for a file outside the
  enumeration or a contradiction with the specification, and the fixer only for the latter; a
  request found to read two ways, or a missing design judgment, during implementation is taken as
  a provisional answer and reported. A request that reads two ways at the judgment still stops at
  condition 1. Iterate takes cycle's review items input, and since each start sets a new
  comparison base, each start may try cycle's assumption check once.
- **BREAKING** `ba0918-review` — the `human_judgment` action is gone; actions are `auto_fix`,
  `fix_and_verify` and `record_only`. A finding whose fix needs a judgment about meaning carries a
  provisional answer (the answer and the person's word that would overturn it) and is fixed in the
  loop. A rule or section with no specification behind it is a deletion finding when the diff
  added it silently, left alone when the caller lists it as a provisional answer, and `record_only`
  when it predates the diff. Reviews take optional review items, and the Skill profile's
  `critical` now reads as bypassing a case that stops the person or changing approved content.
- The workflow skills are trimmed of redundant, duplicated and low-effect instructions; what they
  instruct does not change. Descriptions say when to use each skill and leave how it works to the
  body. The evidence conditions live only in `ba0918-review`'s `references/oracle-evidence.md`;
  `ba0918-brainstorm` and `ba0918-plan` read them there by name. `ba0918-using-workflow` and the
  README's skill list use the new wording for the cases that stop the person and for implement.
  `ba0918-review` moves the optional-seat procedure to `references/optional-seats.md`, read
  only when the person lists seats; `ba0918-cycle` builds reviewer prompts by pointing at the
  review skill's reviewer setup instead of restating it; `ba0918-iterate` leaves the resume rules
  it shares with cycle to cycle's body.

## [0.8.0] - 2026-09-27

### Changed

- **BREAKING** `ba0918-review` — a full review, or a direct call, adds optional seats: reviewers
  on the quality perspective run by other models through launch means listed in the person's
  user-scope instructions. With no list nothing changes. Each seat runs in a throwaway copy of
  the worktree, is marked absent without retry when it fails, and its findings are merged like
  any other reviewer's; the report says which seats attended.
- **BREAKING** `ba0918-cycle` — takes the person's seat choice as an optional input and launches
  the optional seats itself at each full review, never at a diff review; an absent seat is not a
  failed review, and the terminal report lists attendance. `ba0918-iterate` inherits this as
  cycle's fifth optional input.

## [0.7.0] - 2026-09-24

### Changed

- **BREAKING** `ba0918-implement` — before handing back a design decision, checks whether a
  throwaway run in the worktree would answer it; such a question is a fact, settled by the smallest
  probe kept out of the commits, and only what the specification should mean is handed back.
- **BREAKING** `ba0918-cycle` — the fixer contract carries the same probe rule, and so does
  `ba0918-iterate`'s implementer, which uses that contract. When a finding is still present after
  a fix, the fixer receives that fix's commits and, before changing code, tests the premise that
  fix assumed; its return adds the premise with the command and output.

## [0.6.0] - 2026-09-24

### Changed

- **BREAKING** `ba0918-brainstorm` — splits specifications by responsibility and keeps each fact
  in one place, referring to others by Markdown link. One session may change several
  specifications and returns the list of paths it changed. Before writing it searches for the
  same fact and rereads the specifications that link to any heading it changes; past a 300-line
  guide it checks for mixed responsibilities. The finishing review sees only the changed
  specifications and those one link away.
- **BREAKING** `ba0918-plan` — takes the paths of several committed specifications, never
  traversing from an index. It may read the specifications they link to, one link deep, lists
  every one its steps rest on, and references them by Markdown link and heading.
- **BREAKING** `ba0918-cycle` — reads the specification paths the plan lists, one or more, and
  hands only those to review as the counterpart, never an index or an unrelated specification.
- **BREAKING** `ba0918-iterate` — takes several specification paths to match against, never an
  index. When none is given, whoever judges finds every specification covering the files to
  change, indexes not counted.

## [0.5.0] - 2026-09-20

### Changed

- **BREAKING** `ba0918-using-workflow` — decides how much of the workflow runs as well as where
  it starts. No station is added by default; adding one needs a one-line reason stated before
  acting, and the entry table gains a first row for editing directly. Carries the reasons for
  each station, the three things never traded away, and the four signs of outside reach.
- **BREAKING** `ba0918-review` — launches one reviewer by default, adding a conformance reviewer
  only when a counterpart exists and no machine check sees the match. Two reviewers are no longer
  the default, and whether a review runs at all is the caller's gate — interdependent change sites
  that let the implementation contradict itself — which cycle's first full review has already passed.
- **BREAKING** `ba0918-cycle` — runs a second full review only when a fix could spread beyond
  where it was made, and delegates nothing the caller's reason did not name.
- **BREAKING** `ba0918-iterate` — judges the four small-task conditions in the main session,
  delegating a judge only when the impact enumeration cannot be closed, and implements in the
  main session when delegated implementation was not named.
- **BREAKING** `ba0918-plan` — reviews the plan only when its steps can contradict each other.
- **BREAKING** `ba0918-brainstorm` — reviews the specification only when its requirements can
  contradict each other.

## [0.4.0] - 2026-09-03

### Changed

- **BREAKING** `ba0918-brainstorm` — asks where non-product requirements belong, rejects or
  reclassifies unverifiable requirements, and carries the versioned evidence conditions.
- **BREAKING** `ba0918-plan` — names only tests that qualify as evidence, avoids tests for
  already-established conditions, returns unverifiable requirements, and carries the versioned
  evidence conditions.
- **BREAKING** `ba0918-implement` — no longer invents tests that validate verification, and
  proves deletion findings by running the existing checks after removal.
- **BREAKING** `ba0918-cycle` — mechanically finalizes reviewer proposals before fixes, stops
  when visible findings cease to shrink, and supplies reviewers and fixers with the complete
  rules and evidence needed for their delegated work.
- **BREAKING** `ba0918-iterate` — follows cycle's expanded no-progress ending and its complete
  reviewer and fixer delegation rules through the cycle skill it reads.
- **BREAKING** `ba0918-review` — checks conformance in both directions, proposes deleting
  verification that does not qualify as evidence, carries the versioned evidence conditions, and
  requires every reviewer prompt to carry both-way conformance and the complete finding rules.

## [0.3.0] - 2026-09-01

### Added

- `ba0918-using-workflow` — decides which skill a new request enters from: a small task goes
  to iterate, a medium-or-larger change to brainstorm (or to plan then cycle when a
  specification exists), and an unexplained defect or a question needing file reading to
  investigate. Questions answerable in conversation and chat are answered directly instead of
  being routed. Written to stay resident and be read every turn; how to keep it resident is in
  the README.

## [0.2.0] - 2026-09-01

### Changed

- **BREAKING** `ba0918-cycle` — the loop ends after the second full review: its visible findings
  go through one more diff loop and the cycle converges. There is no third full review, and ending 3
  no longer counts consecutive full reviews. The full review now receives the findings that will not
  be fixed (open `record_only` / `human_judgment`, closed `accepted`) as known and does not raise
  them again. Resume rules are stated: round numbers continue from the inherited maximum, ending 3's
  streak resets at a new start and continues through "run more", and "run more" re-enters at
  implement when untraced plan steps remain.
- **BREAKING** `ba0918-review` — a rewording that leaves the reader's meaning unchanged is no longer
  a finding, not even `info`; `info` is reserved for changes that alter how the text is read. Full
  reviews receive the known findings.
- **BREAKING** `ba0918-iterate` — ending 3's streak no longer counts consecutive full reviews,
  following cycle; its resume rules are now cycle's own rather than an exception. At the decision
  on the judge's verdict, a test file the implementer needs test-first but the enumeration lacks
  is added to the enumeration, and the person-set round-trip limit counts this run's reviews from
  when it was set — both now stated in the specification.
- **BREAKING** `ba0918-investigate` — the brainstorm row of the recommendation table now applies
  to medium-or-larger changes with no specification, so a small task without one goes to iterate;
  fix options are counted per problem, not per report; and the read-only guarantee copied into
  subagent prompts carries the conditions for running tests.

### Fixed

- README — the `gh skill install` command now passes `--all`; without it the command prompts for
  a skill selection and installs nothing when no terminal is attached.

## [0.1.0] - 2026-08-31

### Added

- `ba0918-brainstorm` — interviews the person in numbered question rounds, each question
  carrying a recommended answer, defines terms and boundary scenarios on the spot, and writes
  the specification once shared understanding is complete. The specification goes through an
  adversarial review and a staged approval before it is handed on.
- `ba0918-plan` — turns an approved specification into one Markdown plan that an implementer
  with no prior context can execute. Steps reference specification sections instead of copying
  them, and each step names its completion evidence and its stop conditions.
- `ba0918-cycle` — a small orchestrator that takes a plan and a branch, delegates
  implementation, review and fixing to separate-context agents, and loops full review → diff
  loop → full review until the findings converge, then hands the result to the person once.
- `ba0918-implement` — executes a plan step by step, test-first for code, committing one
  concern at a time, and hands back instead of guessing when a design decision is missing.
- `ba0918-review` — adversarial review of a diff or a document set by separate-context
  reviewers that return findings as JSON and never edit. Called by cycle inside its loop, and
  callable on its own for a codebase diagnosis or a full review.
- `ba0918-iterate` — an entry point beside the workflow for a task too small to need a
  specification or a plan: a separate-context judge proposes whether the request is small,
  the skill decides, and cycle's loop then runs on the request; anything bigger is turned away
  with the next skill to call.
- `ba0918-investigate` — read-only investigation from a symptom or a question to the direct
  cause, the root cause, the impact and whether tests cover it, reported with fix options and
  without changing a file.
- Install routes for Claude Code and Codex CLI (plugin marketplace), OpenCode (plugin), APM
  (package manager), and `gh skill` / `npx skills` (copy).

[Unreleased]: https://github.com/ba0918/agentic-workflow/compare/v0.17.0...HEAD
[0.17.0]: https://github.com/ba0918/agentic-workflow/compare/v0.16.0...v0.17.0
[0.16.0]: https://github.com/ba0918/agentic-workflow/compare/v0.15.0...v0.16.0
[0.15.0]: https://github.com/ba0918/agentic-workflow/compare/v0.14.0...v0.15.0
[0.14.0]: https://github.com/ba0918/agentic-workflow/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/ba0918/agentic-workflow/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/ba0918/agentic-workflow/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/ba0918/agentic-workflow/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/ba0918/agentic-workflow/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/ba0918/agentic-workflow/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/ba0918/agentic-workflow/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/ba0918/agentic-workflow/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/ba0918/agentic-workflow/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/ba0918/agentic-workflow/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/ba0918/agentic-workflow/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/ba0918/agentic-workflow/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/ba0918/agentic-workflow/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/ba0918/agentic-workflow/releases/tag/v0.1.0

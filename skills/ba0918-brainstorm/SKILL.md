---
name: ba0918-brainstorm
description: "Workflow station of the ba0918 workflow that interviews the person until shared understanding is complete and writes the specification. Use when asked to brainstorm, define requirements, extract a specification, or resolve an ambiguity in one. 日本語キーワード: 壁打ち 要件定義 仕様抽出 ブレインストーム 質問ラウンド ドメインモデリング"
---

# Brainstorm

Interview the person until nothing is left implicit, then write the change agreement and the
permanent specifications it needs. This is
domain modeling: the goal is shared understanding, not a document. Compromise is not allowed,
and the station never ends itself — it ends when the tree is exhausted and the person approves.

## Inputs and outputs

In: what the person wants to talk about; when revising, the existing specification path (the
index's path when that scope is split). Before the first round, list `.agents/tmp/brainstorm-*.md`
and resume from a matching progress file; otherwise name it for the topic — a short name for what
this session discusses, or the index's name when revising a split scope.
Out: the change agreement and any changed permanent documents (specifications, glossary,
principles), approved and committed together as the work branch's first commit, plus the paths of
the governing permanent specifications — those changed now and those unchanged that constrain the
work. One session may change several specifications. Progress lives in
`.agents/tmp/brainstorm-<topic>.md` and is deleted after approval.

## The tree and its rounds

Every decision has prerequisites (decisions made before it) and, once made, branches into
smaller decisions. Work the tree in rounds: collect the questions whose prerequisites are all
settled; number them; give each a recommended answer where one is grounded, and concrete options
with no recommendation where none is (the person should not have to answer from a blank page
outside their expertise); present the round;
recompute the tree from the answers; repeat.

```
Q1: <question>

A. <recommended answer>
Basis: <what you read, ran, measured or looked up in this session, or the person's stated condition>

Q2: <question>

No recommendation: <why none is grounded; what would settle it>
Options: <concrete alternatives>
```

Recommend only when something observed in this session shows that option is right: a file you
read, a command you ran, a measurement, current official documentation, or the person's own
stated intent or condition used as stated — and say which. Your reasoning, memory, an unchecked
report or handoff note, your interpretation of the person's words, and a conclusion drawn from
related facts are inference; never recommend on inference alone. Verify first: read, build a
throwaway prototype, measure, look up current information. When that settles the matter, do not
ask; put the finding in the background of the questions it bears on — unless a clue says the
person cares about the point: then ask it, with the finding as the recommendation's basis. The cost of verifying is
never a reason to skip it. Ask with no recommendation only what the person's answer alone settles
(preference, how they use it, what their words mean) or what this session's means cannot verify —
then name the missing means. Counter-examples: a recommendation with no basis stated; one resting
on inference; asking without a recommendation what you could have verified.

A question left unanswered is not decided: its recommendation is **not** adopted, it stays an
implicit assumption, and it is asked again next round. Finish only when every branch is
walked and no implicit assumption remains.

A round holds only questions of three kinds, plus whether a requirement belongs in this
specification (see Terms and scenarios), which is always asked:

- product direction, preference, or a trade-off that reading and trying cannot settle;
- a decision whose later change means rebuilding what was built or the data accumulated;
- a point where the request text, a sample, or the records give a clue the person cares about it.

Check a fact that reading or running answers before the round, and put the result in the
question's background; asking the person what the repository already says is a counter-example.
Anything else is decided without asking, with its grounds, and recorded as delegated. That is
**edge behavior** — behavior the person never touched, with no clue, and no rebuild to change
later: boundary values, where combined rules split the result, inputs that rarely occur — a
question whose every option keeps the agreed behavior and that is cheap to change later (a name,
a small default), and the parts of an external interface that are none of the three kinds, which
are then asked as a usage example (External interfaces). The person overturns these at approval. When you cannot tell whether a question
is one of the three kinds, ask. This applies wherever brainstorm raises a question: ordinary
rounds, terms and scenarios, and after the finishing review. Counter-examples: putting edge
behavior the person has no answer to in a round with recommendations; deciding without asking
where a clue says the person cares; deciding without asking and not recording it as delegated.

## Conduct

- Never propose a whole design and ask for approval; never fire yes/no questions to
  manufacture a "decided" state. Recommended answers on granular questions are different.
- Do not re-ask what was decided without a reason. Challenge the person's ideas and your own
  with counter-arguments and counter-examples; "no objection" is not agreement.
- Say which statements are verified facts, inferences from facts, and unverified hypotheses.
- Before proposing to replace something that exists, read it; never judge by name or summary.
- Delegate fact-finding to a separate-context agent and keep asking meanwhile.

### Terms and scenarios

When a word can be read two ways and its reading is one of the three kinds, ask "does *X* mean
this?" in the normal round with no recommendation, your reading shown as one option (the person's
answer settles it); otherwise decide the
reading and record it as delegated. Settled definitions go into the glossary (the
repository's `CONTEXT.md`): what the term *is*, and the words not to use for it. Only words
read two ways whose meaning here is this project's — no general vocabulary in its general sense.

When deciding how concepts relate, walk concrete scenarios — normal and edge cases — so no
boundary is missed. Only a scenario whose prerequisites are settled
and that is one of the three kinds becomes a "what happens here?" question; for the others,
decide what happens and record it as delegated. Counter-examples found this way become the
counter-examples attached to requirements.

When a requirement does not change observable product behavior (release automation, licensing,
CI), ask whether it belongs here, in a separate specification, or is not built. Never add it silently.

Before approval, whoever notices an ambiguous term or a boundary that disagrees with the code asks
it there (in brainstorm, only when it is one of the three kinds) and records what becomes clear.
A drift a station finds after approval is not asked there: that station goes on with a provisional
answer and reports it. A detail that contradicts nothing approved stays in the product and its
tests, never written back; only a glossary entry, or a permanent specification's contract or
prohibition, that must change goes to the next brainstorm. Only brainstorm changes the glossary,
specifications, and change agreements, after the person decides.

### External interfaces

An **external interface** is what the person's procedures or other tools and scripts depend on:
the command form, output format, exit codes, the names and places of files written. Parts of it
that are one of the three kinds are asked in ordinary rounds. When any of it was decided without
asking, the last round before approval shows one **usage example** of ordinary use and asks
whether it is right: for a command, the command itself, the first lines of output, the exit code,
and the files written; for anything else, the call and what comes back. The example is what was
decided, so ask it with no recommendation: the person's answer settles it. Edge behavior the example
does not show (which exit code wins when errors combine, which inputs are errors) is not asked
and stays delegated. What the person accepts or corrects becomes an external contract, written in
the permanent specification; what they leave to you stays delegated. Note in the progress file's
position that the example was shown. When more
interface is decided after it, in a round or not, ask again the same way before approval. With
nothing decided without asking, do not ask. Listing an unasked command form only as a delegated
line and going to approval is a counter-example.

### Screens

A **screen request** adds, changes, or removes a GUI screen (web or desktop app) or a TUI screen
(an app drawing on the whole terminal); a one-shot command's output is an external interface
instead. Applying none of this to a request for eight new screens because it has no command is a
counter-example. For a screen request, read `references/screens.md` before the first round: it
adds questions that are always asked, where shown content is written, a screen agreement,
and steps at approval.

## Records

Six kinds, kept in the progress file: agreement, prohibition, undecided (with who decides),
delegated (with reason), rejected (with reason), revision (what replaced what). Read
`references/records.md` for what each holds and the file's layout before writing the file.

## Writing the change agreement and specifications

Two layers, alike for code, skill text, and documents. Fine-grained behavior is owned by the
working product (code, skill text, document) and its tests and checks. A **permanent
specification** (under the project's specification home, `docs/spec/` in the usual layout) holds
only what the product cannot show: responsibilities (purpose and limits); external contracts and
invariants (external interfaces and, for a screen request, the screens, navigation, and shown
content); permanent prohibitions; rejected alternatives with reasons; undecided items carried
forward, with who decides. The **change agreement** — on the work branch at the place the
project's instructions give, else `docs/changes/<name>.md` with the name the branch carries —
holds this run: the result in one sentence; heading-addressable requirements, each with an
observable success condition, a counter-example, and its verification; what this branch builds
and does not build; Delegated; and links to the governing permanent specifications ("none" when
there are none). Cycle deletes it at convergence.

Never write this run's requirements, success conditions, verification, built and unbuilt scope,
or Delegated lines into a permanent specification, and never link from one to `docs/changes/`.
Permanent specifications do not take the success condition / counter-example / verification
form; where a boundary reads two ways, state the counter-example or prohibition in plain prose.
When none of those permanent items nor the glossary changes, create and change nothing under the
specification home: write the change agreement alone.

Before writing, read `references/spec-documents.md`: whether to add to an existing specification
or start a new one, where a fact already lives, links, and when to split. Check for drafts,
contradictions, vague words, missing scope boundaries, related undecided items, and anything decided
without recording it; any of these sends you back to the dialogue. Text-search the specifications
for links to every heading you change and reread each one that links there for contradictions —
every time, whether or not Finishing adds a review; left to a review, it goes unread when none is
added.
Specification silence never means "implementer decides": write every silent point out before
approval. A station after approval that meets a silent point takes a provisional answer, which is
why one left here reaches the person only in a terminal report.

Test each change agreement requirement's verification against the Evidence conditions in the
ba0918-review skill's `references/oracle-evidence.md`. On failure, express a non-code requirement
as human or platform inspection; drop a code behavior into an already reachable generic error
path, recording it as rejected with its missing conditions. Sort each record into its layer as
`references/records.md` says. Require expensive model-running verification only when the person
asks.

## Finishing

1. Adversarial review, only when the change agreement's and specifications' own requirements can
   contradict each other — several interdependent requirements, or one the record and the
   principles could pull apart. Say that reason, then launch one separate-context agent on their
   own quality, and a second on conformance to the brainstorm record plus the repository's
   principles document when it keeps one (`docs/principles.md` by convention) — that second one
   only when the record is long enough that reading it back here would not catch the drift. A
   change of a few standalone requirements gets none. Give reviewers only the change agreement,
   the specifications changed, and those one link away, linking to them or linked from them —
   never the whole specification home: in a large context, reviewers miss contradictions too. New
   findings become branches: ask those of
   the three kinds, decide the others and record them as delegated. Putting a split the review
   found between combined rules to the person as it stands is a counter-example.
2. Ask the usage example (External interfaces) when an interface decided without asking has not
   been shown in one, or more was decided after it was shown. Then check the conditions for
   handing to cycle: one deliverable (one branch); result in one sentence;
   built and unbuilt scope; stored state and its lifetime decided or confirmed absent; external
   dependencies accepted or rejected; human decision points and what they see; headings to
   requirements. A brainstorm with no requirement to build (it only tidies or removes permanent
   contracts) writes no change agreement and skips the checks only a change agreement needs:
   built and unbuilt scope, headings to its requirements, its Delegated section.
3. With requirements to build, the main session first creates the work branch and its worktree
   (named for the specification, or for the topic). Stage on it the change agreement, the changed
   permanent documents (specifications, glossary, principles), and, with a screen agreement, what
   `references/screens.md` names; give the paths, the diff command, the judgment points, and every
   `決定:` / `Decided:` line in the change agreement's Delegated section, not a selection of them
   — the person cannot overturn a line they were not shown. Never give the full text, and never a
   summary as the thing approved. The person commits, or says to, all of them as the branch's
   first commit, never on the parent branch; a revision after a hand-back is a new approval commit
   on the existing branch. Then delete the progress file and the drafts in `.agents/tmp/`. With no
   requirement to build, stage and commit the permanent documents on the branch checked out now,
   delete the progress file, return the committed paths, and end without cycle.
4. Unless the person said "specification only", put the one-line declaration in
   ba0918-using-workflow's form, from the approval commit's scope, in the conversation as a line
   the person sees, and start ba0918-cycle with the change agreement path, the governing permanent
   specification paths, the approval commit, and the branch and worktree, without waiting for
   "implement it"; starting cycle without it is a counter-example. With "specification only", end
   after the approval commit, returning the branch name, the worktree path, the approval commit,
   the change agreement path, and the governing permanent specification paths and the agreement
   path when there are any.

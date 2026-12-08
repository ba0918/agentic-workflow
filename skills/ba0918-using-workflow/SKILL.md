---
name: ba0918-using-workflow
description: "Entry decider beside the ba0918 workflow: names the skill a new request starts from and how much of the workflow runs; questions and chat are answered directly, not routed. Use when asked where to start, which skill to use, how much review a change needs, or to decide the entry point. 日本語キーワード: どこから始めるか 入口を決めて どの skill から 入口 使い分け ルーティング レビューは要るか 工程を減らす"
---

# Using the workflow

Apply this to each new request once it is loaded, before starting the work.
Decide the entry and how much of the workflow runs. Do not start the work itself.

## What gets routed

Routed: building or changing something, a defect whose cause is unknown, and a question that
cannot be answered without reading or searching files. A question answerable from the
conversation, and chat, are answered directly — opening such an answer with a proposal to start
ba0918-brainstorm is a counter-example. Committing, releasing and the like follow the
environment's own rules. The boundary is the need to read.

## Add nothing by default

Each station — brainstorm, delegated implementation, the small-task judgment, review, the
loop — costs a separate-context agent that re-reads the repository. None is added by default;
adding one needs a reason; a plan is never declared here, as cycle decides on one itself. Put
the line below in the conversation, as a line the person sees, before acting: in the response
text, never only in internal reasoning, which the person does not see. Acting without it, or
showing it after editing, is a counter-example. The person overrides it; never wait for
approval.

```
outside reach · interdependent change sites · what would notice a mistake → stations added
```

| Station | Added when |
|---|---|
| brainstorm | a medium-or-larger change (a specification decision, or impact that cannot be read), no grounds to judge by, or the request reads two ways and one or two exchanges cannot settle it; a change to the screen list or the navigation between screens is one, and so is a change contradicting a shown-content requirement (what the specification says a screen shows: wording, data, order, the condition for showing it) |
| delegated implementation | enough volume to pollute this session's context |
| review | several interdependent change sites, so the implementation can contradict itself |
| the loop | a fix can spread beyond where it was made |

Reviewers are one per perspective: one, or two when a change agreement or specification must be
matched and no machine check sees that match. A single site, independent changes, and mistakes a
machine check
catches all take zero. Several interdependent change sites stay the line's only reason for
review. Apart from the line, ba0918-cycle launches a comparison reviewer itself when the working
branch holds a screen agreement.

Three things are never traded away, and machine checks or the cases that stop the person carry
all three, so none adds a station: secrets and credentials, and publishing, distribution or
version, go through the project's checks; irreversible, privileged and dangerous targets are one such case.
Apart from that comparison reviewer, review itself is never mandatory. With no machine check, add
a machine check when that costs less than the change; otherwise write "nothing would notice" in the line and go on — reviewers never
substitute for a missing check.

A review left out can be asked for afterwards: the line is also how the person notices none ran,
and ba0918-review called directly, or another ba0918-iterate run on the same branch, adds it then.

Outside reach shows in four signs: a publishing, distribution or version declaration;
credentials or secrets; reaching outside (network, deploy, migration); a deletion whose users
cannot be enumerated. A fifth needs a real incident behind it.

## The entry table

| Request | Entry |
|---|---|
| The line added no station | this session edits directly |
| A small task where the line adds review | ba0918-iterate |
| A medium-or-larger change, no grounds to judge by, or one that reads two ways | ba0918-brainstorm |
| An approved change agreement on a work branch, or an approved specification with requirements not yet implemented | ba0918-cycle |
| A defect whose cause is unknown, or a question needing reading or searching | ba0918-investigate |

- Rows 2 and 3 fire only for the station the line named: review for row 2 (several
  interdependent change sites, or the person asking for a reviewed loop, which overrides the
  line), brainstorm for row 3. Row 4 fires on an approved change agreement on a work branch, or an
  approved specification with requirements not yet implemented, even when the line adds nothing,
  and row 5 on a defect whose cause is unknown or a question needing reading or searching,
  whatever the line says; checking that a finished change works as expected is ba0918-review's
  diagnosis, not ba0918-investigate.
- Small task: ba0918-iterate's own definition; an unreadable impact or a specification decision
  makes a change medium or larger. A small task whose line adds no review never enters
  ba0918-iterate: this session edits directly, delegating implementation only for volume. A bare
  "fix it" leaves the person the path of this session fixing it directly. "Make the error message
  clearer" with no wording given reads two ways: ba0918-brainstorm, not a small task.
- Specification: a direct edit, like a small task, never changes it: only brainstorm does; a
  layout or appearance change made as specified does not write the position or colour there
  either. Changing, as a direct edit, wording a shown-content requirement states ("Check" on rows
  with a missed clock-in) is a counter-example. A request to change a specification goes to
  ba0918-brainstorm with its path.
- ba0918-cycle: entered from an approved change agreement (or specification), it runs no review
  when the line adds none, converging on the success conditions alone — with a screen agreement on
  the branch, only the comparison reviewer. Before starting it, after an approval or when the
  person calls it directly, state the line from the approval commit's scope; starting cycle
  without it is a counter-example. A medium-or-larger change gets a change agreement (and a
  permanent specification when one is needed) from ba0918-brainstorm first: cycle's scope is the
  change agreement, or the specification headings the approval commit changed, so one with
  neither never enters cycle.
- Defects: one sent to ba0918-investigate continues from its report's recommended next action,
  which names the next entry. One whose place and change are clear from the start and that meets
  the small-task definition skips ba0918-investigate and enters by the first or second row.

## Go on without asking

This holds for every request, including work that adds no station and this session's direct
edits. Ask only just before an irreversible, privileged, or dangerous operation, on a spreading
accident, or about direction, preference, or a trade-off that reading and trying cannot settle.
Fix a problem whose fix is obvious without asking; read to learn a fact; try to learn what a run
shows. Fix unasked only the requested target and what you changed this time. A problem outside
that is neither fixed nor asked about: report it once, in the final report. Rewording a function,
you find another function in the same file passing input straight into SQL: report it. The same
problem in a function you added this time: fix it without asking.

## Exceptions

An approved change agreement (or an approved specification with requirements not yet
implemented), or work with in-progress records, is not rewound; it enters from where it left off,
and its skill's resume rules own the records. "Implement it" on a work branch or specification left
at "specification only" is ba0918-cycle — implementing by hand there is a counter-example. A skill
outside the table fires on its own
description.

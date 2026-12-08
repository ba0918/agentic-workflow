---
name: ba0918-plan
description: "Workflow station of the ba0918 workflow that turns approved specifications (one or several) into one Markdown plan an implementer with no prior context can execute, called by ba0918-cycle or directly by a person. Use when cycle delegates a plan, or when asked to write or revise a ba0918 plan from specifications. 日本語キーワード: 実装計画 手順書 計画を立てる 仕様から計画"
---

# Plan

Write the implementation plan for an approved change agreement (or specifications). The reader is
an LLM that knows nothing of this conversation; it gets the plan path, the repository, and nothing
else. Anything the reader cannot recover from those must be in the plan.

ba0918-cycle calls this skill only when it decides a plan is needed; a person may also call it
directly.

## Inputs and outputs

In: the committed change agreement path (or, when the branch holds none, the path of a committed
specification with requirements not yet built) and the governing permanent specification paths,
one or several (uncommitted means unapproved — stop and say so), the scope when given (plan only
its requirements), the work branch, and its worktree path; for a rewrite, also the existing plan
path and the reason given (a hand-back reason, or a
replaced assumption with its replacement), and the plan is revised to answer it. Never traverse from an index. You may read the specifications
they link to, one link deep; list every one a step rests on in the plan, linked ones included.
Out: one Markdown file, `docs/plans/<name>.md`, committed on the work branch, where `<name>` is
the name the branch carries; return its path, the provisional answers the plan chose, each with
what was chosen, why, where the evidence is (a file and line, or a command with a summary of its
output), and its overturn condition, and the requirements returned as unverified (see
**Boundaries**), each with how a person can confirm it or a check that could be added.

## What a plan is

Written in plain language, one file, no machine-oriented sections. It **references** the
specifications by Markdown link and section heading and never copies specification text: copies
drift, and the implementer must read the sections anyway. What the plan adds is what only this
plan knows — why this order, why these files, where to stop.

The plan-level sections and the fields every step carries are in `references/step-template.md`;
read it before writing.

## Boundaries

- A choice may be left to the implementer only if every option leaves the approved behavior
  unchanged. A line in the change agreement's Delegated section (without one, the specification's)
  that starts with `決定:` or `Decided:` is behavior brainstorm decided without asking, never such
  a choice: plan it like a requirement. When a step needs a judgment nothing approved makes — a new
  input kind, an
  acceptance boundary, error handling — write the answer with the strongest grounds into the plan
  as a provisional answer, list it with its overturn condition (what the person would say to
  overturn it) in the plan's list of provisional answers, and return it to the caller: cycle puts
  it in the terminal report, so do not send it back to brainstorm and wait. Deciding one silently,
  off that list, is a counter-example.
- A requirement with no qualifying test that the change agreement (or specification) does not
  declare as human or platform inspection is a gap in it: do not stop, and do not make up its
  verification in the plan. Return its success condition as unverified, with how a person can
  confirm it or a check that could be added.
- A human check inside a step is written as an ordinary sentence in that step, and only for an
  irreversible operation, a privileged operation, or a dangerous target. A judgment the plan does
  not settle is the implementer's to take as a provisional answer; it hands back only for a
  contradiction with approved content — the change agreement, a specification, the screen
  agreement — (to brainstorm) or with the plan (to cycle). Acceptance of the result belongs to the
  end of
  the cycle.
- When neither the project's instructions nor the ecosystem's standard tool fixes a test
  command, decide it here.

## Finishing

1. Self-check against `references/step-template.md`: every step has all fields; every referenced
   heading exists in its specification; every judgment the specification does not make is a
   provisional answer in the plan's list.
2. Adversarial review, only when the plan's own decisions can contradict each other — steps that
   depend on one another, or one specification heading driving several steps. Say that reason,
   then launch one separate-context agent on the plan's own quality, and a second against the
   change agreement and specifications only when the match is one no check can make. A plan whose
   steps stand alone
   gets none. Fix every finding, including those that need a decision; do not ask the person about
   them. Put each decision taken, with its overturn condition, in the plan's list of provisional
   answers. Only a finding whose fix would contradict approved content (the change agreement, a
   specification, the screen agreement) is not fixed in the plan: hand it back to brainstorm.
3. Stage only the plan, commit it on the work branch, and return the path, the provisional
   answers, and the unverified requirements. Showing it to the person and waiting for approval is a counter-example.

Cycle deletes the plan in a commit when the run converges; the plan stays readable in git
history. Do not delete it yourself.

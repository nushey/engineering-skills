---
name: deliver
description: >
  Use only when the user invokes "/deliver" or explicitly asks to run the
  deliver skill by name. Take a feature from idea to reviewed implementation.
  Refine unclear ideas with sharp-me, get approval for the plan, run implement
  with one commit per task, run verify and code-review, and fix findings in
  up to three rounds. No registered subagent roles are required.
---

# Deliver

Run Setup, Refine, Plan, Execute, Review, Fix loop, and Close in order.
Supply each skill with its inputs and follow its contract.

## Requirements

Before writing, confirm the project has a Git commit (`git rev-parse --verify HEAD`)
and can run both reviews in fresh, isolated contexts. Report any missing
requirement and stop. No registered subagent roles are required.

Follow applicable project instructions, including `AGENTS.md` when present.
Use existing code and tests to establish conventions where instructions are
silent. Never create or modify `AGENTS.md` as part of this flow.

## Setup

1. **Slug:** if the user names a `brief.md`, `diagnosis.md` or `design.md`, or one was
   produced earlier in this conversation, use its `.spec/` folder name.
   Otherwise derive a kebab-case slug from the request.
2. **Base commit (before the branch check):** persist the full hash under `## Base commit` in `.spec/<slug>/history.md`, creating the folder and history when needed without changing existing entries or `plan.md`.
   - If the history already records a base, reuse it on resume.
   - If the feature branch does not exist and no base is recorded, capture `git rev-parse HEAD` before creating the branch.
   - If the feature branch exists without a recorded base, ask the user for an explicit local commit or ref. Resolve it with `git rev-parse --verify <ref>^{commit}` and require `git merge-base --is-ancestor <hash> feature/<slug>` before recording it. Never infer the base from a remote, upstream, or first task commit.
3. **Branch check (before the resume check):** the feature branch is `feature/<slug>`. Uncommitted changes under `.spec/<slug>/` are this flow's own progress; any other uncommitted change is foreign. Never stash, reset, or discard anything yourself.
   - Already on `feature/<slug>` → continue.
   - On another branch with foreign changes → stop and ask the user to commit or stash them. Switching would carry them onto the feature branch.
   - On another branch otherwise → check out `feature/<slug>`, creating it if missing. If Git refuses, stop and report its error.
4. **Resume check:** if `.spec/<slug>/plan.md` exists, read it without
   rewriting it. Skip Refine and plan creation. Reuse approval only when the latest
   `Approved plan` entry in `history.md` matches the current plan hash
   (Plan, step 2). Otherwise request approval as in that step. Resume from
   the recorded state:
   - A task with an `SDD-Task: <slug>/task-<n>` commit is done. While any task
     is pending, pass only the pending tasks to Execute.
   - With no pending task, if the latest `## Review` entry records a fix round,
     that round has not been reviewed yet: resume it at Fix loop, step 4.
   - With no pending task and no open round, continue with Fix loop on the
     latest `## Review` entry when its `<end>` has no later change outside
     `.spec/<slug>/`, that is, when
     `git diff --quiet <end> HEAD -- . ':(exclude).spec/<slug>'` succeeds.
     Otherwise go to Review.

## Refine

Skip this step when `.spec/<slug>/` contains a `brief.md` or `diagnosis.md`, or
when the request already defines its outcome and scope. Otherwise load
`sharp-me` and have it save the brief to `.spec/<slug>/brief.md`. `sharp-me`
stops after the brief; that ends the skill, not this workflow: continue with Plan.

## Plan

1. Load `plan` and request a structured plan at `.spec/<slug>/plan.md`. It reads
   any brief, diagnosis or design in that folder, resolves blocking decisions with
   the user, writes the plan, and returns its summary.
2. Present the summary and ask the user to approve the plan. Apply the changes
   the user requests to `plan.md` and ask again. Do not execute until the user
   approves. Record `Approved plan: <hash>` in `history.md` using
   `git hash-object --no-filters .spec/<slug>/plan.md` for the version the
   user approved. Record agreed clarifications missing from the plan under
   `## Plan approval` in `history.md`, one `- Decisions: <clarification>` line
   each. On resume, read them from there. Pass agreed clarifications to every
   `implement` call.

## Execute

Let `implement` group the work and choose how to execute it. Honor the user's
explicit choices. Where configurable, select model and effort for each group
and review based on the work and its risks.

Run `implement` with these inputs:

- Plan path `.spec/<slug>/plan.md` and history path `.spec/<slug>/history.md`.
- Points: the pending tasks by plan number.
- Any user-specified execution mode and applicable model or effort choices.
- Commit policy: one commit per point, with point key `task-<n>`.
- Branch: `feature/<slug>`.
- The clarifications agreed when the user approved the plan.
- Run the project's full test suite on `feature/<slug>` after all groups'
  commits are present, when the suite exists and project rules allow it.

If `implement` reports a blocker, stop and pass it to the user verbatim.

## Review

1. Take `<end>` as the full hash of `HEAD` after execution.
2. Run the **Reviewer workflow** of `verify` and `code-review` in separate
   fresh contexts on the same `<base>..<end>` range. Give both reviewers the
   original request and applicable constraints. Give `verify` the approved `.spec/<slug>/plan.md`,
   `history.md` for agreed decisions, and all available original sources,
   including the ticket and supplied acceptance criteria. Ask it to check
   for requirements the plan omitted. When a prior `## Review` entry exists in
   `history.md`, pass each reviewer its prior report path and the fix range
   `<prev-end>..<end>` (taking `<prev-end>` from that entry) so it runs a scoped
   re-review. Keep the implementer's conclusions out of the review evidence.
   Both reports go to `.spec/<slug>/`. Relay reviewer questions to the user and
   return the answers to the reviewer.
3. Append this entry to `history.md`, numbering reviews from 1. Add the
   `Fix round` line only when Fix loop starts a round:

```markdown
## Review <k> — <YYYY-MM-DD>
- Range: <base>..<end>
- Acceptance: <Met, Not met, and Not verified counts>; <IDs not met or not verified>
- Code review: <finding counts by severity>; <IDs of Critical and High findings>
- Decisions: <finding ID> <one-line summary>: keep | align — <the user's reason>, for each business-decision finding
- Fix round: <r>/3 — <report file> <finding ID>: <one-line summary>, for each triggering finding
```

## Fix loop

First resolve acceptance findings marked `Established rule (<path:line>)` or
`Unagreed decision` at any severity. For each unresolved finding, show the
evidence and ask the user whether to keep the decision or align it with the
rule. Record the answers on the `Decisions` line of the latest `## Review`
entry. A kept decision is agreed and needs no fix.

A review triggers a fix round when the acceptance review marks a criterion
`Not met`, either review reports a Critical or High finding other than a kept
decision, or the user chose to align a decision. A `Not verified` criterion
triggers no round; report it at Close. When the latest review triggers no
round, go to Close. Otherwise:

1. Count the `Fix round` lines in `history.md`; the count persists across
   sessions. With 3 rounds recorded, start no fourth round: go to Close and
   report that the limit was reached.
2. If a triggering finding shows that the plan itself is wrong, stop and ask
   the user how to proceed. Never edit the plan.
3. Record the `Fix round` line on the latest `## Review` entry, where `<r>` is
   the next round number. Name each triggering finding by report file, ID, and
   a one-line summary: both reports number findings from `F-001`, and the next
   review overwrites them.
4. Load `implement` with one point: the findings that triggered round `<r>`,
   by ID and report path. Supply point key `fix-<r>`. Follow Execute for
   execution choices, remaining inputs, full-suite validation and blockers.
   Pass the user's answers on the `Decisions` line as clarifications.
5. Repeat Review, then this step.

## Close

1. If `git check-ignore -q .spec/<slug>` fails and `.spec/<slug>/` has
   uncommitted changes, stage only `.spec/<slug>/` and commit it with
   `docs(<slug>): record spec artifacts`.
2. Report to the user: the plan path, the commit per task and per fix round,
   the review results with their report paths, the fix rounds used, every
   `Not verified` criterion, every remaining finding, and any blocker.

No step pushes, opens or updates pull requests, merges, or modifies remotes.
Publishing is a separate action the user takes outside this workflow.

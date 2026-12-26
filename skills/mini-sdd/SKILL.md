---
name: mini-sdd
description: >
  Mini-SDD kit: a lean spec-driven flow for a defined feature, bug fix, or
  refactor. Triggered by "/mini-sdd". Chains the core skills in order:
  sdd-plan, user approval, grouped execution with sdd-implement committing
  each task, then sdd-acceptance-review and sdd-code-review. Reports the review
  findings without a fix loop; the user decides what follows. Needs no
  registered subagent roles.
---

# Mini-SDD

Run these steps in order: Setup, Plan, Group the tasks, Execute, Review, and
Close. This kit orders calls to the core skills and supplies their inputs; each
core skill keeps its own contract. It does not refine the idea or fix review
findings.

## Requirements

Before writing, confirm the project has a Git commit (`git rev-parse --verify HEAD`)
and can run both reviews in fresh, isolated contexts. Report any missing
requirement and stop. No registered subagent roles are required.

Follow applicable project instructions, including `AGENTS.md` when present.
Use existing code and tests to establish conventions where instructions are
silent. Never create or modify `AGENTS.md` as part of this flow.

## Setup

1. **Slug:** if the user names a `brief.md` or `diagnosis.md`, or one was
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
   rewriting it. Skip plan creation. Reuse approval only when the latest
   `Approved plan` entry in `history.md` matches the current plan hash
   (Plan, step 2). Otherwise request approval as in that step. Resume from
   the recorded state:
   - A task with an `SDD-Task: <slug>/task-<n>` commit is done. While any task
     is pending, group and execute only the pending tasks.
   - With no pending task, go to Close when the latest `## Review` entry's
     `<end>` has no later change outside `.spec/<slug>/`, that is, when
     `git diff --quiet <end> HEAD -- . ':(exclude).spec/<slug>'` succeeds.
     Otherwise go to Review.

## Plan

1. Load `sdd-plan` with `.spec/<slug>/plan.md` as the plan path. It reads any
   brief or diagnosis in that folder, resolves blocking decisions with the
   user, writes the plan, and returns its summary.
2. Present the summary and ask the user to approve the plan. Apply the changes
   the user requests to `plan.md` and ask again. Do not execute until the user
   approves. Record `Approved plan: <hash>` in `history.md` using
   `git hash-object --no-filters .spec/<slug>/plan.md` for the version the
   user approved. Save the agreed clarifications alongside it and pass them
   to each `sdd-implement` call, including on resume.

## Group the tasks

Load `sdd-implement` and apply **Group independent work** to pending tasks.
Choose how to execute each group based on complexity, available context and
the client's capabilities. Run independent groups in parallel when practical.
Where configurable, choose model and effort to suit the work and its risks,
including reviews. Honor the user's choices.

## Execute

Run `sdd-implement` with these inputs:

- Plan path `.spec/<slug>/plan.md` and history path `.spec/<slug>/history.md`.
- Points: the pending tasks by plan number, grouped as above.
- Execution mode and any model or effort choices for each group.
- Commit policy: one commit per point, with point key `task-<n>`.
- Branch: `feature/<slug>`.
- The clarifications agreed when the user approved the plan.
- Run the project's full test suite on `feature/<slug>` after all groups'
  commits are present, when the suite exists and project rules allow it.

If `sdd-implement` reports a blocker, stop and pass it to the user verbatim.

## Review

1. Take `<end>` as the full hash of `HEAD` after execution.
2. Load `sdd-acceptance-review` with `.spec/<slug>/plan.md` as the acceptance
   source and `<base>..<end>` as the target, and `sdd-code-review` on the same
   range. Both reports go to `.spec/<slug>/`.
3. Append this entry to `history.md`, numbering reviews from 1:

```markdown
## Review <k> — <YYYY-MM-DD>
- Range: <base>..<end>
- Acceptance: <Met, Not met, and Not verified counts>; <IDs not met or not verified>
- Code review: <finding counts by severity>; <IDs of Critical and High findings>
```

Do not fix the findings; report them at Close and let the user decide.

## Close

1. If `git check-ignore -q .spec/<slug>` fails and `.spec/<slug>/` has
   uncommitted changes, stage only `.spec/<slug>/` and commit it with
   `docs(<slug>): record spec artifacts`.
2. Report to the user: the plan path, the commit per task, the review results
   with their report paths, every `Not met` and `Not verified` criterion, every
   finding, and any blocker.

No step pushes, opens or updates pull requests, merges, or modifies remotes.
Publishing is a separate action the user takes outside this kit.

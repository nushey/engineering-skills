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

Load and apply `writing-agents` in this context before writing history entries
or delegation prompts.

## Requirements

Check before writing anything. If one is missing, stop and tell the user which:

- The project is a git repository with at least one commit
  (`git rev-parse --verify HEAD` succeeds).
- `AGENTS.md` exists at the project root. The user provides it; never create or
  modify it.
- The harness can delegate to an isolated subagent. `sdd-acceptance-review` and
  `sdd-code-review` run only in one.

No registered subagent roles are required.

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
   - On another branch with foreign changes → STOP and ask the user to commit or stash them; switching would carry them onto the feature branch.
   - On another branch otherwise → check out `feature/<slug>`, creating it if missing. If git refuses, STOP and report its error.
4. **Resume check:** if `.spec/<slug>/plan.md` exists, do not rewrite it: skip
   planning and ask the user to approve the existing plan (Plan, step 2). Then
   continue from the recorded state:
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
   approves. The clarifications agreed here go to every `sdd-implement` call;
   on resume, take them from `history.md`.

## Group the tasks

Load `sdd-implement` and apply **Group independent work** to pending tasks.
Run a single small group (a contained change touching few files) in the
current session. Otherwise use one isolated subagent per group, running
independent groups in parallel when supported.

## Choose model and effort

Choose each subagent's model and effort by level, never by model name:

- By default, the subagent inherits the session's model and effort.
- Use a lighter level only for mechanical groups: renames, configuration, documentation, or boilerplate that follows a reference.
- Raise the effort for groups with complex logic, concurrency, or data migrations.
- Reviews never run below the session's level.
- The user's instructions take precedence.
- If the harness does not let you set the subagent's model or effort, the subagent inherits the session's.

## Execute

Run `sdd-implement` with these inputs:

- Plan path `.spec/<slug>/plan.md` and history path `.spec/<slug>/history.md`.
- Points: the pending tasks by plan number, grouped as above.
- Execution mode: as decided above, with the chosen model and effort per group.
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

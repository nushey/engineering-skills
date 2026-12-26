---
name: implement
description: >
  Implement an existing plan in full or by selected points and verify the
  results against its acceptance criteria. Use when the user asks
  to execute a plan from a file or the conversation. Supports the current
  session or isolated subagents, keeps cumulative execution history, and
  commits only under a commit policy supplied by its invoker. Planning,
  design, debugging and refinement belong to plan, design, diagnose and sharp-me.
---

# implement

Follow the existing plan and the user's agreed clarifications. Resolve what is
needed to implement it, then execute the selected points. Do not write a new
plan or use the original as an execution log. Create commits only under a
commit policy supplied by the invoker (see **Commit policy**). Do not ask
whether to commit.

Own internal code decisions such as naming, data structures, helper extraction
and control flow. Follow project conventions without asking about these choices
or logging them as decisions.

Ask about unresolved decisions that affect scope, business rules, use cases,
data or schema, configuration, public contracts, new dependencies, architecture
or infrastructure. Reuse decisions settled by the plan, codebase or `design.md`.
Explain alternatives and your recommendation, wait for direction and record it
on `Decisions` in `history.md`. Mark it as assumed if asked to infer it.

## Invoked by another skill

A calling skill may supply the points, execution mode, commit policy, branch,
and agreed clarifications. Treat the supplied values as settled: do not ask the
user for them again, and prepare only what they leave open. Questions that
arise during preparation or execution go to the calling skill, which resolves
them with the user and relays the answer; record the resulting decisions in the
history. Report blockers to the calling skill.

## Commit policy

Only a calling skill supplies a commit policy:

- **None:** create no commits. This is the default, and the only policy when
  the user invokes this skill directly.
- **Per point:** one commit per selected point, on the branch the calling skill
  supplies, keyed by the point key it defines for each point, for example
  `task-<n>`. Follow **Commit each point**.

Commits requested by the source plan are not a commit policy. Never commit
`history.md`; the invoker commits it when its workflow requires.

## Prepare the execution

Read the supplied plan in full. Accept any format, from a file or the
conversation; no particular template, criterion IDs, or task numbering is
required. Identify the plan from the request and ask when its source is unclear.

Keep the plan and its history under `.spec/<plan-name>/` in the target workspace:

- For a plan already there, keep its original file and content.
- For an external file or a plan in the conversation, create the folder and
  save the supplied content as `plan.md`, without rewriting or expanding it.
- Read `history.md` if it exists. Otherwise create it for this execution.
  Reuse that same file across runs, preserving earlier entries and any other
  sections it contains.

Identify the requested points using the plan's labels or wording. If the
scope is unclear, ask whether to implement the whole plan or a selection.

Follow applicable project instructions when inspecting the affected area and
references. Check existing contracts and reusable implementations before
asking the user for facts the code already establishes.

When a selected point depends on unselected work, communicate that dependency
and agree with the user how to proceed before expanding the selection. The
`Tasks` lines of earlier run entries, and the `SDD-Task:` commits under a
per-point policy, establish what is already done.

Resolve blocking decisions before implementation. Start the run's history
entry with the selected points pending and the agreed clarifications.
Never edit the plan.

## Choose the execution mode

Honor the user's or caller's choice. Otherwise choose direct execution,
sequential delegation or parallel delegation based on complexity, task
independence, context needs, coordination cost and available capabilities.
For direct execution, follow **Implement, verify, and record** yourself.

### Group independent work

Identify dependencies and affected files from the plan and repository.
Use `Depends on` and `Files` when present. Keep tasks that change the same
path in plan order. Start a task only when its prerequisites are complete and
their changes are available to it. Tasks that share a completed prerequisite
can run together if they are otherwise independent.

Group related steps that must run in sequence, keeping plan order within a
group. Split at dependency boundaries where work can proceed independently
or a group exceeds one context. Keep independent groups separate.

### Isolated subagents

Use the available delegation mechanism. Honor the agreed execution mode and
commit policy. For parallel execution, run only ready, independent groups
with disjoint changes. For sequential execution, take ready groups in plan
order. On a blocker, start no further groups and report it to the caller.

The invoking agent coordinates the run. For parallel work:

- Only the invoking agent updates `history.md`. Give each developer its own
  assignment and access to the plan and history, including uncommitted content.
  Direct it to work in its assigned workspace and return the **Record** fields
  instead of writing history.
- Under **Per point**, check for existing task commits before dispatch.
  Delegate commits only with isolated Git indexes and a harness that preserves
  task commits on the supplied branch. Otherwise delegate edits without
  commits, one ready point per group at a time. Apply **Commit each point**
  yourself on the supplied branch using each point's reported files.
- Account for every result, including partial progress, before starting the
  next batch. Confirm the changes are present in the target workspace. Under
  **Per point**, verify exactly one commit per completed point by its trailer
  on the supplied branch and record that hash. Report missing changes or
  commits as blockers and keep the affected points pending.
- Each developer follows **Bootstrap** and verifies its own
  work. Run cross-group checks and any requested full suite yourself once
  all required changes are present.

No registered developer role is required. Pass each developer concrete values:

```text
Role: Developer executing this delegated request. Read the skill below and
implement the agreed points yourself; do not delegate again or ask the user
to choose the execution mode, points, or commit policy again.
Project root: <absolute path to the assigned workspace>
Skill path: <absolute path to this SKILL.md>
Plan path: <absolute path to the original or imported plan>
History: <absolute path and whether to update it or return the entry to the invoker>
Selected points: <this group's points, using the plan's labels or wording>
Agreed clarifications: <the decisions resolved with the user>
Relevant context: <reference paths and project constraints needed for execution>
Commits: <do not create commits | one commit per point, with each point's key>
Commit target: <supplied branch or assigned isolated checkout; omit for no commits>
Report destination: return the outcome and files changed per point to the invoking agent.
```

The delegated developer reads the plan and history and follows the implementation
workflow below. It does not repeat preparation choices or delegate recursively.
Questions discovered during implementation go to the invoking agent, which asks
the user, waits, and relays the answer. Include the decisions in the run entry.

If the user or caller required delegation and it is unavailable, report the
limitation and ask how to proceed. The invoking agent delivers the combined results.

## Implement, verify, and record

### Bootstrap

In the session that writes the code, load the required skills and refresh
the context for your assigned work before editing. Earlier reads during
planning or prior runs do not count. Check for drift against the plan. Use an equivalent
source when it supplies the same evidence and no specific tool is required.
Honor explicit requirements in project instructions and approved plans,
including existing plans that mandate particular tool calls. Report missing
required inputs as blockers. Record limitations from unavailable optional
references on the `Checks` line.

### Implement the points

Implement the agreed points following the plan, clarifications, and applicable
project rules. Use the existing architecture and referenced patterns. Keep work
within the selected scope; technical clarification does not authorize additional
features or unrelated refactors.

If implementation reveals a missing decision, contradiction, or dependency that
changes the agreed work, consult the user before continuing the affected work.
Record the agreement in the history instead of rewriting the plan.

### Commit each point

Under a per-point policy, before implementing each point, run
`git log --format=%H --grep='^SDD-Task: <plan-name>/<point-key>$'`. If it finds
exactly one commit, record its hash and skip the point; if it finds more than
one, stop and report a blocker.

After implementing each point under this policy:

1. Confirm the current branch matches the supplied branch. For a delegated
   commit in an isolated checkout, verify the assigned checkout instead.
   On mismatch, stop and report a blocker. Never switch branches, stash, or reset.
2. Stage only the files this point touched.
3. Commit with a conventional message scoped to `<plan-name>`, for example
   `feat(<plan-name>): <subject>`, ending with the trailer line
   `SDD-Task: <plan-name>/<point-key>`. Add no line attributing the work to an
   AI.
4. Verify that the commit landed by reading back its hash and subject. If it
   did not, for example because a hook rejected it, never report a hash: fix
   the cause, stage again, and create a new commit.
5. Record the point on this run's `Tasks` line as `<label> (<short hash>)`.

### Verify

Verify each selected outcome against its expected behavior. Use the plan's
`Verification` guidance or choose the smallest relevant executable check
when none is supplied. Run applicable `Post-implementation validations`.
Respect project restrictions, including build prohibitions. Never delete,
skip or weaken a test to make it pass. Change what a test asserts only when
the plan or an agreed decision changes that behavior.
Record checks and results on `Checks` and link evidence to each criterion on
`ACs`. Use each criterion's ID when present or quote its original wording
when it has no ID. Distinguish failures from missing evidence. Leave
unverified behavior explicit even when implementation is complete.

### Record

`history.md` is the only progress log. When assigned to return an entry, send
the fields below to the invoking agent and leave the file untouched. The
history writer appends one entry per run, preserving earlier entries and
omitting empty lines:

```markdown
## Run <n> — <YYYY-MM-DD> — implement
- Tasks: <plan label or wording> done, <plan label or wording> pending
- ACs: <ID or wording> met — <evidence>; <ID or wording> unverified — <why>
- Decisions: <durable decisions agreed with the user or marked assumed>
- Checks: <command or validation> → <result>
```

Update the entry as points complete, so a stopped run still shows what is done.
Mention blockers on the line they affect.

Finish with the plan and history paths, points completed with their commit
hashes when committed, verification results, and any pending decisions or
blockers.

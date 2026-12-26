---
name: plan
description: >
  Create a proportional implementation plan without writing code. Use when
  the user asks to plan a change, design an approach before coding, or break
  an epic into reviewable tasks. Uses a brief from sharp-me or a diagnosis
  from diagnose when available. Stop after the plan. Also loaded by
  other skills as their planner.
---

# plan

Define the intended outcome, constraints and evidence of success. You may
delegate independent read-only research. Write only the plan. Do not implement
code, create branches, commit or push.

## Modes

- **Standalone** (the user asks for a plan): adapt the format to the change. Save the plan to `.spec/<plan-name>/plan.md`, using a name that identifies the plan, then return its path and stop. Create the folder when needed.
- **Loaded by another skill** (the calling skill provides a plan path): write the structured plan from section 4 to that path and return control to the calling skill. Approval and execution belong to that skill.

## Inputs

A `brief.md` from `sharp-me` or a `diagnosis.md` from `diagnose` is input, not a plan. When the user names one, or one was produced earlier in this conversation, read it, reuse its settled decisions, and write `plan.md` in the same `.spec/<name>/` folder. If more than one could apply, ask which.

From a diagnosis, preserve the distinction between demonstrated causes, pending hypotheses, and missing evidence. Do not treat hypotheses as facts or approved decisions. Resolve missing evidence that blocks the plan with the user under section 2; do not reopen settled decisions. The plan fixes the demonstrated root cause at every affected point it lists. If an existing contract forces a symptom patch instead, raise it with the user before writing.

## 1. Research first

Before asking anything, read what answers questions for you:

1. Applicable project instructions, including `AGENTS.md` when present. Check conventions, testing setup, restrictions and required skills for affected paths.
2. The affected area only, with precise searches. Do not scan the whole repository.
3. Existing implementations to reuse or imitate: helpers, base classes, similar features already shipped. Note the dominant pattern of the module and plan inside it.
4. Current documentation when the change depends on a library or external system.

## 2. Ask only what changes the plan

Ask only about unresolved scope, behavior, acceptance criteria, contracts,
dependencies or architecture that research cannot settle. Leave internal choices
to the executor. Group independent questions in a brief round. When an answer
determines the direction, ask that question first and wait. Explain meaningful
tradeoffs and recommend an option when the evidence supports it.

- If the user names a file you did not read, read it before continuing.
- If the user says "just infer it", adopt your recommendations and record each one as an assumed decision in the plan.
- A plan is ready only when no blocking decision is open. Known risks may stay documented; blocking decisions never pass to the implementer.

## 3. Verify before writing

- Every path you list as modified or as a reference exists and you read it. Every new file is marked as created.
- Every library you plan to use is already a project dependency, or the plan says it adds one.
- Every claim about existing code is grounded in a file you read.

Resolve gaps through research or the questions in section 2.

## 4. Write the plan

Make the plan usable without the original conversation. Scale the detail to the change.

- State the goal and any non-obvious scope boundaries. Explain the approach, architectural constraints, behavior to preserve and existing implementations to reuse. Leave room for any solution that meets the constraints and criteria.
- Describe each acceptance criterion as observable behavior and give a check and the expected result. Prefer executable checks. When automation is impractical, describe the evidence a reviewer can inspect.
- Record decisions, indicating which the user confirmed and which were assumed. Note known non-blocking risks.

Keep the agreed plan in a single `plan.md`. Executors record progress in `history.md` without editing the plan.

### Standalone plan

Choose the simplest format that explains the work. A small change can fit in a
short paragraph with its verification. Break down complex work where it helps
explain dependencies or sequencing. Identify relevant files without predicting
every edit. Use criterion IDs when they help trace requirements to checks.
No fixed headings or commit boundaries are required.

### Structured plan for a calling skill

Use this format for `deliver` and other calling skills. Omit empty `Bootstrap` and `Decisions and Risks` sections.

```markdown
# Plan: <Feature Name>

## Objective
## Acceptance Criteria
- AC-001: <observable criterion>
  - Verification: <how to exercise the behavior and what result demonstrates success>
## Bootstrap
## Approach
## Tasks
1. **<Task title>**: <outcome this task delivers>
   - Depends on: <task numbers>
   - Covers: AC-001
   - Files: path/to/file (modify | create)
   - Reference: path/to/reference.ext
## Decisions and Risks
```

- **Acceptance Criteria** — keep stable three-digit IDs, never renumbered or reused.
- **Tasks** — order committable units with prerequisites first. List every path each task changes under `Files:` and name a `Reference:` when one exists. Use `Depends on:` only for tasks whose output this task needs, even across different files. Numbering alone implies no dependency. Keep independent work separate so it can run in parallel. Cover every AC and use only known IDs.

### Execution context for both formats

Include the following when applicable. In a structured plan, put these entries under `## Bootstrap`.

- **Skills to load** — required skills and the paths or decisions they govern.
- **Context to refresh before coding** — what may have changed, where to check it and why it matters to the task.
- **Post-implementation validations** — additional required checks and expected results.

Specify a particular tool and its inputs only when the project requires it
or the information cannot be obtained another way. Distinguish required
inputs from helpful references.

## Done

- Standalone: the saved `.spec/<plan-name>/plan.md` path, and nothing else happens.
- Loaded by another skill: the saved path, a two-sentence summary of the approach, the number of tasks, the open risks, and what `Bootstrap` declares.

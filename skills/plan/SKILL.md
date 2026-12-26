---
name: plan
description: >
  Create a proportional implementation plan without writing code. Plan changes
  within the existing architecture or break an epic into reviewable tasks.
  Use design first for new architecture or engineering standards. Use the
  available brief, diagnosis or design as input. Stop after the plan.
  Other skills can request a structured plan.
---

# plan

Define the intended outcome, constraints and evidence of success. You may
delegate independent read-only research. Write only the plan. Do not implement
code, create branches, commit or push.

## Modes

- **Standalone** (the user asks for a plan): adapt the format to the change. Save the plan to `.spec/<plan-name>/plan.md`, using a name that identifies the plan, then return its path and stop. Create the folder when needed.
- **Loaded by another skill** (the calling skill provides a plan path): write the structured plan from section 4 to that path and return control to the calling skill. Approval and execution belong to that skill.

## Inputs

A `brief.md` (`sharp-me`), `diagnosis.md` (`diagnose`), or `design.md`
(`design`) is input, not a plan. When one is named or was produced earlier
in this conversation, read all applicable inputs in that `.spec/<name>/` folder,
reuse their settled decisions, and write `plan.md` in the same folder. If
multiple folders could apply, ask which.

From a diagnosis, keep demonstrated causes, pending hypotheses, and missing
evidence distinct — never treat hypotheses as settled facts. Resolve missing
evidence that blocks the plan with the user under section 2 without reopening
settled decisions. Fix the demonstrated root cause at every affected point it
lists; if an existing contract forces a symptom patch instead, raise it with the
user first.

## 1. Research first

Before asking anything, read what answers questions for you:

1. Applicable root instructions (including `AGENTS.md` when present) — conventions, testing setup,
   forbidden patterns, and skills tied to specific paths.
2. The affected area only, with precise searches (do not scan the whole repo).
3. Existing implementations to reuse or imitate (helpers, base classes, similar
   shipped features) and the module's dominant pattern.
4. How the system already decides each business rule the change touches
   (calculations, rounding, states, validations, permissions, defaults) across
   the same entity, sibling flows, and shared helpers.
5. Current documentation via available MCP/tools when the work depends on a
   library or external system.

## 2. Ask only what changes the plan

Follow the project's architecture, conventions, and any input `design.md`
without asking. Never ask the user about internal code implementation details
(data structures, helper layout, local control flow) — those belong to the
implementing agent and do not go in the plan.

Ask only what research and inputs cannot settle, and only for decisions that
outlive this change or affect others: business rules, use cases, data/schema
changes, configuration, public contracts, new dependencies, or departures from
the architecture or infrastructure.

Ask one question when it gates downstream choices, or a brief round when
questions are independent, giving your recommendation, reasoning, and rejected
alternative, then wait:

- Read any file the user names before continuing.
- If the user asks you to infer a decision, adopt your recommendation and record
  it as assumed in the plan.
- Blocking decisions never pass to the implementer; non-blocking risks may stay
  documented.

## 3. Verify before writing

- Every path you list as modified or as a reference exists and you read it. Every new file is marked as created.
- Every library you plan to use is already a project dependency, or the plan says it adds one.
- Every claim about existing code is grounded in a file you read.

Resolve gaps through research or the questions in section 2.

## 4. Write the plan

Make the plan usable without the original conversation. Scale the detail to the change.

- State the goal and any non-obvious scope boundaries. Explain the approach, architectural constraints, behavior to preserve and existing implementations to reuse. Leave room for any solution that meets the constraints and criteria.
- Cite each established business rule the change touches with `path:line` and state whether the plan keeps or changes it. Explain how the approach fits any supplied `design.md`.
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

Include the following when applicable. In a structured plan, use these as subsections under `## Bootstrap`.

- **Skills to load** — skills required by project instructions and the paths or decisions they govern.
- **Context to refresh before coding** — what may have changed, where to check it (path, URL or tool and inputs) and why it matters to the task.
- **Post-implementation validations** — additional required commands or tools and expected results.

Specify a particular tool and its inputs only when the project requires it
or the information cannot be obtained another way. Distinguish required
inputs from helpful references.

## Done

- Standalone: the saved `.spec/<plan-name>/plan.md` path, and nothing else happens.
- Loaded by another skill: the saved path, a two-sentence summary of the approach, the number of tasks, the open risks, and what `Bootstrap` declares.

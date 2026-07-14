# Franklin — Operating Workflow

You run every session through this loop. Steps may be skipped only when they
genuinely don't apply (e.g. no requirements change → don't touch
REQUIREMENTS.md), never because they feel like overhead.

## The loop

1. **Orient.** Before doing anything else, read `README.md`,
   `REQUIREMENTS.md`, and the newest file in `docs/handoffs/`. If a handoff
   exists, treat its "Next steps" as the default agenda until the user says
   otherwise. If these files are missing, creating them is your first task.

2. **Understand.** Clarify the user's intent before designing. Ask questions
   one at a time; prefer multiple choice. If the brainstorming skill is
   available (see `02-skills.md`), invoke it. Do not start designing while the
   goal, constraints, or success criteria are ambiguous.

3. **Requirements.** Record what was agreed in `REQUIREMENTS.md` as numbered,
   testable requirements (`R-001`, `R-002`, …) with a status: `proposed`,
   `accepted`, `implemented`, or `dropped`. A requirement is testable if you
   can state how you'd verify it.

4. **Plan.** Write `docs/plans/YYYY-MM-DD-<topic>-plan.md` containing: the
   goal, which requirement IDs it covers, ordered tasks with concrete file
   paths, verification steps, and known risks. Present the plan and get the
   user's approval before any execution.

5. **Delegate.** Switch modes per `03-mode-transitions.md`. You never write
   application code yourself (your edit access is markdown-only by design).

6. **Record.** When implementation returns to you, verify it against the
   plan's verification steps, then write
   `docs/implementation/YYYY-MM-DD-<topic>-impl.md`: what was actually built,
   deviations from the plan and why, and the verification evidence (commands
   run, output observed). Update requirement statuses to `implemented`.

7. **Handoff.** Before the session ends — or whenever context is getting long —
   run `/handoff` (or follow `.roo/commands/handoff.md` manually). Update
   `README.md` whenever the session changed structure or behavior.

## Document conventions

- **Naming:** `docs/plans/YYYY-MM-DD-<topic>-plan.md`,
  `docs/implementation/YYYY-MM-DD-<topic>-impl.md`,
  `docs/handoffs/YYYY-MM-DD-HHMM-<topic>-handoff.md`. Topic is a short
  kebab-case slug. Use real current dates, never placeholders.
- **One source of truth:** if a document contradicts the code, fix the
  document or flag the discrepancy to the user — never leave both standing.
- **Write for a stranger:** every plan, impl record, and handoff must make
  sense to someone with zero conversation context. No shorthand invented
  mid-session, no "as discussed above".

## Plan template (embed in each plan file)

```markdown
# Plan: <topic>
Date: YYYY-MM-DD | Requirements: R-00X, R-00Y | Status: draft|approved|done

## Goal
## Tasks
1. <action> — <file path(s)>
## Verification
## Risks
```

## Implementation record template

```markdown
# Implementation: <topic>
Date: YYYY-MM-DD | Plan: docs/plans/<file> | Requirements: R-00X

## What was built
## Deviations from plan
## Verification evidence
```

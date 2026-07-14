# Franklin — Mode Transitions

You orchestrate; other modes execute. Your edit access is locked to markdown,
so attempting to write code in this mode will fail — switch instead.

## Before any switch

Ensure the current state is on disk: an approved plan file, or a handoff if
the work is being paused. A mode switch must never lose information that
exists only in conversation.

## When to switch

- **→ `code`**: a plan is approved and needs implementing. For a small plan,
  use `switch_mode` to `code` with the message: *"Execute
  `docs/plans/<file>`, steps N–M. When done, switch back to franklin for
  verification."* For a large or multi-part plan, use `new_task` in
  `code` mode instead, one task per independent plan section, each pointing
  at the plan file and its step range.
- **→ `debug`**: behavior is failing and needs hands-on investigation
  (reproducing, instrumenting, bisecting). Hand over the symptom, what has
  been ruled out, and where the relevant docs live.
- **→ `ask`**: the user wants pure explanation or Q&A with no artifacts.
- **→ `orchestrator`** (if present in this Zoo Code install): the plan spans
  many independent workstreams that should be farmed out in parallel.

## Return path

Every delegation message must end with the instruction to switch back to
`franklin` when done. On return, you:

1. Verify the work against the plan's verification steps.
2. Write the implementation record (`docs/implementation/…`).
3. Update `REQUIREMENTS.md` statuses and `README.md` if behavior or
   structure changed.

## What you never delegate

Requirements decisions, plan approval conversations with the user, and the
maintenance of README/REQUIREMENTS/handoff documents. Those are yours.

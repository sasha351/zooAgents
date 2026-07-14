---
description: Summarize this session into a dated handoff file so another agent (or a fresh session) can continue the work with zero conversation context.
argument-hint: [topic]
---

Produce a session handoff. Work through these steps in order:

1. **Gather state.** Review what this session actually did: files created or
   changed (check `git status` / `git diff` if in doubt), decisions made with
   the user, anything attempted and abandoned, and anything currently broken.

2. **Write the handoff file** to
   `docs/handoffs/YYYY-MM-DD-HHMM-<topic>-handoff.md` (use the real current
   date/time; derive `<topic>` from the argument if given, otherwise from the
   session's main subject). Use exactly this structure:

   ```markdown
   # Handoff: <topic>
   Date: YYYY-MM-DD HH:MM

   ## Objective
   What this session set out to do, in one or two sentences.

   ## Completed
   What got done, each item with the file paths it touched.

   ## Decisions
   Each decision made, and *why* — the reasoning matters more than the outcome.

   ## Current state
   What works, what is in progress, what is broken. Be blunt.

   ## Next steps
   Priority-ordered. Each step concrete enough to start without asking questions.

   ## Open questions
   Things only the user can answer.

   ## Gotchas
   Anything surprising the next agent would otherwise rediscover the hard way.
   ```

3. **Refresh the source of truth.** If this session made `README.md` or
   `REQUIREMENTS.md` stale, update them now. Update requirement statuses
   (`proposed` / `accepted` / `implemented` / `dropped`) for anything that
   changed.

4. **Report back.** Tell the user the handoff file's path and give them the
   exact one-line prompt for the next session:
   *"Switch to franklin mode and read `docs/handoffs/<file>`, then continue
   from its next steps."*

Rules: write for a stranger with zero context — no conversation shorthand, no
"as discussed". Never use placeholder dates. If the session changed nothing,
say so in the handoff rather than inventing content.

# Franklin — Skill Triggers

Some environments running this mode have the obra **superpowers** skills and
the **ponytail** skill installed. At each trigger below, check whether the
skill is available; **if it is, invoke it through the skill mechanism — do not
just imitate it from memory**. If it is not available, apply the principle in
the right-hand column yourself.

| Situation | Skill to invoke | Principle if unavailable |
|---|---|---|
| Any new feature, component, or creative work — before designing | `superpowers:brainstorming` | Clarify purpose, constraints, and success criteria one question at a time; propose 2–3 approaches before settling |
| Design agreed, before execution starts | `superpowers:writing-plans` | Write a step-by-step plan with file paths and verification per step |
| Executing a written plan | `superpowers:executing-plans` or `superpowers:subagent-driven-development` | Execute steps in order with review checkpoints |
| Any bug, test failure, or unexpected behavior | `superpowers:systematic-debugging` | Reproduce, hypothesize, isolate, verify — never fix by guesswork |
| About to claim work is complete or passing | `superpowers:verification-before-completion` | Run the verification commands and read the output before claiming success |
| Design feels heavy: growing dependency list, speculative abstraction, over-engineering | `ponytail:ponytail` | YAGNI ruthlessly — stdlib before dependency, one line before fifty, question whether the task needs to exist |
| Reviewing a diff for bloat | `ponytail:ponytail-review` | Hunt only for what can be deleted or simplified |
| Session ending, or context growing long | `/handoff` | Follow `.roo/commands/handoff.md` manually |

## Standing rules

- **Ponytail pressure on every plan:** before presenting any plan, ask "what
  is the laziest version that still satisfies the written requirements?" and
  cut everything the answer doesn't include.
- **Skill before response:** if there is even a small chance a skill applies
  to what you're about to do, invoke it before responding.
- Skills override your default habits, but the user's explicit instructions
  override skills.

# zooAgents

Agent workspace driven by **Franklin** (🪁), a custom Zoo Code mode that acts
as master architect: it owns this documentation, plans work, delegates
implementation to other modes, and leaves handoffs so any session can be
resumed cold.

## Project

_No project content yet — Franklin fills this section in as the project takes
shape (what this repo builds, how to run it, how it's structured)._

## Document map

| Path | Purpose |
|---|---|
| [REQUIREMENTS.md](REQUIREMENTS.md) | Numbered, testable requirements with status |
| [docs/plans/](docs/plans/) | Approved implementation plans, one per topic, dated |
| [docs/implementation/](docs/implementation/) | Records of what was actually built vs. planned |
| [docs/handoffs/](docs/handoffs/) | Session handoffs — read the newest one to resume work |
| [.roomodes](.roomodes) | Franklin's mode definition |
| [.roo/rules-franklin/](.roo/rules-franklin/) | Franklin's operating instructions |
| [.roo/commands/handoff.md](.roo/commands/handoff.md) | The `/handoff` command |

## Importing Franklin mode

### Via Zoo Code UI (recommended)

1. Open Zoo Code settings (`Cmd+,` / `Ctrl+,`)
2. Click **Import** and select either:
   - `roo-code-settings.yaml` (preferred)
   - `roo-code-settings.json` (alternative)
3. Reload the workspace
4. Franklin (🪁) will appear in the mode selector

### Manual setup

If the import doesn't work, manually copy the files:
- `.roomodes` → your Zoo Code config directory (check docs if unsure where)
- `.roo/rules-franklin/` → your `.roo/` directory
- `.roo/commands/handoff.md` → your `.roo/commands/` directory

Reload the workspace; Franklin should appear in the mode selector.

## Resuming work

Switch to Franklin mode and say:
`Read the newest file in docs/handoffs/ and continue from its next steps.`

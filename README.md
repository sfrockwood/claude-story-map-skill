# /story-map — Claude Code Skill

A Claude Code skill that generates a [user story map](https://www.nngroup.com/articles/user-story-mapping/) from a UI feature or page. Give it screenshots and a codebase and it produces a structured markdown file you can review, edit, and drop straight into FigJam.

## What it does

1. Asks for screenshots and a description of what users do on the page
2. Explores the relevant code (page component, side panels, hooks)
3. Drafts activities, tasks, and details in the right hierarchy
4. Reviews the backbone with you before writing anything
5. Saves a `.md` file ready to use with the [FigJam Story Map Plugin](https://github.com/seanrockwood/figjam-story-map-plugin) *(coming soon)*

## Install

```bash
mkdir -p ~/.claude/skills/story-map
curl -o ~/.claude/skills/story-map/SKILL.md \
  https://raw.githubusercontent.com/sfrockwood/claude-story-map-skill/main/SKILL.md
```

Or manually: copy `SKILL.md` into `~/.claude/skills/story-map/SKILL.md`.

## Usage

In any Claude Code session:

```
/story-map
```

Claude will ask for context, explore the codebase, and guide you through the map.

## Output format

The skill produces markdown in this structure:

```markdown
## Backbone (Activities)
1. Configure the View
2. Scan Metrics

## Tasks and Details
### 1. Configure the View
#### Select reporting cadence
- Cadence preference persists across sessions

#### Set date range
- Date range is clamped to available data bounds
```

This format is designed to map directly to the FigJam layout:

| Level | Sticky color | Description |
|---|---|---|
| Activity | Blue | High-level user goals, left to right |
| Task | Green | Steps the user takes per activity |
| Detail | Yellow | Constraints, edge cases, UX nuances per task |

## Why screenshots + code

Screenshots tell you what the user sees and how the UI is weighted. Code tells you what's actually implemented — permission gates, data limits, behaviors with no visible UI. The skill uses both and won't skip either.

## Related

- [figjam-story-map-plugin](https://github.com/sfrockwood/figjam-story-map-plugin) — FigJam plugin that converts the markdown output into stickies *(coming soon)*

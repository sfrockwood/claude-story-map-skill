---
name: story-map
description: Generate a user story map for a feature or page. Use when the user wants to map out user activities, tasks, and details for a UI feature, screen, or workflow. Produces a structured markdown file compatible with the FigJam story map plugin.
---

Given a feature or page, generate a user story map as a structured markdown file.

## Inputs to gather before starting

1. **Screenshots** of the UI — ask if not provided. Used to understand the user's experience and visual hierarchy, not just what's implemented.
2. **A plain-language description** of what users are trying to accomplish on this page (view-only, edit, or both?).
3. **Output location** — where to save the .md file.

## Research steps (run in parallel)

- Explore the codebase for the relevant page/feature files
- Read the main page component, any side panels, toolbar/filter components, and data-fetching hooks

Focus on: permission gates, feature limits, data relationships, and behaviors not visible in the UI (bulk ops, persistence, etc.).

Screenshots reveal UX intent and visual hierarchy. Code reveals system boundaries and implementation constraints. Both are needed — don't skip either.

## Output format

Use this exact structure (required for FigJam plugin compatibility):

```
## Backbone (Activities)
1. Activity One
2. Activity Two

## Tasks and Details
### 1. Activity One
#### Task Name
- Detail scoped to this specific task
- Another detail

### 2. Activity Two
#### Task Name
```

Rules:
- Activities go left to right in the order a user would encounter them
- Tasks are what the user *does*, not what the system does
- Details are implementation constraints, edge cases, or UX nuances — one detail belongs to exactly one task, not the activity broadly
- Empty tasks (no details) are fine — not every task needs details
- Write task and activity names from the user's point of view, not the system's

## Review step

Before writing the file, present the backbone (activities list only) to the user and confirm:
- Is the order right?
- Are any activities missing or should be merged?
- Does the scope match what they want?

Then write the full file once confirmed.

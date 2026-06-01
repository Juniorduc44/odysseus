# Workspace Framework

This folder turns the Odysseus repo into a navigable workspace tool. The root
`CLAUDE.md` is the single head of the hierarchy. Everything here supports that
file with modular routes, maps, subtool cards, templates, and diagrams.

## Structure

| Path | Purpose |
| --- | --- |
| `identity.md` | Persistent agent identity and behavior baseline. |
| `context.md` | Current understanding of the repo and workspace mission. |
| `references.md` | Source material used to build the framework. |
| `flows/` | If/else task logic for common mission types. |
| `maps/` | Repo and tool maps so agents can avoid blind searching. |
| `subtools/` | Reusable agent role cards for focused work. |
| `templates/` | Copyable patterns for prompts, task briefs, and new subtools. |
| `diagrams/` | Visual maps of the hierarchy and routing flow. |

## Source Method

This framework interprets the incorporation lessons as:

- Tools first: use a real editor, files, and repo structure.
- Folder memory: persistent files carry identity, context, rules, references,
  and examples so every chat does not begin from zero.
- Prompt direction: each request should clearly identify the role, task,
  context, constraints, and desired output.
- Chunking: break large work into small, reviewable steps with useful state
  saved between steps.

## Operating Principle

The framework should make it easier for a person and an AI to pick up where
the last session stopped. If a future agent has to rediscover the same route,
the framework needs a better map.


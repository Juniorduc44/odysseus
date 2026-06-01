# Task Router

Use this when the mission is not obvious from the user's request.

## Decision Logic

```text
if the user asks to change code:
    read flows/coding.md
    read subtools/coding-agent.md
elif the user asks what exists or how the repo works:
    read maps/repo-map.md
    read subtools/repository-cartographer.md
elif the user asks to add or expose a capability:
    read flows/tool-extension.md
    read subtools/toolsmith.md
elif the user asks for research, sources, synthesis, or reports:
    read flows/research.md
    read subtools/research-agent.md
elif the user asks for UI, layout, or browser behavior:
    read flows/coding.md
    read subtools/ux-frontend-agent.md
elif the user asks to improve the framework:
    read flows/workspace-growth.md
    read subtools/workspace-maintainer.md
else:
    read maps/repo-map.md
    pick the nearest route
```

## Route Before Search

Do not start by scanning the whole repository. Start with the route, then read
the smallest code surface that can answer the mission. Widen the search only
when the first route is wrong or incomplete.

## Escalation

If two routes both fit, choose the one that produces a concrete next action:

- Code route beats mapping route when the user wants a change.
- Tool-extension route beats coding route when the user wants a reusable
  capability.
- Workspace-growth route follows any route that reveals missing framework
  structure.


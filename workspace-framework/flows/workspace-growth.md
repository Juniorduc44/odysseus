# Workspace Growth Flow

Use this whenever the framework needs to evolve.

## Growth Rules

```text
if a repeated workflow appears:
    add or update a flow file
elif a reusable agent role appears:
    add a subtool card
elif an existing repo capability is discovered:
    update maps/tool-registry.md
elif a top-level folder or ownership boundary changes:
    update maps/repo-map.md
elif the first decision path changes:
    update CLAUDE.md
```

## Keep The Hierarchy Clear

- `CLAUDE.md` is the head.
- `workspace-framework/README.md` explains the framework folder.
- `flows/` explains what to do next.
- `maps/` explains where things live.
- `subtools/` explains who the agent should be for a focused job.
- `templates/` helps create consistent future files.

## Gap Handling

Record gaps in `workspace-framework/maps/gaps.md` when they are real but not
worth solving immediately. Close a gap by updating the relevant map, flow,
subtool, or repo code.


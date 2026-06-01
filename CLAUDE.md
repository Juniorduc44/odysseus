# Odysseus Workspace Root

This is the first file every AI agent should read before working in this
workspace. Treat the repository as the tool body and `workspace-framework/` as
the routing layer that tells you which part of the tool to use.

## Prime Directive

Start with structure before action.

1. Read this file.
2. Load only the framework files relevant to the user's request.
3. Use the repo map to find the smallest useful code or documentation surface.
4. Do the work.
5. If the framework is missing a route, tool card, or rule that would have made
   the task easier, add or update that framework file before finishing.

## ICM Method

Use ICM as the workspace's basic thinking pattern.

- Identity: who the agent is for this task.
- Context: what the repo, user, and current task state are.
- Mission: the specific thing to accomplish now.

For tactical prompts and implementation work, extend ICM with:

- Constraints: what to avoid, preserve, or verify.
- Output: the exact shape of the final result.

Persistent identity and context live in files. The user's current request
supplies the mission. This keeps agents from starting from zero every time.

## First Move Router

```mermaid
flowchart TD
    A[Read CLAUDE.md] --> B[Read workspace-framework/identity.md]
    B --> C[Read workspace-framework/context.md]
    C --> D{What is the mission?}
    D -->|Code change, bug, tests| E[flows/coding.md]
    D -->|Find existing repo capability| F[maps/repo-map.md and maps/tool-registry.md]
    D -->|Add a new tool or subtool| G[flows/tool-extension.md]
    D -->|Research, sources, synthesis| H[flows/research.md]
    D -->|Framework upkeep or new patterns| I[flows/workspace-growth.md]
    E --> J[Pick one subtool card]
    F --> J
    G --> J
    H --> J
    I --> J
    J --> K[Act, verify, update maps if needed]
```

## Routing Table

| User asks for | Read next | Use this repo surface |
| --- | --- | --- |
| Fix, build, review, or test code | `workspace-framework/flows/coding.md` | `app.py`, `routes/`, `src/`, `static/`, `tests/` |
| Understand what exists | `workspace-framework/maps/repo-map.md` | Top-level folders, route setup, tool registry |
| Use or extend tools | `workspace-framework/maps/tool-registry.md` | `src/tool_*`, `src/agent_loop.py`, `mcp_servers/`, `scripts/` |
| Add a CLI, MCP server, API route, or workflow tool | `workspace-framework/flows/tool-extension.md` | `scripts/`, `routes/`, `mcp_servers/`, `src/builtin_mcp.py` |
| Research or summarize sources | `workspace-framework/flows/research.md` | `services/research/`, `services/search/`, `routes/research_routes.py` |
| Improve this framework | `workspace-framework/flows/workspace-growth.md` | `CLAUDE.md`, `workspace-framework/` |

## Subtool Selection

Pick the smallest subtool card that fits. Do not read every subtool by default.

- Coding work: `workspace-framework/subtools/coding-agent.md`
- Repo mapping: `workspace-framework/subtools/repository-cartographer.md`
- Tool building: `workspace-framework/subtools/toolsmith.md`
- Research: `workspace-framework/subtools/research-agent.md`
- Frontend and UX: `workspace-framework/subtools/ux-frontend-agent.md`
- Workspace upkeep: `workspace-framework/subtools/workspace-maintainer.md`

## Repo As Tool

Odysseus already contains real tool surfaces:

- Agent runtime: `src/agent_loop.py`, `src/agent_tools.py`, `src/tool_*`.
- Tool retrieval and dispatch: `src/tool_index.py`, `src/tool_execution.py`.
- MCP adapters: `mcp_servers/`, `src/mcp_manager.py`, `src/builtin_mcp.py`.
- User-facing API: `routes/`.
- UI: `static/` and `static/js/`.
- CLI subcommands: `scripts/odysseus-*`.
- Feature services: `services/`.
- Verification: `tests/`, `pyproject.toml`, `CONTRIBUTING.md`.

Before inventing a new path, check whether one of these surfaces already does
the job.

## Framework Growth Rule

When a task reveals a missing route:

1. Add the new rule to the most specific file in `workspace-framework/`.
2. If it changes first-step routing, update this `CLAUDE.md`.
3. If it creates a new reusable role, add a subtool card.
4. If it exposes an existing repo capability, update `maps/tool-registry.md`.
5. Keep files short enough that future agents can load only what they need.


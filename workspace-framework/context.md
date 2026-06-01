# Context

Odysseus is a self-hosted AI workspace with chat, agents, documents, memory,
skills, research, email, notes, tasks, calendar, model serving, image tools,
and a mobile-friendly web UI.

The current branch for this framework is `codex`.

## Current Framework Mission

Create a durable workspace brain for the repo:

- Root entrypoint: `CLAUDE.md`.
- Supporting framework: `workspace-framework/`.
- Routing logic: flow files and diagrams.
- Repo understanding: maps of existing tools and code surfaces.
- Growth path: clear rules for adding future tools, subtools, and gaps.

## Important Repo Surfaces

- `app.py`: FastAPI app orchestrator and route registration.
- `core/`: auth, database, middleware, session manager, constants.
- `routes/`: API route modules by feature area.
- `src/`: agent loop, tools, managers, model handling, feature logic.
- `static/`: browser UI, CSS, service worker, frontend modules.
- `services/`: reusable service objects for docs, memory, research, search,
  shell, speech, hardware fit, and media.
- `mcp_servers/`: built-in MCP server adapters.
- `scripts/`: shell-facing Odysseus CLI subcommands.
- `tests/`: Python and TypeScript regression coverage.
- `incorporation/`: source PDFs for the workspace/prompting method.

## Current Known Aim

The user wants a modular framework that lets any capable AI pick up work
quickly, understand where tools live, and extend the workspace over time
without starting from scratch.


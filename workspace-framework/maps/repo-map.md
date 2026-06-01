# Repo Map

Use this to find the right repo surface before searching broadly.

## Top-Level Map

| Path | Role |
| --- | --- |
| `app.py` | FastAPI orchestrator, auth middleware, static mounts, route setup, lifecycle. |
| `core/` | Shared core infrastructure: auth, database, middleware, session manager, constants. |
| `routes/` | Feature API routes. Most UI and tool actions eventually touch this layer. |
| `src/` | Main implementation layer: agent loop, tools, managers, model IO, feature logic. |
| `static/` | Browser UI, CSS, frontend JS modules, service worker, static pages. |
| `services/` | Service-oriented implementations for docs, memory, research, search, shell, speech, hardware fit, and media. |
| `mcp_servers/` | Built-in MCP adapters for image generation, memory, RAG, and email. |
| `scripts/` | Terminal CLI entrypoint and `odysseus-*` subcommands. |
| `tests/` | Regression tests for backend, agents, security, search, UI logic, and routes. |
| `docs/` | Landing/demo media and static docs assets. |
| `docker/`, `Dockerfile`, `docker-compose.yml` | Container runtime and GPU overlays. |
| `config/` | Runtime config such as SearXNG. |
| `incorporation/` | Source workspace-method PDFs. |
| `workspace-framework/` | Agent routing framework created from the incorporation method. |

## Feature Ownership

| Feature | Start Here |
| --- | --- |
| Chat and agent runs | `routes/chat_routes.py`, `src/agent_loop.py`, `src/chat_processor.py` |
| Tool calling | `src/agent_tools.py`, `src/tool_schemas.py`, `src/tool_execution.py`, `src/tool_index.py` |
| MCP servers | `routes/mcp_routes.py`, `src/mcp_manager.py`, `src/builtin_mcp.py`, `mcp_servers/` |
| Documents | `routes/document_routes.py`, `routes/editor_draft_routes.py`, `src/document_*`, `static/js/document*.js` |
| Memory | `routes/memory_routes.py`, `src/memory.py`, `services/memory/`, `mcp_servers/memory_server.py` |
| Skills | `routes/skills_routes.py`, `services/memory/skills.py`, `static/js/skills.js` |
| Research | `routes/research_routes.py`, `src/deep_research.py`, `src/research_handler.py`, `services/research/` |
| Search | `routes/search_routes.py`, `services/search/`, `src/search/` |
| Email | `routes/email_routes.py`, `routes/email_helpers.py`, `mcp_servers/email_server.py`, `static/js/email*.js` |
| Calendar | `routes/calendar_routes.py`, `src/caldav_sync.py`, `static/js/calendar.js` |
| Notes and tasks | `routes/note_routes.py`, `routes/task_routes.py`, `src/task_scheduler.py`, `static/js/notes.js`, `static/js/tasks.js` |
| Cookbook/model serving | `routes/cookbook_routes.py`, `routes/hwfit_routes.py`, `services/hwfit/`, `static/js/cookbook*.js` |
| Gallery/images | `routes/gallery_routes.py`, `mcp_servers/image_gen_server.py`, `static/js/gallery*.js` |
| Auth/security | `routes/auth_routes.py`, `core/auth.py`, `core/middleware.py`, `tests/test_security_regressions.py` |
| Settings/preferences | `routes/prefs_routes.py`, `routes/model_routes.py`, `src/settings.py`, `static/js/settings.js` |
| CLI | `scripts/odysseus`, `scripts/odysseus-*`, `scripts/_lib/` |

## Route Setup

`app.py` imports and includes route modules near the middle of the file. When a
feature route seems missing, search for `setup_<feature>_routes` and then trace
from that route into `src/`, `services/`, or `static/js/`.

## Testing Map

- Backend route and manager behavior: `tests/test_*.py`.
- JavaScript checks: `node --check static/js/<file>.js`.
- UI behavior specs: `tests/bombadil-spec.ts`.
- Python syntax sweep: `python -m py_compile app.py routes/*.py src/*.py`.


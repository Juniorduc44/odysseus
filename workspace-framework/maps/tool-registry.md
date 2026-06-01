# Tool Registry

This map explains existing tool surfaces so agents can route directly instead
of rediscovering them.

## Agent Tool Runtime

| Surface | Files | Purpose |
| --- | --- | --- |
| Agent loop | `src/agent_loop.py` | Streams model responses, injects tool rules, executes tool rounds. |
| Tool facade | `src/agent_tools.py` | Backward-compatible exports and shared constants. |
| Tool schemas | `src/tool_schemas.py` | Function-call schemas for built-in tools. |
| Tool parsing | `src/tool_parsing.py` | Parses tool blocks and names. |
| Tool execution | `src/tool_execution.py` | Dispatches native and MCP-backed tools. |
| Tool implementations | `src/tool_implementations.py` | Implements many app-facing tool actions. |
| Tool retrieval | `src/tool_index.py` | RAG-backed tool selection and tool descriptions. |
| Tool security | `src/tool_security.py` | Blocks or allows sensitive tools by owner/admin context. |

## Built-In Agent Tools

Current built-in schema names include:

`bash`, `python`, `web_search`, `web_fetch`, `read_file`, `write_file`,
`create_document`, `edit_document`, `suggest_document`, `update_document`,
`search_chats`, `chat_with_model`, `create_session`, `list_sessions`,
`send_to_session`, `pipeline`, `manage_session`, `manage_memory`,
`list_models`, `ui_control`, `manage_tasks`, `manage_calendar`, `api_call`,
`ask_teacher`, `manage_skills`, `manage_endpoints`, `manage_mcp`,
`manage_webhooks`, `manage_tokens`, `manage_documents`, `manage_settings`,
`download_model`, `serve_model`, `list_served_models`, `stop_served_model`,
`list_downloads`, `cancel_download`, `search_hf_models`,
`list_cookbook_servers`, `list_serve_presets`, `adopt_served_model`,
`serve_preset`, `list_cached_models`, `app_api`, `edit_image`,
`trigger_research`, `resolve_contact`, `manage_contact`,
`list_email_accounts`, `send_email`, `list_emails`, `read_email`,
`reply_to_email`, `bulk_email`, `delete_email`, `archive_email`,
`mark_email_read`.

## MCP Tool Surfaces

| Server | Files | Notes |
| --- | --- | --- |
| Image generation | `mcp_servers/image_gen_server.py` | Built-in image generation adapter. |
| Memory | `mcp_servers/memory_server.py` | Memory-oriented MCP adapter. |
| RAG | `mcp_servers/rag_server.py` | Retrieval/document adapter. |
| Email | `mcp_servers/email_server.py` | IMAP/SMTP tool adapter. |
| Browser | `src/builtin_mcp.py` | Optional Playwright MCP via `npx @playwright/mcp`. |

## CLI Tool Surface

`scripts/odysseus` dispatches to executable siblings named
`scripts/odysseus-*`. Existing subcommands include:

`backup`, `calendar`, `contacts`, `cookbook`, `docs`, `gallery`, `logs`,
`mail`, `mcp`, `memory`, `notes`, `personal`, `preset`, `research`,
`sessions`, `signature`, `skills`, `tasks`, `theme`, `webhook`.

## UI Tool Surface

Frontend modules live in `static/js/`. Start with the feature module named
after the UI area, then inspect `static/app.js` for initialization and
cross-module wiring.

## Rule For Adding Tools

Every new reusable tool should update this registry. If an AI should choose it
from `CLAUDE.md`, also update the root routing table.


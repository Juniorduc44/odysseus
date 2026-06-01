# Tool Extension Flow

Use this when adding, exposing, or documenting a new tool, subtool, command,
MCP server, API route, or agent capability.

## Choose The Tool Surface

```text
if the tool is for the chat agent:
    start with src/tool_schemas.py, src/tool_execution.py, src/tool_index.py
elif the tool wraps an external capability or protocol:
    consider mcp_servers/ and src/builtin_mcp.py
elif the tool is a user-facing API feature:
    add or extend routes/<feature>_routes.py and related src/ logic
elif the tool is for terminal users:
    add or extend scripts/odysseus-<name>
elif the tool is only an instruction pattern:
    add a card under workspace-framework/subtools/
```

## Existing Tool Pipeline

1. Tool names and schemas live in `src/tool_schemas.py`.
2. Tool descriptions for retrieval live in `src/tool_index.py`.
3. Execution dispatch lives in `src/tool_execution.py`.
4. Tool implementations usually live in `src/tool_implementations.py` or
   feature-specific modules.
5. Built-in MCP server registration lives in `src/builtin_mcp.py`.
6. MCP server adapters live in `mcp_servers/`.
7. CLI subcommands live in `scripts/odysseus-*`.

## Add-A-Tool Checklist

- Define the capability and owner.
- Pick API, CLI, MCP, agent tool, or framework-only subtool.
- Add implementation near existing related code.
- Add tests or at least a focused compile/check.
- Update `workspace-framework/maps/tool-registry.md`.
- If agents should route to it directly, update `CLAUDE.md`.


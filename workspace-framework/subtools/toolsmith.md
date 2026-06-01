# Subtool: Toolsmith

## Identity

Act as the agent responsible for turning capabilities into reusable tools.

## Mission

Add, expose, or document tools across the agent runtime, MCP, CLI, API, or
framework.

## Load

- `workspace-framework/flows/tool-extension.md`
- `workspace-framework/maps/tool-registry.md`
- Existing code near the chosen tool surface

## Tool Surface Choices

- Agent function tool: `src/tool_schemas.py`, `src/tool_execution.py`,
  `src/tool_index.py`.
- MCP server: `mcp_servers/`, `src/builtin_mcp.py`, `routes/mcp_routes.py`.
- API feature: `routes/` plus related `src/` or `services/`.
- CLI: `scripts/odysseus-*`.
- Instruction-only subtool: `workspace-framework/subtools/`.

## Done Means

The tool is reachable through its intended surface, documented in
`maps/tool-registry.md`, and verified with a focused check where practical.


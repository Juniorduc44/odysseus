# References

These sources informed the first framework pass.

## Incorporation PDFs

- `incorporation/1.1 What You Need (5 Min Setup) - The Foundation ...pdf`
  - Tools matter: AI account, editor, and terminal tooling make the workspace
    practical instead of abstract.
- `incorporation/1.2 Your First Folder - The Foundation ...pdf`
  - Folder memory matters: persistent files give the agent identity, context,
    references, rules, and standards before each task.
- `incorporation/1.3 How to Structure Any Prompt - The Foundation ...pdf`
  - Prompt direction matters: role, task, context, constraints, and output
    format reduce guessing and make outputs useful sooner.

## Repo References

- `README.md`: product vision, feature list, setup paths, and subsystem names.
- `CONTRIBUTING.md`: development setup, focused PR expectations, and checks.
- `app.py`: app lifecycle, auth middleware, static serving, route inclusion.
- `src/agent_loop.py`: agent prompting, tool usage rules, and tool execution
  loop.
- `src/tool_index.py`: RAG-backed tool retrieval and built-in tool registry.
- `src/tool_schemas.py`: OpenAI-compatible tool/function schemas.
- `src/tool_execution.py`: tool dispatch, MCP mapping, and subprocess behavior.
- `src/builtin_mcp.py`: built-in MCP server registration.
- `static/js/MODULE_SUMMARY.md`: frontend module responsibilities.

## Interpretation Notes

The incorporation material is used as a method, not copied as a long document.
This framework converts it into repo-native routing files, subtool cards, and
update rules.


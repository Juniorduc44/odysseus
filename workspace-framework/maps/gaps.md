# Framework Gap Log

Use this file for known gaps that should guide future framework work.

## Open Gaps

| Gap | Why It Matters | Likely Fix |
| --- | --- | --- |
| No generated repo index yet | The repo map is manual and can drift. | Add a script that outputs route, tool, CLI, and frontend summaries. |
| Browser tool route is optional | The Playwright MCP browser depends on local `npx` cache and setup. | Add setup/verification notes if browser automation becomes central. |
| No executable framework command yet | The framework is documentation-first. | Add `scripts/odysseus-framework` if users need CLI validation or map generation. |
| No task state ledger yet | Future sessions may need a persistent "what happened last" log. | Add `workspace-framework/state/` or a single `CURRENT_WORK.md` when needed. |
| No user-specific preferences file yet | The framework describes agent behavior, not the user's evolving preferences. | Add a routed preferences file when the user wants persistent personal operating style. |

## Closing A Gap

When a gap is solved, move it to a short "Closed" note or remove it if the
solution is obvious from the new files.


# Research Flow

Use this for source-based answering, saved research reports, search features,
or changes to Odysseus research/search behavior.

## Task Types

```text
if the user wants a quick current fact:
    use a web/search tool if available
elif the user wants deep research inside Odysseus:
    inspect routes/research_routes.py, src/deep_research.py, services/research/
elif the user wants search behavior changed:
    inspect services/search/, routes/search_routes.py, src/search/
elif the user provides local documents:
    inspect services/docs/, src/personal_docs.py, src/rag_*.py
```

## Existing Repo Surfaces

- Deep research: `routes/research_routes.py`, `src/deep_research.py`,
  `src/research_handler.py`, `services/research/`.
- Search: `routes/search_routes.py`, `services/search/`, `src/search/`.
- RAG and personal documents: `routes/personal_routes.py`, `src/rag_manager.py`,
  `src/personal_docs.py`, `services/docs/`.
- Visual reports: `src/visual_report.py`, `tests/test_visual_report.py`.

## Output Rule

When a research task becomes reusable, add a framework route or subtool note so
future agents know whether to use quick search, deep research, RAG, or local
document extraction.


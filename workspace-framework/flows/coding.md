# Coding Flow

Use this for bugs, features, refactors, reviews, tests, and implementation
work.

## Load Order

1. `CLAUDE.md`
2. `workspace-framework/context.md`
3. `workspace-framework/maps/repo-map.md`
4. `workspace-framework/subtools/coding-agent.md`
5. The smallest relevant code files

## If/Else Flow

```text
if the task names a file:
    inspect that file and nearby tests first
elif the task names a feature:
    check maps/repo-map.md for the owning route/src/static files
elif the task names a tool:
    check maps/tool-registry.md and src/tool_*.py first
else:
    use rg to find feature terms, route setup, and tests

if behavior changes:
    add or update focused tests when practical
elif docs/framework only:
    verify links, spelling, and repo status

if a new route through the repo was discovered:
    update maps/repo-map.md or maps/tool-registry.md
```

## Common Check Commands

Use the smallest relevant check from `CONTRIBUTING.md`.

```bash
python -m pytest
python -m py_compile app.py routes/*.py src/*.py
node --check static/js/<file-you-changed>.js
docker compose config
```

## Completion Criteria

- Requested files exist or requested behavior is implemented.
- Tests or appropriate checks were run, or the reason they were not run is
  recorded.
- The framework map is updated if the task exposed useful routing knowledge.


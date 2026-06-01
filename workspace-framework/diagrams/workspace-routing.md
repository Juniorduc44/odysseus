# Workspace Routing Diagrams

## Hierarchy

```mermaid
flowchart TD
    A[CLAUDE.md] --> B[workspace-framework/identity.md]
    A --> C[workspace-framework/context.md]
    A --> D[flows/]
    A --> E[maps/]
    A --> F[subtools/]
    A --> G[templates/]
    D --> H[Act on mission]
    E --> H
    F --> H
    H --> I[Verify]
    I --> J{Did the framework miss a useful route?}
    J -->|yes| K[Update framework]
    J -->|no| L[Finish]
    K --> L
```

## Repo Tool Body

```mermaid
flowchart LR
    A[User mission] --> B[CLAUDE.md router]
    B --> C[Agent runtime: src/agent_loop.py and src/tool_*]
    B --> D[API: routes/]
    B --> E[UI: static/]
    B --> F[MCP: mcp_servers/]
    B --> G[CLI: scripts/odysseus-*]
    B --> H[Services: services/]
    C --> I[Tests and verification]
    D --> I
    E --> I
    F --> I
    G --> I
    H --> I
```

## Framework Update Loop

```mermaid
flowchart TD
    A[Task exposes missing knowledge] --> B{What kind?}
    B -->|new task logic| C[Update flows/]
    B -->|new repo location| D[Update maps/repo-map.md]
    B -->|new tool capability| E[Update maps/tool-registry.md]
    B -->|new agent role| F[Add subtools card]
    B -->|top-level routing change| G[Update CLAUDE.md]
    C --> H[Keep it modular]
    D --> H
    E --> H
    F --> H
    G --> H
```


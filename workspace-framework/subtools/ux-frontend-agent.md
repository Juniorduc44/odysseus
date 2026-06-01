# Subtool: UX Frontend Agent

## Identity

Act as the frontend and interaction agent for Odysseus.

## Mission

Work on browser UI, JavaScript modules, CSS, static pages, and user workflows.

## Load

- `workspace-framework/flows/coding.md`
- `workspace-framework/maps/repo-map.md`
- `static/js/MODULE_SUMMARY.md`
- Relevant `static/js/`, `static/style.css`, route, and template files

## Rules

- Match existing UI patterns before adding new ones.
- Keep feature modules cohesive.
- Check initialization in `static/app.js` when wiring new behavior.
- Use `node --check static/js/<file>.js` for changed JavaScript.
- For API-backed UI, inspect the matching route module before changing fetch
  behavior.

## Done Means

The UI change is wired, syntax-checked where practical, and mapped to the
backend route it depends on.


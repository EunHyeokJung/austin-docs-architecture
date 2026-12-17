<!--
[AI Agent Initialization Guide]
If this file and the docs/ files still contain example/placeholder content, follow these steps:

1. Read the project's existing codebase (package.json, folder structure, source files, configs, etc.).
2. If the project is empty or lacks sufficient context, ask the user:
   - What is the core purpose, key features, and target users of the service?
   - What tech stack will be used? (framework, language, state management, styling, etc.)
   - Any preferred folder structure, architecture pattern, or coding conventions?
3. Based on what you learn, replace the example content in these files with actual project information:
   - `AGENTS.md` — update checklists, code rules, and references
   - `docs/01-folder-architecture.md` — define the real folder structure and responsibilities
   - `docs/02-specs.md` — define the actual tech stack, libraries, and implementation rules
   - `docs/03-product-plan.md` — define the real product scope, users, and features
4. Preserve existing project rules, documents, and tasks. Check that each entry in `docs/todo/00-todo-list.md` has a matching file.
5. Remove the example warnings and this initialization comment after replacing the examples.
-->

# Agent working agreement

Use the files in this project as the single source of truth. Record decisions and their rationale in `docs/` so another agent can continue without access to this conversation or the current platform’s memory.

## Read before every task
- `docs/01-folder-architecture.md`
- `docs/02-specs.md`
- `docs/03-product-plan.md`
- `docs/todo/00-todo-list.md`

## Pre-task checklist
- Have I read the three core documents and checked the TODO index?
- Does this task stay within [project goals / scope]?
- Does it follow the folder structure and [architecture pattern] rules?
- Are API calls limited to [allowed API paths / rules]?
- Does the UI/styling follow [project styling rules]?

## Code change rules
- [Example: Do not import generated code directly]
- [Example: Prefer shared/ui components]
- [Example: Server state via TanStack Query, UI state via Zustand]
- [Add your own project conventions here]

## Scope and documentation

- If a TODO relates to the request, read its file and summarize it for the user. Confirm whether to include it before starting work. Leave deferred tasks untouched.
- When an agreed change affects the architecture, specs, or product plan, update the relevant numbered document before changing the code.
- Keep the three numbered documents at the top of `docs/`. Use subfolders for other material.
- Record significant changes, decisions, rationale, and verification results in `docs/reports/`. Use `docs/reports/_template.md` and the filename `yymmdd-HHMM-NN-task-keyword.md`.
- For deferred work, copy `docs/todo/_template.md` to a new file in the same folder. Add its filename, trigger, and goal to `docs/todo/00-todo-list.md`.
- After completing a TODO, record the outcome in `docs/reports/` before removing the TODO file and its index entry.

## Notes
- Keep this document concise — it is for agents only
- Rules may be added here, but if they conflict with 01/02/03, those documents take precedence

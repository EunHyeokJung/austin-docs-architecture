<h1 align="center">
  <img src="media/cover-en.webp" width="100%" alt="Agent Docs Architecture — Agent loop instructions in Markdown">
</h1>

<p align="center">
  <a href="README.ko.md">Korean</a> &nbsp;·&nbsp;
  <a href="en/">Template</a> &nbsp;·&nbsp;
  <a href="media/workflow.png">Workflow</a> &nbsp;·&nbsp;
  <a href="LICENSE">License</a>
</p>

## Philosophy

**All project knowledge belongs in the project’s own files.**

If the reasoning behind a decision lives only in one agent’s context or memory, I’m already locked into that platform. I should be able to hand any coding agent the project folder and pick up where I left off.

<img src="media/philosophy.webp" width="100%" alt="Two marble hands pass a single scroll, just as coding agents share project docs across sessions.">

I use `docs/` as the single source of truth in every project. `AGENTS.md` tells agents to read those files before starting work and to record decisions, changes, and open tasks there.

## Quick start

Open your project and send this prompt to your coding agent.

> Apply the English template from <https://github.com/EunHyeokJung/austin-docs-architecture> to this project. Follow the setup steps in the README. Preserve existing rules and docs, then show me what changed.

<details>
<summary>Setup steps for agents and developers</summary>

1. **Inspect the project.** Read the existing instructions, source tree, configuration, and docs. Ask about users, scope, stack, and conventions if the files leave those questions open.
2. **Choose one language.** [Download the ZIP](https://github.com/EunHyeokJung/austin-docs-architecture/archive/refs/heads/main.zip) or clone this repository separately. Use [en/](en/) for English or [ko/](ko/) for Korean. Default to the project’s language.
3. **Merge the files.** Place `AGENTS.md` and `docs/` from the chosen folder in the project root. Copy missing files and merge existing ones without overwriting project rules. Keep the project’s README and license intact.
4. **Replace the examples.** Adapt the checklist in `AGENTS.md` and the three numbered documents to the project. TaskFlow and its React stack are examples. Keep existing TODOs and leave the index empty for a new project.
5. **Review the result.** Once the documents are complete, remove the example warnings and the initialization comment at the top of `AGENTS.md`. Keep both `_template.md` files. Check that each TODO entry points to an existing file.

</details>

## File guide

Read `AGENTS.md`, the three numbered documents, and the TODO index before each task. If a rule in `AGENTS.md` conflicts with a numbered document, the numbered document takes precedence.

| File | What belongs here |
| --- | --- |
| [AGENTS.md](en/AGENTS.md) | Required reading, project rules, and the pre-task checklist |
| [01 · Architecture](en/docs/01-folder-architecture.md) | Where files belong and what each folder contains |
| [02 · Specs](en/docs/02-specs.md) | Tech stack, implementation rules, and constraints |
| [03 · Product plan](en/docs/03-product-plan.md) | Who the product serves and which features are in scope |
| [TODO index](en/docs/todo/00-todo-list.md) | One line per deferred task with its filename · [TODO template](en/docs/todo/_template.md) |
| [Report template](en/docs/reports/_template.md) | Decisions, rationale, changed files, verification, and next steps |

## One task across two sessions

Suppose pressing **Back** after signup reopens the confirmation screen. The fix depends on a login API that isn’t ready yet.

1. **First session.** Describe how to prevent re-entry in `docs/todo/signup-complete-access-control.md`. Add a line to the TODO index with the trigger “when the login API is ready.”
2. **Next session.** The agent working on the login API finds the entry, reads the TODO, and asks whether to include the fix. If you defer it, the TODO stays open.
3. **After approval.** Update any affected specs, architecture, or product plans before coding. Implement the fix and test the Back button. Record the fix and test results in `docs/reports/`, then remove the TODO file and its index entry.

## License

The [custom license](LICENSE) allows personal, client, and commercial use. You may not sell or republish the template itself. When distributing a larger project, include the license where reasonably practical.

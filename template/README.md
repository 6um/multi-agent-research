# __PROJECT__

<One sentence on the research topic, the institution or degree programme, and the repository's visibility.>

See [current status](STATUS.md) for the next step, and find work via the [research goals](PROJECT.md) and the [task index](tasks/INDEX.md). To resume on another machine, read the latest handoff entry in the task's execution.md. For local recovery, see TASK_STATE.md in the root of the current worktree.

| Purpose | Codex | Claude Code |
|---|---|---|
| Resume | `$__PREFIX__-start T-001` | `/__PREFIX__-start T-001` |
| Plan | `$__PREFIX__-plan T-001` | `/__PREFIX__-plan T-001` |
| Review | `$__PREFIX__-review T-001` | `/__PREFIX__-review T-001` |
| Experiment | `$__PREFIX__-experiment E-001` | `/__PREFIX__-experiment E-001` |
| Handoff | `$__PREFIX__-handoff T-001` | `/__PREFIX__-handoff T-001` |

Open new sessions from the repository root. See the [copy-paste prompts](workflow/prompts.md), [shared rules](workflow/RULES.md) and [templates](workflow/templates/). Run `python3 scripts/check_workflow.py` to check links, the task index and skill entry points.

- [Source material](docs/): emails and meetings by date. Decisions, proposals and progress reports go to docs/decisions, docs/proposals, docs/reports.
- [Literature](literature/INDEX.md) links PDFs, notes and [BibTeX](literature/references.bib).
- [Experiments](experiments/INDEX.md) reference the [data manifest](data/README.md). Create src, scripts, tests, configs, notebooks as needed; run outputs go to outputs.
- The thesis or paper grows under thesis/ (or paper/): outline.md, chapters, figures, tables.

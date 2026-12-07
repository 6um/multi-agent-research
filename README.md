# multi-agent-research

A workflow for two coding-agent clients — **Codex** and **Claude Code** — to do academic research together in one Git repository: every task has a single owner, important questions are researched **independently by both agents** before either sees the other's answer, every conclusion traces back to source evidence, and work can be resumed at any time in a new session, another client or on another machine.

中文版：[multi-agent-research-zh](https://github.com/6um/multi-agent-research-zh)

The workflow comes from a real master's thesis project, where it was used through literature review, route evaluation and proposal preparation, and refined through reviews by both agents.

## What it solves

| Problem | What the workflow does |
|---|---|
| After a new session or context compaction, the agent forgets where it was | Per-task spec / plan / execution files + a local `TASK_STATE.md` checkpoint + handoff entries |
| Two agents edit the same file and overwrite each other | One Owner per task; Reviewers and Researchers write only their assigned files, which the Owner merges |
| Asking a second agent to "check" the first one produces agreement, not scrutiny | Two-round research: same baseline, two worktrees, reading boundaries; drafts are exchanged only after both are in |
| Agents confidently invent citations, numbers and run results | Evidence labels, source locations, per-run records, recomputing metrics from raw predictions |
| Agents change the research direction, spend money or send email on their own | Authorisation levels: research trade-offs, paid resources and outgoing material need the user's confirmation |
| The two clients' rules slowly drift apart | One shared rulebook, thin entry points on each client, a script that checks they agree |

## Overview

```mermaid
flowchart TD
    A[New idea / advisor feedback / research question] --> B[Discuss requirements]
    B --> C[Create task and spec]
    C --> D{Independent research needed?}
    D -->|yes| E[Codex researches independently]
    D -->|yes| F[Claude Code researches independently]
    D -->|no| G[Write the plan]
    E --> H[Owner merges and cross-checks]
    F --> H
    H --> G
    G --> I[Other side reviews the plan]
    I --> J[Owner revises]
    J --> K{Important decision?}
    K -->|yes| L[User confirms → D record]
    K -->|no| M[Execute]
    L --> M
    M --> N{Major deviation?}
    N -->|yes| J
    N -->|no| O[Test or experiment]
    O --> P[Analyse results]
    P --> Q[Independent review]
    Q --> R{Accepted?}
    R -->|no| J
    R -->|yes| S[Archive, commit, sync]
```

You can pause, switch session, switch client or hand over at any stage.

## Five-minute start

Requires Python 3.8+ and Git.

```bash
git clone https://github.com/6um/multi-agent-research.git
```

```bash
python3 multi-agent-research/scripts/init.py ~/Projects/TreeThermal --name TreeThermal --prefix tt --git
```

```bash
cd ~/Projects/TreeThermal && python3 scripts/check_workflow.py
```

Then:

1. Fill in `PROJECT.md` (research question and evidence), the division-of-labour table in `workflow/collaboration.md`, and the remote URL in `workflow/git.md`.
2. Open the project root in Claude Code and run `/tt-start`; in Codex run `$tt-start`.
3. Have the second client do a read-only acceptance with [J5](template/workflow/prompts.md#j5-first-acceptance-by-the-second-client), then pick a scenario from the [copy-paste prompts](template/workflow/prompts.md).

Existing projects can adopt it too: `--existing` only adds files and never overwrites; conflicting files are listed for you to merge by hand.

## Repository layout

```
guide/        The method: concepts, collaboration modes, two-round research, review and decisions, handoff and recovery, customising, lessons learned
template/     Skeleton copied into a new project (rules, 5 skills × 2 clients, 13 templates, 50 prompts, check script)
examples/     A complete fictional example: dispatch, two independent drafts, comparison, review, decision
scripts/      init.py generates the skeleton, selftest.sh tests it
```

## Reading order

1. [Core concepts](guide/01-concepts.md): roles, IDs, task lifecycle, authorisation levels
2. [Collaboration modes](guide/02-collaboration-modes.md): four combinations and a suggested division of labour
3. [Two-round independent research](guide/03-blind-research.md): the most valuable part of the workflow
4. [Review and decisions](guide/04-review-and-decisions.md)
5. [Handoff and recovery](guide/05-handoff-and-recovery.md)
6. [Customising](guide/06-customizing.md): prefix, clients, languages, adding skills
7. [Lessons learned](guide/lessons-learned.md)
8. [Example](examples/README.md)

## License

[MIT](LICENSE)

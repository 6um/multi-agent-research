# Collaboration modes

The 50 prompts in the template ([prompts.md](../template/workflow/prompts.md)) are individual operations. Real tasks usually combine them into one of four modes.

## Mode 1: single agent

For small, well-defined tasks, documentation, simple development.

```text
You state the need → agent plans → agent executes → test, record, commit
```

One sentence is enough: `Plan and execute T-XXX, and drive it to acceptance on your own following the project rules.`

Sequence: B3 → F1 → J2.

## Mode 2: one owns, the other reviews (recommended for daily use)

For most formal development and research tasks.

```mermaid
sequenceDiagram
    participant U as You
    participant A as Owner side
    participant B as Reviewer side
    U->>A: Create task and plan
    A->>U: Plan ready
    U->>B: Review the plan
    B->>U: REV report
    U->>A: Handle findings one by one
    A->>U: Revised plan
    U->>A: Approve execution
    A->>U: Implementation and verification
    U->>B: Final review
    B->>U: Acceptance findings
    U->>A: Fix and archive
```

Sequence: B3 → E1 → E3 → F1 → E2 → E4.

## Mode 3: dual independent research

For questions that strongly shape the research: choice of base model, core architecture, novelty, main experimental design, route feasibility. See [two-round independent research](03-blind-research.md).

```text
                 You
                  ↓
           Owner dispatches
          ↙               ↘
 Codex researches     Claude Code researches
          ↘               ↙
            Owner merges
                  ↓
            Cross-check
                  ↓
         You decide (D record)
                  ↓
        Execute / experiment
```

Sequence: D1 → D2 on both sides → D3 → D4 → user decision → B6.

Note that dispatch is **manual**: you open a new session in each worktree and paste the start instruction the Owner generated.

## Mode 4: you lead the learning

For core papers, core algorithms and defence knowledge — the parts you must genuinely master yourself.

```text
Agent explains → you understand and challenge → you propose a design → agent checks
→ you implement or authorise implementation → independent verification → you explain the results back
```

Sequence: C3 → B1 → F3 → E2 → I3.

## Division of labour

Record your division in the table in `workflow/collaboration.md` and adjust it as you see how each performs. The original project's experience:

| Scenario | Lead | Review |
|---|---|---|
| Day-to-day project management, simple code | The side best at engineering execution | As needed |
| Complex algorithms and experiment design | The stronger reasoning model | The other side |
| Literature search, independent research | The side best at long reading and search | The other side |
| Close reading, writing, academic review | Alternate | The other |
| Novelty exploration, route choice | Both independently | You |

The two clients can use models from different vendors, or different tiers of the same vendor. The point is not which model is stronger but **two independent judgements** plus **checkable evidence**.

## Rhythm

- First time opening the project each day: A1.
- Weekly: H4 external matters, J3 weekly plan and review.
- Before advisor meetings H3, after them H2.
- End of a phase: J2 (runs `scripts/check_workflow.py`).
- Scheduled automation needs separate authorisation; long jobs should not depend on one session watching them.

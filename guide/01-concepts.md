# Core concepts

## Three questions

Every instruction to an agent only needs three decisions; the rest (numbering, records, Git, progress) the agents do by the rules:

1. **What**: research, discuss, plan, execute, experiment, review or write?
2. **Who**: which client is the Owner, and does the other review?
3. **How much autonomy**: discuss only → produce a plan → execute an approved plan → complete independently.

## Roles

| Role | Who | May write | Responsibility |
|---|---|---|---|
| User | You | Everything | Research decisions, authorisation, dispatching both clients |
| Owner | Exactly one agent per task | Task files, formal outputs, shared indexes (via the Integrator) | Maintains the plan; executes, verifies, records and commits step by step; integrates others' drafts |
| Reviewer | The other side | Only the reserved `reviews/REV-NN-*.md`, or replies in the conversation | Independent review; does not take ownership |
| Independent Researcher | Round one of two-round research, one per side | Only the assigned `artifacts/r1-*.md` and the local checkpoint | Produces a proposal without seeing the other side's |
| Integrator | An Owner designated by the user during parallel work | Shared indexes, STATUS.md, milestones | Maintains shared files serially in the main worktree to avoid conflicts |

The key constraint: **one Owner per task.** Everyone else's output reaches the repository as a "draft" that the Owner reviews and merges. This prevents two agents from editing the same plan at once.

## IDs

| ID | Meaning | Location |
|---|---|---|
| T-XXX | An independent deliverable (task) | `tasks/T-XXX-slug/` |
| SXX | One step in a task plan | a checkbox in `plan.md` |
| E-XXX | An experiment protocol (one comparison) | `experiments/E-XXX-slug/` |
| RNNN | One actual run of an experiment | `experiments/E-XXX-slug/runs/RNNN/` |
| D-XXX | An important decision | `docs/decisions/D-XXX-slug.md` |
| REV-NN | A review report | `tasks/T-XXX-slug/reviews/` |
| F01… | A finding within a review | inside the REV file |

Commit messages carry IDs so history is searchable: `[T-003][S02] research: check model licences`, `[T-010][E-001][R001] results: record first run`.

## Task lifecycle

```mermaid
stateDiagram-v2
    [*] --> Backlog
    Backlog --> Planning: create spec / plan / execution
    Planning --> Ready: acceptance, dependencies, authorisation clear
    Ready --> InProgress
    InProgress --> Review
    Review --> InProgress: review sends it back
    Review --> Done: spec verified item by item
    InProgress --> Blocked: write unblock condition
    Blocked --> Planning
    Blocked --> InProgress
    Done --> [*]
```

`Cancelled` keeps the reason and outputs.

Each task has three files, each with one job:

- **spec.md**: why, and what counts as done (acceptance criteria).
- **plan.md**: how — steps S01…, each with deliverable path, verification command and pass condition; revisions keep their history.
- **execution.md**: what actually happened — commands, output, failures, deviations, handoff entries. Append-only.

Plus three global files: `tasks/INDEX.md` (the only register of status and Owner), `STATUS.md` (phases and milestones only) and `PROJECT.md` (research goals and confirmed route).

## Authorisation levels

| Level | Examples | Handling |
|---|---|---|
| Autonomous | Routine debugging, more evidence, tests, implementation within approved scope | Just do it; record in execution.md |
| Ask the user first | Research hypotheses, core model or architecture, main data split, metrics, baselines, noticeable schedule or scope changes | Pause the affected steps; give situation, cause, options, costs and recommendation; continue other work |
| Explicit authorisation | Paid resources, exceeding budget, sending material, submitting, publishing | Never without an explicit instruction |

Two skills can only be invoked explicitly by the user: `*-handoff` (commits and pushes) and `*-experiment` (may launch jobs). So an ordinary "that's it for today" never makes an agent push or start a run on its own.

## Evidence discipline

- Record only work that actually happened; keep failures and negative results.
- Distinguish: what the source reports / what this project reproduced / inference / untested hypothesis / advisor requirement / user or agent suggestion.
- Citations rest on the original text, the formal publication record or official code, with version, page and check date; missing fields are marked to-be-verified, never invented.
- A client's private memory is only a lead; facts and decisions must have a source in the repository.
- Model consensus is not evidence: when both agents agree, they still need to point to a source, code or experiment.

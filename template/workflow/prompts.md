# __PROJECT__ copy-paste prompts

This file is the single maintained source of prompt templates. Pick a scenario, copy the code block, and replace the angle-bracket parts, task T-XXX, step SXX, experiment E-XXX and run RXXX. Start from the repository root by default. Independent research is dispatched with D1; D2 runs in a new session in the assigned worktree.

| Purpose | Codex | Claude Code |
|---|---|---|
| Resume | `$__PREFIX__-start T-XXX` | `/__PREFIX__-start T-XXX` |
| Plan | `$__PREFIX__-plan T-XXX` | `/__PREFIX__-plan T-XXX` |
| Review | `$__PREFIX__-review T-XXX` | `/__PREFIX__-review T-XXX` |
| Experiment | `$__PREFIX__-experiment E-XXX` | `/__PREFIX__-experiment E-XXX` |
| Handoff | `$__PREFIX__-handoff T-XXX` | `/__PREFIX__-handoff T-XXX` |

Prompts are written for Codex; in Claude Code replace the leading `$` with `/`. Handoff and experiment are invoked only explicitly by the user. Fill in resource limits before formal runs; sending material externally needs separate authorisation. For read-only work, add "answer in the conversation only".

Day to day you only decide three things: **what** (research, discuss, plan, execute, experiment, review, write), **who** (which client is Owner) and **how much autonomy** (discuss only, produce a plan, execute a plan, complete independently). Numbering, records, Git and progress tracking are done by the agents according to the rules.

## Scenarios

[A Start and resume](#a-start-and-resume) · [B Requirements and planning](#b-requirements-and-planning) · [C Literature and learning](#c-literature-and-learning) · [D Dual independent research](#d-dual-independent-research) · [E Independent review](#e-independent-review)

[F Code and execution](#f-code-and-execution) · [G Experiments and reproduction](#g-experiments-and-reproduction) · [H Advisor and external matters](#h-advisor-and-external-matters) · [I Writing and defence](#i-writing-and-defence) · [J Handoff and maintenance](#j-handoff-and-maintenance)

## Four common combinations

| Mode | Sequence | Suited to |
|---|---|---|
| Single agent | B3 → F1 → J2 | Small, well-defined tasks |
| Owner and reviewer | B3 → E1 → E3 → F1 → E2 → E4 | Most formal development and research tasks. Owner integrates, the other side reviews |
| Independent research | D1 → D2 on both sides → D3 → D4 → user decision → B6 | Model choice, core architecture, novelty, route review |
| User-led learning | C3 → B1 → F3 → E2 → I3 | Close reading of core papers, core algorithms, defence preparation |

Writing tasks can be drafted by one side and citation-checked by the other (I1 → I2 → E3). Experiments can be run by one side and reviewed by the other (G1 → G2 → G3 → G4 → G5 → E4). Use G6 when data arrives and F5 for environment setup.

Schedule manually; scheduled automation needs separate authorisation. Once a week run H4 (external matters) and J3 (weekly plan and review). Use H3 before advisor meetings and H2 after.

[Task index](../tasks/INDEX.md) · [Shared rules](RULES.md) · [Worktree procedure](collaboration.md#two-round-research) · [Record templates](templates/)

## A Start and resume

### A1 First time opening the project today

```text
$__PREFIX__-start
Read-only: report the research phase, recent results, tasks in progress, pending decisions, external dependencies and schedule risks.
Suggest what to do today in priority order and wait for my choice.
```

### A2 Continue a task in a new session

```text
$__PREFIX__-start T-XXX
You are the Owner.
Check the plan, latest execution entry, branch and actual artifacts.
Summarise progress and next step first, then continue the approved plan.
```

### A3 Check task progress only

```text
$__PREFIX__-start T-XXX
Read-only: check the original goal and acceptance criteria.
List actual results, verified and unverified parts, blockers, remaining steps and questions I need to decide.
```

### A4 Recover after an unexpected interruption

```text
$__PREFIX__-start T-XXX
The last session was interrupted unexpectedly.
Check Git, uncommitted work, logs, processes, jobs and artifact integrity.
Look for steps that were completed but not recorded.
Confirm the recovery point, then continue the original plan without re-running steps or resubmitting jobs.
```

## B Requirements and planning

### B1 Discuss an idea

```text
I have an idea: <description>.
Drawing on the existing literature, discuss its scientific basis, room for novelty, technical feasibility, compute cost and biggest risk.
Propose a minimal validation experiment.
Discussion only this round; do not write files.
```

### B2 Create a new task

```text
$__PREFIX__-plan
New task: <description>.
First check whether a related task exists.
Define goal, scope, dependencies, deliverables and acceptance criteria, and create the task files.
Compare alternatives and risks; wait for my confirmation once the plan is ready.
```

### B3 Refine an existing Backlog item

```text
$__PREFIX__-plan T-XXX
Create or complete spec, plan and execution from the task index and research context.
For each step, state the deliverable path, check method and pass condition.
Planning only.
```

### B4 Break down a large goal

```text
$__PREFIX__-plan
Goal: <e.g. design, implement and validate a method>.
Split it into independently acceptable tasks; mark dependencies, parallelism, critical path, must-haves and optional extensions.
Show me the draft breakdown in the conversation first.
```

### B5 Complete a well-defined task autonomously

```text
$__PREFIX__-start T-XXX
You are the Owner.
Goal and scope of authorisation: <fill in>.
If only a Backlog entry exists, create and commit the plan with __PREFIX__-plan first. If a plan exists, check its version and authorisation.
Execute authorised steps per F1, verifying, recording and committing step by step.
Decide routine details yourself; ask me first about important research trade-offs, scope changes, costs and major schedule risks.
```

### B6 Record a decision

```text
On <topic>, I choose <option> because <reason>.
Create docs/decisions/D-XXX-slug.md from workflow/templates/decision.md with status Accepted, stating the confirmation date and that this instruction is the source.
Link supporting evidence and rejected options, and state the re-evaluation triggers.
Update PROJECT.md and the plans of affected tasks, committing step by step.
```

## C Literature and learning

### C1 Screen a new paper

```text
Screen literature/<file name>.
Check title, authors, year, DOI and existing citation keys.
Summarise the problem, contributions, relation to this project, value of a close reading and priority sections.
Update the index and any necessary citation records.
```

### C2 Full close reading

```text
Read <PDF path> closely.
In the context of my project, explain motivation, design trade-offs, mathematical principles, training data and experiments.
Demonstrate the core equations with numbers, and discuss alternatives, limitations and open problems.
Save notes using the paper template, citing pages, equations and figures.
Use a close-reading skill if this client has one.
```

### C3 Learning-oriented reading

```text
Help me truly understand <paper>.
First draw a knowledge map, then go block by block through the research question, method, equations, implementation and experiments.
After each block wait for me to explain it back before continuing.
Finally point out my misunderstandings.
Stay in the conversation by default. If saving is needed, append my explanations and remaining open questions to the "Limitations and transfer" section of that paper's notes; do not create a separate status file.
```

### C4 Topic search

```text
$__PREFIX__-plan T-XXX
Design a search strategy for <topic> and carry out a standard survey.
Cover original papers and official code in the relevant fields.
Record queries, scope and screening criteria.
Compare representations, architectures, training, data, cost, openness and transfer value; save a synthesis note and a close-reading list.
```

### C5 Cross-paper comparison

```text
Compare <list of papers>.
Align evidence by problem, method lineage, data, model size and experimental conditions.
Point out comparable results, possible confounders, each paper's limitations and implications for the project.
Write to literature/synthesis/ using the synthesis template.
```

### C6 Trace a line of research

```text
Starting from <paper>, follow its references and later citations to find the method's origins, baselines, improvements, competing methods and usable implementations.
Give the method lineage, evidence sources and a reading order.
```

### C7 Check novelty

```text
Test the novelty of <method or hypothesis>.
Actively search for similar work under different terminology.
For each paper, give the closest existing method, overlap, possible differences, evidence gaps and a suggested reframing of the contribution.
Cite original sources and state the search boundaries.
```

## D Dual independent research

### D1 Owner prepares the dispatch

```text
$__PREFIX__-plan T-XXX
Following collaboration.md, write a neutral spec and input list, and check whether the baseline leaks conclusions.
Write one dispatch list per side from templates/dispatch.md.
Commit the dispatch baseline and create two independent branches and worktrees from it.
Generate a start instruction for each side with absolute directory, branch, full SHA, allowed inputs and unique output path.
Dispatch only this round.
```

### D2 Independent researcher submits

```text
You are the Independent Researcher for T-XXX.
Worktree <absolute path>, branch <branch>, common baseline <full SHA>, allowed inputs <spec and sources>, output <assigned path>.
Verify the workspace first and respect the round-one reading boundaries.
Independently propose approaches, counter-examples, evidence, costs and discriminating experiments.
Write only the assigned draft and local checkpoint; report only completion status and path.
Say so if you have been exposed to the other side's conclusions.
```

### D3 Merge and synthesise both drafts

```text
Both T-XXX drafts are in.
As Owner, check each branch's actual diff, commit by path and integrate; confirm both drafts are complete before exchanging them.
List consensus, findings unique to each, conflicts, shared omissions, the best-supported approach and disagreements needing verification.
Give an overall recommendation and open questions.
```

### D4 Resolve a disagreement

```text
The two sides disagree on <content>.
Re-check original sources, assumptions and evaluation criteria; decide using official implementations, mathematical derivation or a minimal discriminating experiment design.
Record the disagreement and the basis for its resolution.
If the evidence is insufficient, state what result would change the conclusion; experiments need separate authorisation.
```

## E Independent review

### E1 Review a plan

```text
$__PREFIX__-review T-XXX
The original Owner stays unchanged.
Independently review the scientific soundness, completeness, cost, feasibility and acceptance criteria of the spec and plan.
Look for wrong assumptions, omissions, over-engineering and simpler alternatives.
Write findings as Blocking, Major, Minor in the reserved reviews/REV-NN-agent-topic.md and hand it to the Owner.
```

### E2 Review code

```text
$__PREFIX__-review T-XXX
Review <branch or commit range>.
Check against requirements: algorithm, inputs and outputs, dimensions, coordinate systems, units, preprocessing, edge cases, train/inference consistency, performance and tests.
Give location, impact and a re-verification method for every finding.
```

### E3 Owner handles findings

```text
Verify <report or path>.
For each finding record accepted, partly accepted, rejected or deferred, with reasons.
Deferred items name the task and when they will be handled.
Fix, re-verify, record and commit step by step within the authorised scope.
Escalate major disagreements to me.
```

### E4 Re-review after fixes

```text
$__PREFIX__-review T-XXX
Read-only re-review of <commit range>.
Against <previous report>, check each original issue, new regression risks and the acceptance criteria; distinguish verified, partly verified and unverified, with evidence.
```

## F Code and execution

### F1 Full execution

```text
Execute the currently approved plan for T-XXX.
As Owner, implement, test, record and commit step by step.
Handle routine problems yourself; for major research deviations pause the affected steps and give me options.
```

### F2 Execute one step only

```text
Execute only step SXX of T-XXX.
First explain the approach and data flow; afterwards explain the code structure, inputs and outputs, key parameters and how it was verified.
Test, record and commit this step, then stop.
```

### F3 I write the code myself

```text
I will implement step SXX of T-XXX myself.
Act as a tutor: explain the mathematics, module boundaries, inputs and outputs, implementation order, testing approach and common mistakes.
Do not provide a full implementation or modify code yet; review it once I am done.
```

### F4 The plan breaks

```text
T-XXX ran into <problem>.
From the original assumptions and evidence, determine whether the cause is implementation, environment, data or method.
Explain the impact on the plan, the options, their costs and your recommendation.
Wait for my confirmation before changing the core approach.
```

### F5 Environment and compute setup

```text
Set up the runtime environment for T-XXX on <cluster or local machine>.
Record OS, drivers, CUDA, language runtime and dependency versions; generate and commit a lockfile.
Verify hardware availability and model loading with a minimal script.
I do logins, passwords and two-factor authentication myself; you neither read nor store credentials.
Write scheduler and submit commands into workflow/experiments.md only after they have worked.
```

## G Experiments and reproduction

### G1 Design the protocol only

```text
$__PREFIX__-experiment T-XXX
Hypothesis: <fill in>.
Plan baseline, experimental groups, variables, split, training, metrics, ablations, seeds, repetition strategy, budget, stopping conditions and interpretation criteria.
Complete the protocol and config plan, then stop.
```

### G2 Small-scale validation

```text
$__PREFIX__-experiment E-XXX
Run a smoke test within <device, sample count, time, cost ceiling>.
Check loading, inputs, forward pass, training, parsing, metrics and records.
Save config, command, environment and results, then stop and wait for authorisation of the formal run.
```

### G3 Formal run

```text
$__PREFIX__-experiment E-XXX
Approved: run protocol <version> formally on <environment>.
Budget <ceiling>, maximum <time>, retries allowed <scope>.
First check existing jobs and the smoke results.
As soon as submission succeeds, record job ID, log location, query command and reproduction info in run.yaml.
Query the actual status once, distinguishing queued, running, done and failed, then end this round. If the submission outcome is unclear, check for duplicates first.
Come back periodically with G4. Scheduled checks need separate authorisation; long jobs do not rely on one session watching them.
```

### G4 Resume a run

```text
$__PREFIX__-experiment E-XXX/RXXX
Check the actual job, logs, checkpoints, resources and training progress.
By default check once and report status and next step. Continuous monitoring or scheduled checks need separate authorisation.
Resume only within the original authorisation and avoid duplicate submissions.
```

### G5 Analyse results

```text
$__PREFIX__-experiment E-XXX
Analysis only.
Recompute metrics from raw predictions; check protocol deviations, baseline fairness, per-class performance, failure cases, errors and alternative explanations.
Judge what support the hypothesis received; save analysis, figures, evidence paths and conclusions suitable for the paper.
Propose the next discriminating experiment.
```

### G6 New data arrives

```text
$__PREFIX__-start T-XXX
New data is at <path>, source <email or meeting path>, licence scope <fill in>.
Access the raw data read-only. Following data/README.md, write the shareable manifest to data/manifests/: file list, byte sizes, SHA-256, format, key metadata, missing values and label format.
Confirm the actual raw data path is outside the repository or git-ignored.
Propose a split and a leakage check; execute the split only after I confirm.
```

## H Advisor and external matters

### H1 An email arrives

```text
I updated docs/emails/<path>.
Read the new body and compare it with quoted history and the plan.
Extract advisor requirements, suggestions, new information, open questions, time and resource constraints.
List affected tasks and decisions; confirm with me before adjusting the core direction.
```

### H2 After a meeting

```text
New meeting notes at <path>.
Organise confirmed decisions, suggestions, my commitments, material the advisor will provide, doubtful transcript passages and items due before the next meeting.
Cite locations in the original, check tasks, decisions and the schedule, update the necessary records and list questions to confirm.
```

### H3 Prepare a report or email

```text
Prepare a draft report or email in __OUTPUT_LANG__ for <audience> for <date>.
Organise findings, results, difficulties, technical choices, help needed from the advisor and the next phase plan, based on actual progress since the last meeting.
Add an explanation in __WORK_LANG__ and likely questions.
Prepare material only.
```

### H4 External matters check

```text
Read-only check of external matters: data access, compute, school or institutional procedures, advisor meetings, sending material.
For each, list who we are waiting on, latest date, last contact, next check date and next action; mark unknown deadlines as to-be-verified.
Highlight what needs my action today and draft emails if needed.
Drafts only; do not send.
```

### H5 Revise from advisor comments

```text
The advisor's feedback on <file> is at <path or pasted content>.
Classify each item as must change, suggested change or needs clarification, citing the location in the original.
After revising, give an item-by-item comparison table.
List trade-offs I need to decide separately, and attach key points for a reply to the advisor; do not send.
```

## I Writing and defence

### I1 Draft a chapter

```text
Plan and write <chapter>.
First outline the argument structure, then write a first draft in __OUTPUT_LANG__.
Link key claims to literature, experiments, strength of evidence and missing material.
Reuse existing terminology and notation; distinguish hypotheses from measured findings.
```

### I2 Paper and citation review

```text
$__PREFIX__-review T-XXX
Rigorously review <file or chapter> for scientific soundness, logic, citation support, novelty, reproducibility, consistency between numbers and experiments, over-claiming and text–figure contradictions.
Give specific locations, evidence and suggested revisions.
```

### I3 Mock defence

```text
Act as a defence committee or reviewer and question me round by round on topic choice, method choice, core contribution, fairness of comparisons, data limitations, novelty, explanation of failures and related work.
Ask one question at a time; after my answer, evaluate gaps and improvements before continuing.
```

### I4 Generate paper figures

```text
Generate figure <number> for <chapter>.
Start only from the raw metrics or predictions of E-XXX; put the script in scripts/ and the figure in thesis/figures/.
Record input paths, commit, command and data version.
Check that the numbers in the figure match analysis.md and the text before committing.
```

### I5 Defence slides

```text
From the finalised thesis, plan the structure of a <length>-minute defence slide deck in __OUTPUT_LANG__.
Each slide makes one claim with its evidence, citing figure numbers and E/R numbers.
Add speaker notes in __WORK_LANG__ and likely questions.
All numbers come from the final version of the thesis.
```

## J Handoff and maintenance

### J1 Hand off and switch session

```text
$__PREFIX__-handoff T-XXX
Hand over to <target client or new session>.
Check the workspace, open questions, jobs and verification results.
Write the entry into execution.md per the template, refresh the local checkpoint, commit and sync the remote.
Produce a takeover instruction with role, final SHA, permissions and next step.
The successor verifies with A2 and continues.
```

### J2 Phase check

```text
Read-only check of goals and direction, tasks and outputs, experiment reproducibility, literature and citations, open review findings, Git sync, schedule risk and next-phase priorities.
Run python3 scripts/check_workflow.py; give the report and recommendations first, and wait for my confirmation before important changes.
```

### J3 Weekly plan and review

```text
Read-only review of this week: plan completion, deviations, new risks, open review findings, and the margin to key milestones.
Give 3–5 priorities for next week, stating which side does each and which template to use.
Update STATUS.md only after I confirm.
```

### J4 Change the workflow

```text
$__PREFIX__-plan
Workflow problem: <description>.
Do not change the rules yet. Match an existing task first: small fixes append a maintenance entry, an independent deliverable gets a maintenance task. List the affected rules, skills, templates and prompts.md.
Propose the change and how to check it; execute after my confirmation, then have the other side review it.
```

### J5 First acceptance by the second client

```text
/__PREFIX__-start T-000 read-only acceptance, role Reviewer; the original Owner stays unchanged.
First list the five __PREFIX__-* skill names actually registered in this session, distinguishing visible at runtime from present only on disk.
Read the entry file, shared rules, the latest T-000 handoff entry and any local checkpoint; check Git and remote sync status.
State the current goal, what is done, remaining work, the round-one reading boundaries for independent research, the next step and decisions the user must make.
Independently review whether the handoff can be resumed, whether the two sides' rules agree and whether experiments are traceable. Give Blocking/Major/Minor findings with evidence and re-verification methods.
Return conclusions and unverified items in the conversation only; do not change files, commit, push, send email or start experiments.
```

If the command is not recognised, paste the same text into an ordinary conversation, ask it to read workflow/skills/__PREFIX__-start.md first, and report that the command failed. Hand the output to the Owner; close T-000 once acceptance passes.

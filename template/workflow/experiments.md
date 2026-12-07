# Experiments and reproduction

A T may reference several Es, and an E may be reused by several Ts. An E defines a comparison protocol; an R is one actual run. Allocate a unique E-XXX-slug from experiments/INDEX.md and the disk; runs increment within that experiment's runs/RNNN/.

1. Define hypothesis, variables, data split, metrics, budget, stopping and interpretation criteria in advance with templates/protocol.md. Configs go in configs/. Verify data permissions, leakage between splits (including overlap from spatial or temporal proximity) and baseline fairness.
2. Commit code and configs; formal runs are forbidden while the worktree has uncommitted changes. First run a smoke test as its own Run, checking samples, outputs, metrics and resource use, before launching the formal run. Ask the user before exceeding budget or changing the main protocol.
3. Record every attempt with templates/run.yaml. Save a sanitised, re-runnable command.sh, the effective config, environment.txt, metrics.json and summary.md. Large logs, weights and raw predictions go to outputs/ or the server, registered with path and SHA-256. Explain any missing metric. Record the job ID before leaving.
4. Before resuming, query the scheduler, logs and artifacts; never conclude a run has finished from the conversation alone. A failure keeps its last state and diagnosis; a retry creates a new Run linked to the old ID. Analysis distinguishes smoke, formal, failed and excluded runs.
5. Write analysis.md from templates/analysis.md and update the experiment index. Figures go in figures/ with their generating scripts and commands. Paper figure → analysis → E/R → metrics, config, command → commit and data version. Reviewers recompute key numbers from raw predictions.

## Compute environment

<Fill in only after it has been verified in practice: device or cluster, scheduler, queues, submit and query commands, environment and lockfile paths. Logins, passwords and two-factor authentication are done by the user personally; agents neither read nor store credentials.>

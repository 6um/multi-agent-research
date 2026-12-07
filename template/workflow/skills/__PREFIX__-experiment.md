# __PREFIX__-experiment

1. Read workflow/experiments.md, data/README.md, the related task and experiments/INDEX.md. Distinguish planning, actual runs, resuming and analysis. Without authorisation to execute, only prepare the protocol.
2. Create the protocol and configs/ in experiments/E-XXX-slug per workflow/templates/protocol.md and register it in the index. Confirm split, resources, stopping conditions and committed version; smoke test first, then formal. When resuming, check job ID, logs and artifacts first.
3. Each launch gets its own runs/RNNN/; copy the run.yaml and summary.md templates and fill them in with what actually happened: command, environment, config, metrics and retries. Build the evidence chain with the analysis.md template, update the index and task log. Report reproducibility, limitations and next steps.

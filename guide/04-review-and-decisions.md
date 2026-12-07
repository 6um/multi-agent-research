# Review and decisions

## Review reports (REV)

The Reviewer writes only one reserved file, `tasks/T-XXX-slug/reviews/REV-NN-agent-topic.md`, or, for read-only requests, replies only in the conversation. Format: see the [review template](../template/workflow/templates/review.md).

The header states: date, Reviewer (client and model), version or full SHA under review, which source evidence was consulted, which checks were actually performed and what was **not** verified.

Each finding gets its own section:

```markdown
## F02 · Major · One sentence stating the problem

- **Location and evidence**  file and line, source page, recomputation
- **Fix and re-verification**  what to change, how to verify it, the pass condition
- Owner disposition: accepted / partly accepted / rejected / deferred, reasons, re-verification result
```

Severity:

| Level | Meaning |
|---|---|
| Blocking | Prevents acceptance. Unresolved, the conclusion does not hold or will mislead later work |
| Major | Affects credibility. Must be handled, or the risk explicitly accepted |
| Minor | Local improvement |

Good reviews are **re-verifiable**: commands that can be re-run, numbers that can be recomputed, pages that can be looked up. In the original project the most valuable findings came with a recomputation script or derivation, so the Owner could verify them independently before accepting.

## The Owner handles findings

The Owner independently verifies every finding before responding (prompt E3), and writes the disposition back under the same finding:

- **Accepted**: fixed, with the re-verification result.
- **Partly accepted**: which part, and why.
- **Rejected**: with evidence.
- **Deferred**: to which task, and when.

Major disagreements go to the user. After fixing, the Reviewer can do a read-only re-review (prompt E4), separating verified, partly verified and unverified.

## Decision records (D)

When a trade-off affects research hypotheses, the core method, the data split, metrics, baselines, schedule or scope, write `docs/decisions/D-XXX-slug.md`. Format: the [decision template](../template/workflow/templates/decision.md); example: [examples/docs/decisions/D-001-fusion-strategy.md](../examples/docs/decisions/D-001-fusion-strategy.md).

- **Proposed**: the agent proposes, listing options, evidence, costs and counter-examples.
- **Accepted**: after the user confirms, with the confirmation date and source (which session, which instruction). Update PROJECT.md and the plans of affected tasks.
- **Superseded**: when replaced by a new decision, mark the old one and link both ways.

Every decision states its **re-evaluation triggers**: what evidence should reopen it.

An efficient pattern is the **decision list**: at the end of a route review, the Owner numbers every open question (each with a recommendation and reasons), the user replies item by item ("as recommended" or a change), and the Owner turns them into D records in one go.

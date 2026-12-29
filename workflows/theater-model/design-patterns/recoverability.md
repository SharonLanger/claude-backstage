# Recoverability

A failed check and an interrupted session call for different responses. The Stage Manager uses `progress.md` and the verification reports to decide what to do next.

## When a check fails

Suppose the Director approves two fixes and the Lead delivers only one. The Checklist Agent reports the omission. The Stage Manager sends the **same Lead** back to correct it, then calls a **fresh Checklist Agent** to repeat the full checklist. [See the recorded attempts](../model/execution/examples.md).

The Lead gets at most two retries per Act per Run. If the Lead is unavailable, a replacement needs enough information to continue. The Stage Manager asks the Director when retries run out, the cause is unclear, an earlier Act is at fault or the correction needs a change of scope or permissions.

A [documented exception](../model/guidelines/exception-guidelines.md) preserves the failed verdict. Only the Director can approve a Gate.

## After an interruption

The Stage Manager checks the saved state and linked evidence, then resumes at the last confirmed step. If the outcome is uncertain, the Stage Manager asks the Director before repeating work. An interruption alone consumes no retry.

[Read the recovery rules](../model/execution/recovery.md)

## Patterns implemented

| Pattern | Family | How the Theater Model applies it |
|---------|--------|----------------------------------|
| [Bounded Retry](https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-patterns/agent-patterns.html) | I — Reliability & Recovery | The Lead gets an initial attempt and up to two corrective attempts per Act per Run. |
| [Checkpoint and Resume](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns) | I — Reliability & Recovery | The Stage Manager checks `progress.md` and linked evidence before resuming. |
| [Fresh verification on retry](https://www.anthropic.com/engineering/building-effective-agents) | I — Reliability & Recovery | The Lead normally retains context for the correction. A fresh Checklist Agent then reruns all checks, including those that passed. |
| [Human Escalation](https://www.anthropic.com/engineering/building-effective-agents) | I — Reliability & Recovery | The Stage Manager shares the attempts, evidence and decision the Director needs to make. |
| [Human-in-the-Loop Checkpoint](https://www.anthropic.com/engineering/building-effective-agents) | K — Human Control | The Stage Manager pauses at every Gate until the Director approves. |
| [High-Risk Action Gate](https://www.anthropic.com/engineering/building-effective-agents) | K — Human Control | The Play author can put a Gate before a consequential Act to review the proposed work. |
| [Failure-Threshold Escalation](https://www.anthropic.com/engineering/building-effective-agents) | K — Human Control | If the Lead exhausts the retries, the Stage Manager stops and asks the Director. |
| [Independent Verifier](https://www.anthropic.com/engineering/building-effective-agents) | D — Verification & Evaluation | The Checklist Agent assesses the outputs against the checklist in a separate context. |
| [Evidence-Based Completion](https://www.anthropic.com/engineering/building-effective-agents) | D — Verification & Evaluation | Each verification report records the evidence and verdict. Any qualifying exception must preserve a failed verdict. |
| [State Machine](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns) | L — Memory & State | The Stage Manager follows the [lifecycle](../model/execution/lifecycle.md) and records changes in `progress.md`. |
| [Maker-Checker](https://www.anthropic.com/engineering/building-effective-agents) | C — Orchestration | The Lead and Cast produce the work. The Checklist Agent verifies it. |
| [Programmatic Gate](https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-patterns/agent-patterns.html) | H — Deterministic Control | A checklist can require a script or test to verify an output. The Stage Manager still needs explicit human approval at a Gate. |
| [P4 — Separate Generation From Verification](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system) | Principle | The Stage Manager calls the verifier independently of the Lead and Cast. |
| [Minimal-Context Handoff](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | E — Context Engineering | The next Act reads the files relevant to its assignment. |
| [Artifact-Based Handoff](https://www.anthropic.com/engineering/building-effective-agents) | E — Context Engineering | The Act publishes shared outputs in `handoffs/<act>/`. The Checklist Agent records its findings in `verifications/<act>/`. |

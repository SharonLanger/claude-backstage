# Design patterns

How does a new agent pick up a task without inheriting a whole conversation? What should happen when a check fails? This guide connects those questions to decisions in the [Theater Model](../README.md).

The [pattern index](pattern-summary.md) contains **33 patterns, 2 principles and 2 anti-patterns**. The labels and mappings are specific to this project. Each entry links to related guidance from Anthropic, OpenAI, Google, Microsoft, AWS or OWASP.

## Four design goals

| Guide | Design decision | What to look for |
| --- | --- | --- |
| [Consolidation](consolidation.md) | Keep the plan, progress, handoffs and verification reports in one Play folder. | Can someone reconstruct a Run from its files? |
| [Cache efficiency](cache-efficiency.md) | Keep shared instructions stable and load task-specific inputs separately. | Which parts of a prompt can a runtime reuse across calls? |
| [Recoverability](recoverability.md) | Record confirmed progress, limit retries and escalate unresolved failures. | Who acts when a check fails or a session ends? |
| [Minimal context](minimal-context.md) | Give each role a defined set of inputs and a narrow assignment. | What does the agent actually need for its task? |

A single decision can serve several goals. For example, a Lead publishes its work to `handoffs/<act>/`. The next Lead can read the result directly, and a replacement Stage Manager can inspect it when resuming a Run.

[Compare the mappings](pattern-summary.md#all-patterns) · [Original publications](pattern-summary.md#source-publications)

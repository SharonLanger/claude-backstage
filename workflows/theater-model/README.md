# ![Theater Model](assets/theater-model.svg)

Give each agent a role, define what it can change, and decide where the team must wait for your approval. A separate agent checks the work against criteria you set.

## Eight agents reviewed my skill. None of them could edit it.

I built `sl-blueprint-run` with the Theater Model. For about six months, it’s been my go-to Claude Code skill for shipping features to production.

Only the **Skill Change Agent** could apply a fix. I decided when the team could move to the next milestone.

<!-- When the interactive walkthrough is published, link this picture to its #cast section and remove the Coming soon labels. -->
<picture>
  <source media="(max-width: 640px)" srcset="assets/blueprint-preview-mobile.svg" />
  <img src="assets/blueprint-preview.svg" alt="Production case study. Meet the cast and follow a fix in sl-blueprint-run. Launch interactive case study — coming soon." />
</picture>

[How a Play runs](#how-a-play-runs) · [Design patterns](#built-on-established-design-patterns) · [Quick start](#quick-start) · [Examples](#examples) · [Documentation](#full-documentation)

## How a Play runs

A **Play** is a plan. It defines a goal, a sequence of **Acts** and any **Gates** where you want to review the work. A **Run** is one execution of that plan.

In this [example Run](model/execution/examples.md#example-2-mid-run-with-a-retry), **you approved two fixes. The Lead delivered only one.**

<picture>
  <source media="(max-width: 640px)" srcset="assets/how-a-play-runs-mobile.svg" />
  <img src="assets/how-a-play-runs.svg" alt="The Stage Manager assigns an Act to a Lead, who delegates to the Cast. A failed check sends the work back to the Lead. A fresh Checklist Agent checks again. At a Gate, the Director decides." />
</picture>

1. The **Checklist Agent** catches the missing fix and records a failed check.
2. The **Stage Manager** sends the report back to the same Lead. The Lead applies the second fix.
3. A **fresh Checklist Agent** runs the entire checklist again. The Stage Manager records both attempts in `progress.md` and starts the next Act.
4. At the final **Gate**, the team presents the results and waits for your decision.

## Built on established design patterns

[Anthropic describes splitting a review into independent checks](https://www.anthropic.com/research/building-effective-agents). In `sl-blueprint-run`, each of the eight reviewers scored one dimension. A separate agent combined their scores into one report.

The Theater Model draws on [published guidance](design-patterns/pattern-summary.md#source-publications) from Anthropic, OpenAI, Google, Microsoft, AWS and OWASP. These are five of the design decisions you can reuse in your own Play.

| Pattern | How it works in a Play |
| --- | --- |
| [Context isolation](model/runtime/context-loading.md) | Each agent loads its own instructions and inputs. The Lead starts without the Stage Manager’s conversation history. |
| [Independent verification](model/agents/checklist-agent.md) | A fresh agent checks the outputs and writes a separate report for each attempt. |
| [Human approval](model/agents/director.md) | At a Gate, the Stage Manager presents the evidence and waits for your explicit approval. |
| [Checkpoint and resume](model/schemas/progress-md.md) | After an interruption, the Stage Manager reads `progress.md` and the linked evidence to find the last confirmed step. |
| [Bounded retries](model/execution/recovery.md) | Each Act gets at most two retries per Run. If the team still needs help, the Stage Manager asks you. |

[Explore the design decisions](design-patterns/README.md) · [Browse 33 patterns, 2 principles and 2 anti-patterns with sources](design-patterns/pattern-summary.md)

## Under the hood

### Meet the cast

| Role | Responsibility |
| --- | --- |
| [Director](model/agents/director.md) | You set the goal and decide at Gates. |
| [Stage Manager](model/agents/stage-manager.md) | Coordinates the Run, calls Leads and the Checklist Agent, and maintains `progress.md`. |
| [Lead](model/acts/roles.md#lead) | Owns one Act, assigns specialist work and publishes the result. |
| [Cast](model/acts/roles.md#cast) | Optional specialists. Each takes one assignment from the Lead and reports back to that Lead. |
| [Checklist Agent](model/agents/checklist-agent.md) | Runs every check independently and records the evidence and verdict. |

### Quick start

1. Copy the [Play template](template/) into a new folder. Use a fresh copy for each Run.
2. Fill in [play.md](template/play.md) with the goal, Acts, checklists and Gates. Match the rows in [progress.md](template/progress.md) to that sequence.
3. Copy the [Act folder](template/acts/act-01-SLUG/) for each Act. Define its Lead, optional Cast and expected outputs. Update the management files and role references.
4. Put shared inputs in `reference/` and Act-specific inputs in `props/`. Follow the [10-step setup guide](template/README.md) to check your Play.
5. Open the prepared folder with an agent that can delegate work and read and write files. Give it this prompt.

> Act as the Stage Manager for this Play. Read `management/stage-manager.md`, `management/play-rules.md`, `play.md` and `progress.md`. Start from the last confirmed state. Delegate each Act to its Lead, call a fresh Checklist Agent to verify the outputs, and record the results in `progress.md`. Stop at each Gate and wait for my decision.

### Architecture

**Files carry the work between Acts.** The Lead and Cast use `stage/` for drafts and publish outputs to `handoffs/<act>/`. The Checklist Agent writes a report to `verifications/<act>/`. Only the Stage Manager updates `progress.md`.

<details>
<summary><strong>What happens if a check fails or the session ends?</strong></summary>

- **A correctable failure** goes back to the same Lead with the failure report. A new Checklist Agent then repeats every check. Rechecking alone does not consume a Lead retry.
- **The Stage Manager stops for your decision** if the cause is unclear, an earlier Act is at fault or the Lead runs out of retries.
- **An interruption** does not count as a failure. The Stage Manager checks the saved evidence and asks you before repeating work with an uncertain outcome.
- **A documented exception** can allow progress when a failed check has a known cause, leaves outputs and downstream assumptions valid, and poses negligible risk. The failed verdict stays on record. Every Gate still requires your approval.

[Recovery rules](model/execution/recovery.md) · [Exception guidelines](model/guidelines/exception-guidelines.md) · [File permissions](model/workspace/permissions.md)

</details>

### Examples

The [annotated Play definitions](model/play/examples.md) show two ways to improve a skill.

| Start with | Act sequence | When to use it |
| --- | --- | --- |
| Test results | Test → Fix → Review | You have tests that can expose a failure. |
| A quality review | Review → Fix → Test | You want to agree on a fix list before changing anything. |

[Compare Lead-only and team Acts](model/acts/examples.md) · [See the production workflow behind the case study](../iterative-engineering/README.md)

### Scope and limitations

Acts run one at a time, in order. A Lead can delegate to several specialists within an Act. The model does not support parallel Acts, conditional branches, loops across Acts, automatic backward recovery or real-time messaging between agents.

### Full documentation

<details>
<summary><strong>Choose a reading path</strong></summary>

- **Five-minute orientation** — [Overview](model/overview/what-is-theater-model.md) · [Glossary](model/overview/concept-glossary.md) · [Walkthrough](model/overview/how-a-play-runs.md)
- **Write a Play** — [Execution flow](model/execution/flow.md) · [Author a Play](model/play/writing-guide.md) · [Define Acts](model/acts/writing-guide.md) · [File schemas](model/schemas/) · [Workspace layout](model/workspace/folder-structure.md)
- **Explore the full model** — [Agent responsibilities](model/agents/) · [Runtime settings](model/runtime/settings-and-defaults.md) · [Mandatory rules](model/rules/) · [Guidelines](model/guidelines/)

</details>

<details>
<summary><strong>Folder guide</strong></summary>

| Folder | Contents |
| --- | --- |
| [model/overview](model/overview/) | Concepts, glossary and a walkthrough of a Run |
| [model/execution](model/execution/) | Lifecycle, progress examples and recovery |
| [model/play](model/play/) | Play definition, authoring guide and annotated examples |
| [model/acts](model/acts/) | Act definitions, Lead and Cast roles, writing guide and examples |
| [model/agents](model/agents/) | Director, Stage Manager, Checklist Agent and verification rules |
| [model/runtime](model/runtime/) | Context loading, identity and settings |
| [model/workspace](model/workspace/) | Locations and read/write permissions |
| [model/schemas](model/schemas/) | Format of each Play file |
| [model/rules](model/rules/) | Authority, delegation and truthfulness |
| [model/guidelines](model/guidelines/) | Checklists, verification, exceptions and Director decisions |
| [template](template/) | Copyable Play with management files, an Act skeleton and empty workspaces |
| [design-patterns](design-patterns/README.md) | Pattern mappings and sources |
| [assets](assets/) | Banner, case study preview and execution diagrams |

</details>

---

[← Workflows](../README.md) · [Iterative Engineering →](../iterative-engineering/README.md)

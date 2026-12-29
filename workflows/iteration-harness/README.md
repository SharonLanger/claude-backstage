# ![Iterative Engineering — How agents build and improve. Four acts, twelve agent roles, eight review dimensions, three feedback loops.](assets/iterative-engineering.svg)

**Iterative Engineering** is a workflow for developing Claude Code skills. You define a milestone and lock its tests. Agents improve the skill against those tests and bring you the evidence for the next decision.

## What happens when agents build an orchestrator for other agents?

I used this workflow to build **`sl-blueprint-run`**. For about six months, it’s been my go-to skill for shipping features to production.

The orchestrator runs a blueprint in phases. Each phase can use one agent or a team working in parallel. I can verify the work at checkpoints between phases and resume an interrupted run where it left off.

**Follow the test failures, fixes, and review decisions that shaped the orchestrator.**

![Interactive case study coming soon. A checkpoint between phases verifies the work of a single agent before a parallel team begins.](assets/blueprint-preview.svg)

[How it works](#how-it-works) · [Under the hood](#under-the-hood) · [Quick start](#quick-start) · [Example walkthrough](#example-walkthrough) · [File tree](#file-tree)

## How it works

Passing every test triggers a review. **Only the human Director can approve the next milestone.**

![Three feedback loops. Failed tests trigger a fix and retest. Blocking review findings send the skill back through the same tests. Human approval starts the next milestone.](assets/feedback-loops.svg)

1. **Test and fix.** The Runner coordinates tests against locked assertions. If a test fails, the Reasoner diagnoses the failure and writes fix instructions. The Skill Change Agent backs up the skill, applies the fix, and hands it back for a full rerun.
2. **Review and fix.** Once the tests pass, reviewers inspect the skill from eight angles. The Reasoner decides which findings warrant changes. Every change goes back through the same suite and another review.
3. **Advance the milestone.** When all tests pass and no blockers remain, the Main Agent presents the evidence to you. On approval, the team saves a baseline, carries forward relevant tests, and adds coverage for the next capability.

[Read the nine-step algorithm](harness-core/docs/iteration-algorithm.md) · [Follow the iteration guide](harness-core/iteration-guide.md)

## Under the hood

### The Theater Model

The [Theater Model](../theater-model/README.md) separates coordination from execution. You are the **Director**. The **Main Agent** reads the last result, selects the next act, and delegates it to a lead. Each lead coordinates its own cast.

| Act | Lead | Cast | Responsibility |
| --- | --- | --- | --- |
| [Test](harness-core/roles/act-test-runner/act-test-runner.md) | Runner | Orchestrator, Verifier, Reporter | Run each scenario, check assertions, and report results. |
| [Reason](harness-core/roles/act-reasoning/act-reasoning.md) | Reasoner | Comparator | Diagnose failures, compare versions, and write decisions. |
| [Change](harness-core/roles/act-skill-change/act-skill-change.md) | Skill Change Agent | Backup Agent | Save a snapshot and apply the requested change. |
| [Review](harness-core/roles/act-review/act-review.md) | Review Skill Agent | Dimension Reviewers, Protocol Verifier, Synthesis Agent | Score the skill, check handoffs, and produce a verdict. |

**Agents hand off work through files.** Each agent reads the act rules first, then its role file. A failing assertion leads to a [decision](harness-core/decisions/README.md) and, if needed, [fix instructions](harness-core/skill/README.md). Only the Skill Change Agent edits the skill. It cannot run the tests or certify its own fix.

### Eight reviewers, one scorecard

![Eight independent reviewers score dimensions D1 through D8 in parallel. The Protocol Verifier then checks handoffs, and the Synthesis Agent combines the evidence.](assets/parallel-review.svg)

Each reviewer scores one dimension out of 10. After all eight scores arrive, the **Protocol Verifier** checks whether each agent produces what the next one expects. The **Synthesis Agent** preserves the individual scores, totals them out of 80, and applies the [verdict rules](harness-core/skill-review/resources/criteria.md).

A high total can hide a serious flaw. A single dimension at **3/10 or below** forces a *Needs revision* verdict, regardless of the total.

<details>
<summary><strong>What does each reviewer check?</strong></summary>

| Dimension | Review question |
| --- | --- |
| D1 · Structural clarity | Does each file have a clear purpose? |
| D2 · Single source of truth | Can two copies of a rule drift apart? |
| D3 · Token efficiency | How much irrelevant context does each agent read? |
| D4 · Flow coherence | Can an agent tell which step comes next? |
| D5 · Scenario completeness | Does the skill cover the edge cases in this milestone? |
| D6 · Contract stability | Are inputs and outputs precise enough to test? |
| D7 · Restriction consistency | Do the role files agree on what each agent may change? |
| D8 · Extensibility | Can a new phase type fit without rewriting the core? |

[Review procedure](harness-core/roles/act-review/review-skill.md) · [Protocol verification](harness-core/roles/act-review/protocol-verifier.md) · [Synthesis](harness-core/roles/act-review/synthesis.md)

</details>

### When to stop improving

The [Reasoner](harness-core/roles/act-reasoning/reasoner.md) applies **delta acceptance rules** to each finding. A finding can lower a score without justifying another edit.

| Finding | Decision |
| --- | --- |
| Incorrect output, even in a small detail | Fix it. |
| Hard failure on valid input | Fix it. |
| A change that only saves tokens | Pursue it when it saves more than 10% of per-agent read overhead. |
| A cosmetic preference | Skip it. Record any remaining trade-off. |

**Stop and ask the Director** if a test looks wrong, three attempts fail, or a design decision needs clarification or a major change. Agents cannot weaken an approved test to make a run pass.

### Versioning and recovery

Before every change, the team snapshots the skill. For an uncertain fix, it can try up to three variants against the full suite. The [Comparator](harness-core/roles/act-reasoning/comparator.md) compares the results. If every variant regresses, the team restores the previous baseline. The version log records what changed, why, and how it performed.

[Version history explained](harness-core/docs/version-evolution.md) · [Design patterns](harness-core/docs/design-patterns.md)

## Getting started

### Quick start

Bring a skill you want to improve and choose one behavior it should demonstrate. The repository provides the workflow, role instructions, test structure, and review criteria. The skill itself lives in your own environment.

1. **Point the workflow at your skill.** Copy this workflow folder, including [`harness-core/`](harness-core/). Adapt the `example-skill` paths and invocation to your own `SKILL.md`, supporting files, and command. The examples assume `~/.claude/skills/example-skill/`.
2. **Define M1.** Use [`m1-example/`](harness-core/implementation/m1-example/) as a template. For each scenario, write a `blueprint.md` input, an `asserts.md` checklist, and any required fixtures in `input/`. Update the milestone’s `test.md` index.
3. **Approve and lock the tests.** Review the expected behavior and assertions yourself. Agents must escalate any proposed change to those tests.
4. **Run the suite.** Give the Main Agent the [operating guide](harness-core/README.md) and the [runner guide](harness-core/implementation/runner-guide.md). Have it report the result of every assertion. Route failures through reasoning, backup, repair, and retesting.
5. **Review and decide.** Once the suite passes, run the [skill review](harness-core/skill-review/tasks.md). Inspect the findings, fixes, and rerun results before approving M2.

<details>
<summary><strong>Copy a starting prompt for your coding agent</strong></summary>

Replace the two placeholders and start the session from your copy of this workflow directory.

```text
Read harness-core/README.md and harness-core/iteration-guide.md.
Act as the Main Agent. I am the Director.

Skill location: <path to the skill>
First milestone: <one observable behavior>

Use harness-core/implementation/m1-example/ as a template.
Identify the example paths and commands we need to adapt.
Propose a minimal set of scenarios and concrete pass/fail assertions.
Show me which files each test will read and what evidence it will produce.
Stop for my approval before running tests or changing the skill.
```

</details>

### Example walkthrough

The [guided walkthrough](harness-core/docs/walkthrough.md) uses **mock files** for a fictional `example-skill`. It is separate from the production case study.

In the example, the skill plans multiple phases but never starts the execution loop. Follow the evidence from the first missing output to the review decision.

[Failed run](harness-core/implementation/m1-example/results/results-run-01-mock.md) → [Diagnosis](harness-core/decisions/decision-m1-test-failure-mock.md) → [Fix instructions](harness-core/skill/fix-01-restore-execution-loop-mock.md) → [Rerun](harness-core/implementation/m1-example/results/results-run-02-mock.md) → [Scorecard](harness-core/skill-review/m1/review-results-mock.md) → [Decision](harness-core/decisions/decision-m1-review-findings-mock.md)

### What you bring

| You provide | Where it belongs |
| --- | --- |
| Your skill, its actors, and phase definitions | Your own skill directory outside this workflow |
| Read-only specifications and domain references | [`example-skill-docs/`](harness-core/example-skill-docs/README.md) |
| Test scenarios and expected outcomes | `harness-core/implementation/m1-*/tests/` |
| Approval of the tests and each milestone | You make both decisions as Director |

### What's included

All paths below are relative to [`harness-core/`](harness-core/). The four act definitions and twelve role files describe how to run the workflow. The two example scenarios show the expected test format.

| Component | Contents |
| --- | --- |
| [Roles](harness-core/roles/) | Act rules, lead responsibilities, and cast permissions |
| [Implementation](harness-core/implementation/README.md) | Milestone layout, [test rules](harness-core/implementation/test-rules.md), runner procedure, and [reporting rules](harness-core/implementation/report-rules.md) |
| [Skill review](harness-core/skill-review/) | Tasks, scoring rubric, checklists, and anti-patterns |
| [Methodology](harness-core/docs/README.md) | Algorithm, agent roles, design patterns, and worked examples |

<details>
<summary><strong>What gets generated during a real run?</strong></summary>

| Artifact | Where to look | Sample supplied |
| --- | --- | --- |
| Skill backups and version log | Your skill’s `backups/` directory | None |
| Test reports | The milestone’s results directory | [Summary](harness-core/implementation/m1-example/results/results-summary.md) and two runs |
| Decisions | [`decisions/`](harness-core/decisions/) | Failure analysis and review decisions |
| Fix instructions | [`skill/`](harness-core/skill/) | One example with root cause and change |
| Review findings | [`skill-review/m1/`](harness-core/skill-review/m1/) | Scorecard, two dimension reports, and checklist |

Files marked `-mock` illustrate the expected format. Keep the examples separate from the evidence you collect in your own runs.

</details>

### Customization guide

| To customize | Start here |
| --- | --- |
| Milestone tests | Adapt the [two sample scenarios](harness-core/implementation/m1-example/tests/) to your own skill. |
| Scoring and review dimensions | Edit the [criteria](harness-core/skill-review/resources/criteria.md) and keep the [checklist](harness-core/skill-review/resources/checklist-universal.md) in sync. |
| Recurring problems | Add patterns to the [anti-pattern catalog](harness-core/skill-review/resources/anti-patterns.md). |
| Later milestones | Use the M1 layout for `m2-*/`, `m3-*/`, and subsequent folders. Carry forward regression tests that still apply. |
| Role behavior | Update the relevant [role file](harness-core/roles/) and check its handoffs against the other roles. |

### File tree

<details>
<summary><strong>Browse the workflow directory</strong></summary>

```
iteration-harness/
├── README.md                                            ← you are here
├── assets/                                              ← animated README diagrams
└── harness-core/                                        ← the iteration engine
    ├── README.md                                        ← workflow overview, acts & actors
    ├── iteration-guide.md                               ← iteration flow, versioning, delta rules
    ├── iteration-status.md                              ← mock: current state, what's next, cycle diagram
    ├── format.md                                        ← formatting rules for all outputs
    ├── docs/                                            ← methodology documentation
    │   ├── README.md                                    ← reading order + index
    │   ├── iteration-algorithm.md                       ← 9-step iteration loop + Mermaid flow diagram
    │   ├── theater-model.md                             ← agent hierarchy, acts, roles, milestones
    │   ├── walkthrough.md                               ← end-to-end guided tour connecting mock files
    │   ├── version-evolution.md                         ← how versions evolve, typical progression
    │   └── design-patterns.md                           ← 35 patterns and the principles behind them
    ├── decisions/                                       ← decision files (written by Reasoner at runtime)
    │   ├── README.md
    │   ├── decision-m1-test-failure-mock.md             ← mock: Reasoner analyzes test failures
    │   └── decision-m1-review-findings-mock.md          ← mock: Reasoner analyzes review findings
    ├── skill/                                           ← fix instructions (written by Reasoner at runtime)
    │   ├── README.md
    │   └── fix-01-restore-execution-loop-mock.md        ← mock: fix instruction with root cause + change
    ├── roles/                                           ← 4 act definitions and 12 role files
    │   ├── act-test-runner/                             ← test execution act (4 roles)
    │   │   ├── act-test-runner.md                       ← act overview + dispatch
    │   │   ├── orchestrator.md                          ← coordinates test execution
    │   │   ├── runner.md                                ← executes individual tests
    │   │   ├── verifier.md                              ← validates test results
    │   │   └── reporter.md                              ← formats test reports
    │   ├── act-skill-change/                            ← skill modification act (2 roles)
    │   │   ├── act-skill-change.md                      ← act overview + dispatch
    │   │   ├── skill-change.md                          ← applies fixes to skill files
    │   │   └── backup.md                                ← manages version backups
    │   ├── act-review/                                  ← quality review act (4 roles)
    │   │   ├── act-review.md                            ← act overview + dispatch
    │   │   ├── review-skill.md                          ← review lead
    │   │   ├── dimension-reviewer.md                    ← scores one dimension
    │   │   ├── protocol-verifier.md                     ← checks inter-agent contracts
    │   │   └── synthesis.md                             ← combines findings into scorecard
    │   └── act-reasoning/                               ← analysis act (2 roles)
    │       ├── act-reasoning.md                         ← act overview + dispatch
    │       ├── reasoner.md                              ← root-cause analysis + fix instructions
    │       └── comparator.md                            ← compares version variations
    ├── example-skill-docs/                              ← read-only reference material
    │   └── README.md
    ├── implementation/                                  ← milestone structure + execution rules
    │   ├── README.md                                    ← milestone index
    │   ├── runner-guide.md                              ← setup, execution, verification, reporting
    │   ├── test-rules.md                                ← test structure, assertion layers, scoring
    │   ├── report-rules.md                              ← reporter output format
    │   └── m1-example/                                  ← example milestone with 2 mock tests
    │       ├── README.md                                ← milestone description
    │       ├── test.md                                  ← test index
    │       ├── results/
    │       │   ├── results-summary.md                   ← mock: run summary table with progression
    │       │   ├── results-run-01-mock.md               ← mock: run-01 (1/2 tests, execution failure)
    │       │   └── results-run-02-mock.md               ← mock: run-02 (2/2 tests, all green after fix)
    │       └── tests/
    │           ├── test-01-single-phase/
    │           │   ├── blueprint.md                     ← test scenario
    │           │   └── asserts.md                       ← assertion checks
    │           └── test-02-multi-phase/
    │               ├── blueprint.md                     ← test scenario
    │               └── asserts.md                       ← assertion checks
    └── skill-review/                                    ← review infrastructure
        ├── tasks.md                                     ← review task definitions
        ├── m1/                                          ← mock review outputs for M1
        │   ├── review-results-mock.md                   ← mock: scorecard (52/80), priority fixes, verdict
        │   ├── d2-ssot-review-mock.md                   ← mock: D2 dimension review (5/10)
        │   ├── d7-restrictions-review-mock.md           ← mock: D7 dimension review (6/10)
        │   └── checklist-m1-mock.md                     ← mock: review checklist across all 8 dimensions
        └── resources/
            ├── checklist-universal.md                   ← universal review checklist
            ├── checklist-template.md                    ← milestone checklist template
            ├── criteria.md                              ← scoring criteria per dimension
            └── anti-patterns.md                         ← mock: anti-pattern catalog with 5 example entries
```

</details>

[All workflows](../README.md) · [Claude Backstage](../../README.md)

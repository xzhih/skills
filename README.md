# xzhih skills

English | [简体中文](README.zh-CN.md)

Choose by outcome. All six skills install independently. The examples use `$name`. If your assistant uses a different syntax, name the skill or point it to `skills/<name>/SKILL.md` and keep the adjacent files available.

## Install

Install interactively, choosing the skills and agents:

```sh
npx skills add xzhih/skills
```

To list the available skills without installing them:

```sh
npx skills add xzhih/skills --list
```

## Choose an entry

| Entry | Use it when you want | Where it stops |
|---|---|---|
| `$steady-coding` | Everyday help with a prompt, practical guide, scoped change or fault diagnosis | Returns a paste-ready prompt or steps the reader can follow outside the chat. Diagnosis alone ends with evidence, supported causes and any explanations still to distinguish. |
| `$dev-flow` | A code change depends on a design choice, consumers need a coordinated migration, or tuning must reach a target. You can also name it to choose a workflow or resume a handoff. | Explains, diagnoses, fixes, refactors, optimizes or delivers to the requested stopping point. Small fixes go directly to the edit and check. Documentation-only work ends with the maintained page. |
| `$explain` | To understand an existing feature, change, design decision or UI | Follows one interaction from the control and its state owner through the event to the visible result. Distinguishes recorded intent from inference. Answers in chat and saves a lesson on request. |
| `$team-orchestration` | To discuss a split, coordinate parallel delivery, compare solutions or split a review by risk | Discussion ends with owners, dependencies and checks. Workers read the assigned skills first. The lead verifies integrated work, tests competing solutions against the same criteria, or consolidates all supported review findings. |
| `$agent-plan` | Requirements, a behavior specification, an architecture choice, an implementation plan or acceptance checks | Delivers whichever you ask for. For an important architecture choice, traces two structures through the same caller and failure. Complex branching requirements include a Mermaid tree and reasons for choices. Older plans are reconciled with current work. Blocked, accepted checks stay pending. |
| `$agent-review` | Findings on a named artifact, or a ranked audit of a repository, branch or area | One reviewer normally reports severity, evidence and coverage gaps. For a requested team review, defines risk questions for the same version. Re-review checks repairs. An audit ranks opportunities. A review alone stops at the report. |

In Codex, `steady-coding`, `agent-review` and `dev-flow` allow automatic selection. Name `explain`, `agent-plan` or `team-orchestration` to start one directly. Other hosts can use the same [request examples](docs/skill-evals/routing-cases.md) to check which skill to choose and when to stop.

## Common choices

For coding and review, reason from first principles and apply Occam's razor to choose the simplest solution that meets caller needs.

- **Fix or plan.** A local fix with a direct check fits [steady-coding](skills/steady-coding/SKILL.md). If it reveals a shared design decision, carry the reproduction and verified results into [dev-flow](skills/dev-flow/SKILL.md). `dev-flow` defaults to one agent and includes four standalone playbooks. A migration plan alone ends with the plan.
- **Refactor or optimize.** [Refactoring](skills/dev-flow/playbooks/deliver.md#refactor-with-the-same-behavior) compares outputs, errors and side effects on the same inputs. [Optimization](skills/steady-coding/references/engineering-checks.md#compare-optimizations) compares equivalent work with A/B tests and uses ablation experiments to isolate each change's benefit. For [continued tuning](skills/dev-flow/playbooks/optimize.md#sustained-optimization), specify a target and stopping condition.
- **Investigate or review.** [Diagnosis](skills/steady-coding/references/engineering-checks.md#distinguish-the-cause) tests possible causes. [Review](skills/agent-review/SKILL.md#review-a-specified-artifact) checks real consumers, including indirect ones. Test [recurrence safeguards](skills/steady-coding/references/engineering-checks.md#prevent-a-recurring-error) such as lint, CI checks or regression tests against a past failure and a valid case.
- **Design or execute.** [Plan](skills/agent-plan/SKILL.md#architecture-decisions) describes the smallest experiment that distinguishes the options. Ask to [run the experiment](skills/dev-flow/playbooks/deliver.md#settle-a-design-choice) to get observed results.
- **Coordinate or resume.** [Team work](skills/team-orchestration/SKILL.md#assign-verification-once) keeps one writer per component and one operator per [repeatable check](skills/dev-flow/playbooks/deliver.md#hand-off-a-repeatable-check). When shared implementation is substantial, agree on a contract and versioned mock, then verify the real provider. [Handoffs](skills/dev-flow/SKILL.md#handoff-and-resume) preserve active jobs, owners and usable evidence. Reuse the existing record or start `docs/dev-flow/<slug>.md` if needed. Check live status before restarting work.

## Migrate earlier invocations

| Retired entry | Use now |
|---|---|
| `agent-requirements-analysis` | `$agent-plan` with a requirements-only request |
| `agent-spec` | `$agent-plan` with a request for the behavior specification alone |
| `agent-eval` | `$agent-plan` with an acceptance-only request |
| `agent-improve` | `$agent-review` with a request to find and rank improvements |
| `agent-grilling` | `$agent-plan` for requirement or design assumptions, or `$steady-coding` for fault diagnosis |
| `doc-driven-workflows` | `$explain` for a walkthrough or saved lesson. Use `$dev-flow` to create or maintain a manual, reference or runbook. |

Update saved prompts that name retired entries. Existing project notes can be reused in place. Previously installed directories may persist after a repository update. [Earlier maintenance records](docs/skill-evals/README.md)

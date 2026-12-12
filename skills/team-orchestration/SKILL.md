---
name: team-orchestration
description: "Plan or run parallel work when explicitly invoked or selected by an active workflow. Coordinate shared contracts and independent deliverables, compare solutions, or split a review by risk."
---

# Team Orchestration

For a discussion, propose assignments, dependencies, owners and acceptance checks, then stop before dispatch. For authorized execution, reuse the agreed scope, active owners and current results. The lead can manage and integrate a single line of work. Add a Manager only for a line that needs its own coordination.

## Decide what can start

Before starting, resuming or redirecting work, compare the proposed outcome and checks with live assignments and completed results. What new result will this assignment produce? Reuse the current owner for a matching task, including follow-up fixes. If a result already answers the question, use it. A new patch, agent or workspace alone adds no new question.

Trace the real consumers and identify their shared behavior. Keep a coupled component or sequential dependency chain with one writer through self-test and repair. For each parallel deliverable, name its owner, writable area, dependency or contract version, and the check that decides completion. Each Worker must be able to finish and verify a distinct outcome without guessing another Worker's behavior.

| Dependency | Work that can start |
|---|---|
| Independent outcome with a distinct writable area | Start now. |
| Small shared capability needed by several consumers | Give it one owner. Start its dependent consumers when the capability is usable. Unrelated work can proceed immediately. |
| Heavy shared implementation with agreed behavior | Publish a minimal contract with inputs, outputs, relevant failure semantics and runnable examples. Give consumers one versioned mock or fake implementing that contract. The provider and consumers can then work in parallel. |
| Disputed shared behavior | Give the decision an owner. Hold only the work whose behavior depends on it. |

## Assign verification once

Agree who answers each question on which candidate, entry and environment. Keep the division in the existing task or brief.

| Role | Responsibility |
|---|---|
| Implementation owner | Complete the component, run focused self-checks and return one fixed candidate with results and gaps. Keep intermediate patches and diagnostic runs local. |
| Independent Reviewer | When required, inspect that candidate against the agreed behavior, challenge risky assumptions and verify affected paths. Report findings together. Leave product edits to the writer. |
| Integrator | Own the combined result. Exercise interactions and real consumers that component checks could not cover. |
| Lead or PM | Resolve scope and priorities, check coverage and judge the final user experience. Use the reported evidence. Skip routine rehashing of artifacts, remeasuring screenshots and repeating the test suite. |

Batch related changes into one review per independently usable outcome. An agreed design checkpoint, a blocking uncertainty or an explicit request can justify an earlier, narrowly scoped review. Send consolidated findings to the original owner. Reopen only affected checks on the repaired candidate. Keep unrelated work moving.

Before repeating a check, identify what it will settle. Valid reasons include an affected change, missing or conflicting evidence, a required independent check or a requested fresh run. Different target platforms, an integrated build and a mock can answer different questions. Give each required run one operator and share its result.

## Compare solutions to one task

Use independent candidates only within authorized comparison work. The user may request competing solutions, or a consequential decision may need separate prototypes. Otherwise, one owner compares the options locally.

1. Give the independent Workers the same brief, baseline, inputs, constraints and acceptance checks. When testing specific alternatives, assign a different approach to each. Each produces a complete answer in a separate worktree or output location.
2. The integrator compares results under the same criteria. Choose the passing candidate that best meets them, preferring simplicity on a tie. Bring in a part of another only when it closes a specific gap. If none passes, use the failures to guide repair and retest.
3. Verify the selected version against the original criteria, including the affected real entry for code. Reuse matching results and run any checks invalidated by combining candidates.

## Review one candidate by risk

For an authorized multi-reviewer pass, take the review questions from `$agent-review` when installed. Give each reviewer the same fixed candidate (including in-scope uncommitted changes), the intended behavior and a distinct risk to investigate. Ask for the trigger, expected and observed results, supporting evidence and any unchecked area. A discussion ends with the proposed assignments.

The lead merges findings with a common cause while preserving each affected consumer. List outstanding coverage, including missing reviewer results or unresolved evidence, with the check that would settle it. For review alone, deliver the consolidated findings and stop.

## Dispatch and integrate

For execution, use the [dispatch and handoff guidance](references/dispatch.md). Give each Worker its outcome, baseline, required skill paths, shared contract if applicable, writable scope, acceptance check, evidence to return and recipient. Link the project's verified procedure for shared checks. Instruct the Worker to open and read every designated skill in its own environment before starting the assignment. One named integrator owns the final result and checks.

Run the same contract examples against the mock and the real provider. Passing consumer tests against a mock establishes mock integration. After the provider lands, exercise each affected real entry on the integrated version. Record which checks passed on which version and who owns any still pending.

## When a Worker needs a protocol change

1. The discovering Worker sends the contract owner the failing scenario, the smallest proposed change, compatibility impact and affected consumers. Local implementation details stay with the Worker. Other independent work continues.
2. The owner assesses whether a local adaptation suffices or the shared contract should change. Take unresolved product choices or changes in scope to the decision maker. Once approved, designate one writer. That can be the discovering Worker on its own branch.
3. Isolate the contract change, mock and examples as a separately integrable change. The integrator lands it early, communicates its version to affected owners, and coordinates any incompatible transition before switching consumers.
4. Update the provider and affected consumers, including ones previously marked done. Rerun the shared examples and the affected real entries. Preserve valid evidence for unaffected work.

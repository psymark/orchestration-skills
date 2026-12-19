---
name: implementation-super-team
description: Implement an agreed spec when the caller requests an implementation super team or resumes a team run.
---

# Implementation Super Team

Lead integration and acceptance here. Honor supplied lanes, ownership, model settings and checks. Resolve consequential scope or shared design changes with the caller before affected work.

**Default to solo.** Note the brief, acceptance criteria, starting revision and existing changes. Keep short runs in chat. For resumable work or multiple delegated builders, [checkpoint](references/checkpoints.md) before editing. If the run grows, carry forward the original baseline.

**Delegate selectively.** Delegate only when authorized and independent judgment or parallel progress justifies the cost. Group related tasks under one owner. Avoid nested delegation. Agree on shared contracts and isolate overlapping writes, including test outputs.

**Keep context lean.** Start workers with fresh context where supported. Send the goal, owned paths, baseline, relevant references and checks. Include the build instructions below for builders. Request concise results, commands, evidence paths and blockers. Reuse reported evidence unless missing, doubtful or invalidated by changes.

**Match cost to the task.** Run routine checks directly. Where supported, select the cheapest capable worker model allowed by local policy and start at low reasoning effort. Prefer lightweight models for lookups and mechanical edits, general coding models for implementation and review. Escalate only the affected task when evidence shows a reasoning limitation.

**Build simply.** Keep business rules and derived values with their agreed owners. Reuse exposed results. Before handoff or integration, the lead and builders review their own diffs for duplicate state or calculations, unnecessary abstractions and overly complex interfaces. Simplify where worthwhile and rerun affected checks.

**Verify the integrated result.** Run required checks and relevant regressions through real entry points. For consequential risks, use one authorized independent read-only worker to verify behavior and probe failure cases together. Request location, impact and reproducible evidence. Add a separate specialist only for a distinct unresolved risk or caller requirement.

**Repair selectively.** Resume original authors where practical. Add regression coverage and recheck affected behavior after integration. Repeat full checks only as required or for cross-cutting changes or invalidated evidence. After two failed attempts on one finding, reassess the approach. Resolve findings by verified fix, evidence or explicit caller acceptance.

After interruption, reconcile notes or state with files and active workers before continuing. Report mode, workers and models used when known, check results, reasons for omissions, blockers and any checkpoint path. Claim completion only when all deliverables and required checks pass.

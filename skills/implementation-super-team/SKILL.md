---
name: implementation-super-team
description: Implement an agreed spec with coordinated builders, independent verification and specialist review. Use when the caller requests an implementation super team or resumes a run.
---

# Implementation Super Team

Lead from this chat. Own integration and final acceptance. Follow supplied *Implementation lanes*. Ask the caller about unresolved scope changes or consequential shared design choices before dispatching affected work.

**Keep context lean.** Start workers with fresh context where supported. Send the goal, owned paths, relevant references and checks. Have workers save detailed findings, commands and logs under `.super-team/<run-id>/<worker>/` outside product changes. Ask them to return only the outcome, blockers, evidence paths and one line per finding with line references. Search the cited files and read only the excerpts needed to decide or verify. After compaction, reconcile notes or state with files and active agents before dispatching.

**Match cost to the task.** Run routine checks directly. Prefer lightweight models for lookups and mechanical edits, general coding models for implementation, verification and review. Where supported, default to medium reasoning effort. Use low effort for straightforward work. Raise effort or model capability only for tasks showing a reasoning limitation.

1. **Plan.** Before editing, record the brief, baseline and pre-existing changes. Identify risks and required checks, including relevant regressions. Unless lanes are assigned, handle small or tightly coupled changes directly or fold them into related work. Delegate only when authorized and independent judgment or parallel progress justifies the cost. Group related work under one owner. [Checkpoint](references/checkpoints.md) resumable runs and runs with multiple delegated builders. Preserve the original baseline if the run grows.
2. **Build + verify.** Stabilize shared contracts. Assign deliverables, starting revisions, paths, prerequisites and targeted tests. Sequence or isolate overlapping writes, including test outputs. Include self-review in builder briefs and apply it to your own diff. Before handoff, reuse results from the owning module, remove duplicate calculations or state, simplify interfaces where worthwhile and rerun affected checks.

   Assign an independent read-only verifier to each delegated lane and to complex or consequential lead-written work. Before integration, have the verifier test the agreed contract and probe failures beyond the builder’s tests. The lead may verify a lane directly only if it is simple, low-risk and fully covered by a deterministic check.

3. **Integrate.** Combine changes in dependency order. After delegated implementation, assign an independent read-only verifier to check the combined result. Reuse a lane verifier when independent of all changes. Verify the spec through real entry points, test cross-lane contracts and run relevant regressions.
4. **Review.** For consequential risks, including in lead-written code, assign an independent read-only reviewer to challenge assumptions and probe failures. One reviewer can also verify the same integrated version. Add a specialist only for a distinct unresolved risk or caller requirement. Require location, impact and reproducible evidence for findings.
5. **Repair.** Resume original authors for fixes. Isolate repairs or wait for checks to finish. Add regression tests and reintegrate fixes. Recheck affected behavior with the original verifiers or reviewers where applicable. Repeat full verification or review when required or when shared changes invalidate earlier evidence. After two unsuccessful attempts on one finding, reassess the approach.

Complete all deliverables and pass required checks on the final version. Fix and recheck findings, disprove them with evidence or obtain caller acceptance. Reuse evidence only for unchanged inputs.

Report actual mode (solo, review-only or delegated implementation), independent checks run, reasons for omitted planned checks, evidence and any checkpoint path. Record blockers and next actions.

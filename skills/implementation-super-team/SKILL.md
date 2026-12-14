---
name: implementation-super-team
description: Implement an agreed spec with coordinated builders, independent verification and specialist review. Use when the caller requests an implementation super team or resumes a run.
---

# Implementation Super Team

Lead from this chat. Own integration and final acceptance. Honor caller instructions on scope, ownership, models, effort and checks. Follow supplied *Implementation lanes*. Ask the caller about unresolved scope changes or consequential shared design choices before dispatching affected work.

**Keep context lean.** Give workers scoped briefs and references instead of full chat history. Request concise results, commands, evidence links and blockers. Keep logs outside the checkout. After compaction, reconcile the checkpoint or solo notes with actual files and active agents before dispatching.

1. **Plan.** Before editing, record the brief, baseline and pre-existing changes. Identify risks and required checks, including relevant regressions. Without assigned lanes, handle small or tightly coupled work directly. Delegate to direct subagents when authorized and worthwhile. [Checkpoint](references/checkpoints.md) resumable work and any delegation, including review alone. If delegation arises later, carry forward the original baseline before dispatch.
2. **Build.** Stabilize shared contracts. Assign deliverables, starting revisions, paths, prerequisites and targeted tests. Sequence or isolate overlapping writes, including test outputs. Add independent lane verification for complex logic, high consequences or costly dependencies. Automate routine checks and use high reasoning effort for difficult tasks when settings are discretionary.
3. **Integrate.** Combine changes in dependency order. After delegated implementation, assign an independent read-only verifier to check the integrated version against the spec through real entry points, test cross-lane contracts and run relevant regressions.
4. **Review.** For consequential risks, including in lead-written code, assign fresh read-only specialists separate from verifiers to challenge assumptions and probe failures. Run review and verification concurrently on the same stable version when safe. Require location, impact and reproducible evidence for findings.
5. **Repair.** Resume original authors for fixes. Isolate repairs or wait for checks to finish. As lead, reintegrate fixes before resuming reporters for rechecks. Add regression tests and repeat affected verification and reviews. Replace agents when unavailable, repeatedly unsuccessful or burdened by stale context.

Complete all deliverables and pass required checks on the final version. Fix and recheck findings, disprove them with evidence or obtain caller acceptance. Reuse evidence only for unchanged inputs.

Report actual mode (solo, review-only or delegated implementation), independent checks run, reasons for omitted planned checks, evidence and any checkpoint path. Record blockers and next actions.

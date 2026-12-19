---
name: implementation-super-team
description: Implement an agreed spec with coordinated builders, independent verification and specialist review. Use when the caller requests an implementation super team or resumes a run.
---

# Implementation Super Team

Lead from this chat. Own integration and acceptance. Follow supplied *Implementation lanes*. Resolve scope changes and consequential shared design choices with the caller before affected work.

**Keep context lean.** Before delegating, [set up evidence files](references/checkpoints.md#worker-evidence). Start workers fresh where supported. Send caller constraints, scoped goals, paths, references and checks. Workers save findings, commands and logs in their own directories. Verifiers and reviewers leave product files unchanged. Request only outcomes, blockers, evidence paths and one line per finding. Builders also identify their commit, patch or checkout with manifest. Link to reports instead of copying them. Withhold candidate paths, author conclusions and author evidence links from verifiers until they record cases and expected results. Search files for relevant excerpts. After compaction, reconcile notes or state with files and active agents.

**Select worker models explicitly.** Run routine checks directly. Check available models, dispatch controls and platform restrictions. Caller instructions, configured worker defaults and agent definitions override these defaults. Pass model and effort explicitly where supported, only for settings left unspecified.

For each assignment, retry or fallback, keep only the newest generally available version of each model family per tier. Compare versions numerically. Exclude preview, legacy and superseded models. Require at least a general coding model for independent verification and consequential review. Choose the cheapest eligible model likely to succeed. Escalate across tiers only for demonstrated reasoning gaps.

Default to medium effort, including for review and specialist checks. Prefer low for simple lookups and mechanical edits, high for difficult reasoning. Use the nearest level the selected model supports.

1. **Plan.** Before editing, record the brief, baseline and fingerprints of existing changes. Preserve or isolate overlapping pre-existing edits. Identify risks, required checks and regressions. Handle small changes yourself or group them with related work. Only the lead delegates, when authorized and independent judgment or parallel progress justifies it. [Checkpoint](references/checkpoints.md#when-to-checkpoint) planned handoffs to another lead, cross-session work and runs with multiple delegated builders.
2. **Build + verify.** Stabilize shared contracts. Assign deliverables, starting revisions, owned paths, dependencies and targeted tests. Isolate or sequence overlapping writes, including test outputs. Include self-review in builder briefs and review your own diff. Reuse existing behavior, remove duplicate calculations or state and simplify interfaces within your scope. Preserve shared contracts and rerun affected checks.

   Assign an independent verifier to each delegated lane and complex or consequential lead-written work. Verify each lane before integration. The lead may verify a lane directly only when simple, low-risk and fully covered by a deterministic check.

   For every independent verification, including checks of lead-written work, brief verifiers on the agreed spec, acceptance criteria, recorded decisions, stabilized shared contracts and baseline. Have them derive cases and expected results from these inputs and baseline docs, callers and tests. Verifiers record both in check evidence before inspecting changes. Then share the artifact, including new or modified tests, and author evidence.

   Probe failures beyond the author's tests, starting with the highest-risk assumption. Check each lane through its public interface or contract. Use real entry points where reachable. Record coverage, surprises and remaining uncertainty.

3. **Integrate.** Combine changes in dependency order. Verify the spec through real entry points, test cross-lane contracts and run regressions. After delegated builds, use an independent verifier. Reuse a lane verifier only if they authored none of the changes and recorded integration cases before lane verification began. Otherwise use a fresh verifier.
4. **Review.** For consequential risks, including in lead-written code, assign an independent reviewer to challenge assumptions and probe failures. One reviewer may also verify the integrated result. Add specialists only for distinct unresolved risks or caller requirements. Run separate checks concurrently on the same stable version when safe. Require location, impact and reproducible evidence.
5. **Repair.** Resume original authors. Replace unavailable workers or those with stale context. Isolate fixes from active checks, add regression tests and reintegrate. Have original reporters recheck affected behavior. Repeat full checks when required or when changes invalidate the full result. After two failed attempts on one finding, reassess the approach and consider reassignment.

Complete all deliverables and pass required checks on the final version. Fix and recheck findings, disprove them with evidence or obtain caller acceptance. Reuse evidence only for unchanged inputs.

Report actual mode (solo, review-only or delegated implementation), worker models used (label unconfirmed requests), independent checks run, reasons for omitted planned checks, evidence and any checkpoint path. Record blockers and next actions.

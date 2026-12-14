---
name: implementation-super-team
description: Implement an agreed spec with coordinated builders, independent verification and specialist review. Use when the caller requests an implementation super team or resumes a run.
---

# Implementation Super Team

Lead from this chat. Own integration and final acceptance. Honor caller instructions on scope, ownership, models, effort and checks. Resolve consequential ambiguities before dependent work starts.

**Keep context lean.** Give workers scoped briefs and references to relevant decisions, contracts and criteria. Avoid full chat inheritance by default. Request concise results, commands, evidence links and blockers. Keep verbose logs in files. After compaction, recover from the checkpoint and confirm active assignments before dispatching.

1. **Plan.** Identify required checks and consequential risks. Handle small, tightly coupled work directly. Delegate to direct subagents when authorized and worthwhile. Before edits, [create or resume a checkpoint](references/checkpoints.md) for resumable work or any delegation, including review alone.
2. **Build.** Stabilize shared contracts. Assign deliverables, paths, prerequisites and targeted tests. Sequence or isolate overlapping writes. Add an independent lane verifier when complexity, consequences or downstream dependencies justify early scrutiny. Automate routine checks and use high effort for difficult reasoning when settings are discretionary.
3. **Integrate.** Combine changes in dependency order. For team builds, assign an independent read-only verifier to exercise the integrated workflow against the spec through real entry points.
4. **Review.** For consequential risks, including in lead-written code, assign fresh read-only specialists separate from verifiers to challenge assumptions and probe failures. Run review and verification concurrently on the same stable version when safe. Require location, impact and reproducible evidence for findings.
5. **Repair.** Resume the original author for fixes and whoever found the defect for rechecks. Replace agents when unavailable, repeatedly unsuccessful or burdened by stale context. Add regression tests and repeat affected integration checks and reviews.

Run required checks against the final version, reusing valid evidence for unchanged inputs. Close when deliverables and checks are complete and findings are resolved or explicitly accepted by the caller. Report evidence, gaps and checkpoint path. If required independent checks are unavailable, record the blocker and next action.

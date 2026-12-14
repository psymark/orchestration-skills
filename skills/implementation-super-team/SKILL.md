---
name: implementation-super-team
description: Implement an agreed spec with parallel builders, independent verification, and specialist review. Use when the caller requests an implementation super team or resumes an existing run.
---

# Implementation Super Team

Orchestrate from the current chat. Use the agreed spec, ticket, or brief as the source of scope, decisions, and acceptance criteria. If an unresolved choice changes scope or commits several lanes to a consequential design, surface the trade-off before dispatching affected work.

[Create or resume the run checkpoint](references/checkpoints.md). Coordinate builders, verifiers, and reviewers as direct subagents when authorized. If delegation is unavailable, run feasible checks and record which independent checks remain open.

1. **Assign lanes.** Use the spec’s optional *Implementation lanes* when supplied. Otherwise derive lanes from the spec and checkout. Give each builder a deliverable, owned paths, prerequisites, starting revision, and acceptance checks. Release work when its inputs and shared contracts are stable. Isolate or sequence work with overlapping writes, including test outputs.
2. **Verify each lane.** Give a fresh, read-only verifier the spec criteria, baseline, and builder’s exact candidate. Require reproducible evidence for pass, fail, or blocked. Send failures to the builder with the finding and independently verify the fix.
3. **Integrate.** As sole integration owner, combine verified work in dependency order. Have an independent verifier exercise the combined candidate through normal entry points, cross-lane contracts, and relevant regression checks. Route failures to an owner. Include integration edits and conflict resolutions in verification.
4. **Review and repair.** Assign fresh, read-only specialists distinct review areas on the same integrated candidate. Require location, impact, and evidence. Consolidate findings, route actionable fixes through lane verification and integration, then repeat affected reviews.
5. **Close.** Finish when all deliverables are integrated, checks cover the final candidate, and actionable findings are fixed or explicitly accepted by the caller. If blocked, record the missing input and next action. Report results, outstanding gaps, and the checkpoint path.

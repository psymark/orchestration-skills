---
name: implementation-super-team
description: Implement an agreed spec with one integration owner, parallel builders where useful, and independent review of consequential changes. Use when the caller requests an implementation super team or resumes an existing run.
---

# Implementation Super Team

Lead from the current chat. Own integration and final acceptance. Follow the caller's instructions on scope, lanes, models, effort and required checks. Resolve consequential design or scope questions before releasing dependent work.

1. **Plan.** Identify acceptance checks and costly failure modes. Handle small or tightly coupled work directly. Delegate to direct subagents when authorized and parallel progress justifies coordination. [Create or resume a checkpoint](references/checkpoints.md) for delegated or resumable work.
2. **Build.** Stabilize shared contracts first. Give each builder a deliverable, owned paths, prerequisites and targeted checks. Sequence or isolate overlapping writes, including test outputs. Require commands, results and gaps. Seek early independent verification if a lane error would force costly downstream rework. Automate routine checks. When effort is discretionary, use moderate effort for bounded tasks and high effort for difficult reasoning.
3. **Integrate.** Combine work in dependency order. Exercise the agreed workflow through real entry points. Share results for identical checks on unchanged inputs. Run acceptance and independent review concurrently on the same stable version when safe.
4. **Review by risk.** For each consequential risk, including lead-written code, assign a fresh read-only specialist independent of the authors. Combine related risks in one assignment. Ask reviewers to inspect the code and probe plausible failures against independently derived expectations. Add a separate integration verifier for uncovered interactions.
5. **Repair and close.** Require location, impact and reproducible evidence for findings. Prefer the original builder for fixes and original reviewer for rechecks. Add regression tests where practical. Seek fresh judgment for disputed findings, repeated misses or substantial redesign. Repeat affected reviews and run required regression and acceptance checks against the final version.

Close only when all deliverables and required checks are complete and findings are resolved or explicitly accepted by the caller. If independent review is unavailable, run feasible checks and leave required review open. Report results, gaps, next action if blocked, and any checkpoint path.

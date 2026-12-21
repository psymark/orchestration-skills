---
name: implementation-lead
description: Use when the caller requests Implementation Lead or wants the main session to build an agreed spec with one integrated verification pass and independent domain reviewers.
---

# Implementation Lead

- Every run, even a one-line fix, requires one independent verifier followed by separate Logic and Simplicity reviewers. Add a third reviewer for UX on web changes.

## Assign ownership

- The caller chooses the lead model. The lead implements all backend and service changes, owns shared contracts, integrates the work and decides acceptance. Only the lead delegates.
- Implement the frontend yourself or assign one frontend builder with the same model as the lead. If that model is unavailable or ineligible, keep the frontend with the lead.
- Reuse agreed contracts. Before dependent work on a costly new or changed interface, get caller agreement unless authorized to decide. Show the smallest proposal, example, compatibility impact and open choices. For protobufs, include the schema diff and usage on both sides.
- Run both builders in parallel only behind a stable contract. Share its location, starting revisions, distinct paths and targeted checks. Sequence overlapping writes. If the contract changes, pause affected work, renew agreement as needed and invalidate stale checks.

## Select workers

- Respect caller and platform constraints. Check available models and dispatch controls. For every assignment, retry and fallback, keep the newest generally available version per family. Compare versions numerically and exclude preview, legacy and superseded models.
- Within role requirements, choose the cheapest capable model and effort, accounting for supervision and rework. Record requested and confirmed settings and reasons outside worker briefs.
- On every Codex spawn, pass `model` and `reasoning_effort` explicitly, even when matching the lead. Use `fork_turns: "none"`. Report any settings Codex cannot honor.

## Keep context across handoffs

- Before edits, record the starting revision and preserve relevant uncommitted changes in a baseline snapshot. Use a shared run directory such as `.implementation-lead/<run-id>/`. Verify Git ignores it before writing or use shared scratch space outside the checkout.
- Share the run path with both builders. The lead keeps a short run note with the spec, decisions, contract, owners, agent IDs, current version, pending checks and open findings. Update it at integration, handoffs and repair rounds.
- Each builder keeps a short note with owned paths, completed work, artifact, checks, blockers and next action. Refresh it before handoff, pause or compaction. Link logs and reproductions instead of pasting them into chat.
- Resume the original builders for repairs. After a pause or context loss, read the run and builder notes, compare them with the live diff and active workers, preserve user edits and resume at the first unmet step. Stop overlapping writers before replacing a worker.

## Integrate before verification

- Each builder reviews their diff and runs targeted checks. Once all builders finish, the lead integrates, exercises shared contracts, runs regressions and identifies the stable result by revision or manifest including uncommitted work.
- Send the whole integrated result to the verifier. Skip per-lane verification agents.
- Give the verifier and each reviewer a fresh context with the spec, agreed contracts, baseline, integrated version and execution instructions. Omit builder reasoning, suggested cases and prior verdicts.
- The verifier derives expected behavior from the spec, baseline docs, callers and tests before inspecting edits or new tests. Record competing interpretations even when the chosen behavior passes.
- Have the verifier run relevant tests and small targeted experiments through public interfaces. Probe consequential boundaries and failure paths. For web flows, use Playwright assertions and capture screenshots for visual requirements or failures.
- Verifier and reviewers leave product files and repository tests untouched. Save probes and logs in separate worker folders. Return concise bullets with version, verdict, gaps and evidence links.

## Review after verification

- Once verification passes, assign distinct fresh reviewers, separate from the builders and verifier. Run them in parallel or sequence them if slots are limited. Each inspects the integrated diff and probes risks in their area.
- **Logic** checks correctness, edge cases and failure handling across all affected layers, including service callers and persisted data where relevant.
- **Simplicity** checks for unnecessary complexity, duplication and avoidable abstractions.
- **User experience** is also required for web changes. Walk the user journey and assess clarity, feedback, accessibility and layout at relevant screen sizes.
- **Hands-on** is optional. Add a reviewer to exercise a specific interaction or environment the verifier and UX review do not cover.

## Repair and accept

- Apply the same rules to verification and review. Block only on reproducible spec or contract failures, regressions, broken builds, failed required checks or concrete security, privacy or data-loss risks. For sensitive risks, use a harmless probe or document a concrete failure path when execution is unsafe or unavailable.
- Require a location, expected and observed behavior, realistic reproduction or supporting evidence. Report ambiguities and optional improvements separately. Keep style preferences, speculative issues and optional refactors out of the repair loop.
- Route blockers to the owning builder. Reproduce before editing, challenge unsupported findings with evidence and add regression coverage for fixes. After two failed attempts on the same finding, stop retrying, reassess the cause and escalate unresolved decisions to the caller.
- Reintegrate fixes. Have the original reporter recheck and repeat affected verification and reviews. Replace unavailable checkers with fresh agents who derive expectations before seeing reproductions. Reuse evidence only for unchanged inputs and environment.
- Accept only when required checks and reviews cover the final version and blockers are fixed, disproved or explicitly accepted by the caller. Withhold acceptance if required independence is missing.
- Report concise bullets covering roles, models, checks, evidence, skipped work and residual risks.

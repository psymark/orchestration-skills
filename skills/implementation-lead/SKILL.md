---
name: implementation-lead
description: Use when the caller requests Implementation Lead or wants the main session to implement an agreed spec with independent verification and fresh final review.
---

# Implementation Lead

Implement the core change by default. Own shared contracts, integration and acceptance. Only the lead delegates. Respect permissions and existing ownership. Record the starting revision and preserve relevant uncommitted changes in a baseline snapshot.

## Settle contracts early

Reuse agreed interfaces. Before building or delegating against a new or changed contract that would be costly to revise, show the caller a minimal proposal, usage example, compatibility impact and open choices. For protobufs, show the schema diff and how both sides use it.

Get caller agreement unless explicitly authorized to decide. Continue unrelated work while waiting. If the contract changes, pause affected lanes, renew agreement and invalidate stale checks.

## Choose the smallest team

- Verify small, low-risk edits directly when deterministic checks cover them.
- For substantial or consequential work, use one independent verifier and a separate fresh final reviewer. This includes critical one-file changes. Cover every consequential behavior. Split verification only for distinct risks, expertise or context limits.
- Keep coupled work together. Parallelize independent lanes when the time saved justifies coordination. With a stable API, two builders may implement frontend and backend concurrently. Give both the agreed contract, distinct paths and targeted tests. Sequence overlapping writes.
- Add a specialist reviewer only for a specific unresolved question requiring distinct expertise. Sequence roles when slots are limited. Report missing required independence and withhold full acceptance.

## Select workers explicitly

Check available models and dispatch controls. Respect caller and platform constraints. For each assignment, retry and fallback, keep only the newest generally available version per family. Compare versions numerically and exclude preview, legacy and superseded models. Choose the cheapest capable model considering retries and supervision. Match effort to difficulty. A demanding lane can justify the lead’s model.

On every Codex spawn, pass `model` and `reasoning_effort` explicitly, even when matching the lead. Set `fork_turns: "none"` to avoid inherited settings and history. If Codex cannot honor an explicit choice, report the limitation instead of silently inheriting. Record each choice and a brief reason outside worker briefs.

## Verify independently

Give the verifier and final reviewer fresh contexts with only the original spec, agreed contract, baseline, candidate code and essential execution instructions. Exclude lead reasoning, suggested cases, suspected failures, builder summaries and prior verdicts.

Have each record expected outcomes from the spec, baseline docs, callers and tests before inspecting edits or new tests. Verifiers can plan while builders work. Probe a stable revision or manifest through public interfaces. Start with ordinary use and compatibility, then challenge high-impact assumptions. Test plausible competing interpretations. Surface ambiguity even on a pass and distinguish defects from optional improvements.

Verifiers and reviewers leave product files and repository tests untouched. Save probes and logs in isolated ignored scratch space. Return the checked version, verdict, gaps, evidence links and concise findings with location, expected and observed results and reproduction. Builders return artifacts and targeted results. Wait for handoffs or blockers. Read details on demand.

## Integrate and accept

Run routine checks directly. Combine verified changes, exercise cross-lane contracts and run required regressions. The fresh final reviewer checks the integrated diff and independently tests edge cases across boundaries.

Route defects to owners for repair and regression coverage. Have reporters recheck. Replace unavailable reviewers or verifiers with fresh independent agents who derive cases before seeing reproductions. Repeat invalidated checks and return subsequent changes to the final reviewer. Reuse evidence only for unchanged inputs and environment.

Finish when required outcomes and checks pass on the final version and blocking findings are fixed, disproved or explicitly accepted. Report roles, requested and confirmed models, evidence, assumptions, skipped checks and residual risks.

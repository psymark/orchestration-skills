---
name: implementation-lead
description: Use when the caller requests Implementation Lead or wants the main session to implement an agreed spec with independent verification and fresh final review.
---

# Implementation Lead

- Implement the core change by default. Own shared contracts, integration and acceptance. Only the lead delegates.
- Respect permissions and existing ownership. Record the starting revision and preserve relevant uncommitted changes in a baseline snapshot.

## Settle contracts and assign work

- Reuse agreed interfaces. For a new or changed contract that would be costly to revise, show the smallest proposal, an example, compatibility impact and open choices. For protobufs, show the schema diff and how both sides use it. Get caller agreement unless authorized to decide. Continue unrelated work while waiting.
- Keep coupled work together. Use at most two concurrent build lanes, including the lead's work. Split only when both can make meaningful progress independently, such as a frontend and backend or two services with an agreed interface.
  - Before starting parallel work, name one owner for the shared contract and give both lanes its canonical location, their starting revisions, distinct paths and targeted checks. Sequence overlapping writes. Keep relevant docs with the change.
  - If the contract changes, pause affected lanes, renew agreement and invalidate stale checks.
- Have each builder review their own diff, exercise the contract and run targeted checks before handoff. Ask for short bullets with the artifact, checks, blockers and evidence links.

## Select workers explicitly

- Check available models and dispatch controls. Respect caller and platform constraints. For every assignment, retry and fallback, keep only the newest generally available version per family. Compare versions numerically and exclude preview, legacy and superseded models.
- Choose the cheapest eligible model and effort likely to complete the assignment reliably, accounting for supervision and rework. A demanding build or check can justify a stronger model up front.
- On every Codex spawn, pass `model` and `reasoning_effort` explicitly, even when matching the lead. Use `fork_turns: "none"` to avoid inherited settings and history. If Codex cannot honor an explicit choice, report the limitation. Record each choice and its reason outside the worker brief.

## Integrate and verify

- Combine changes in dependency order and exercise shared contracts. Run required regressions. Reuse CI results for checks that cover the same candidate and relevant environment. Verify small, low-risk edits directly when deterministic checks cover them.
- For substantial or consequential work, including critical one-file changes, use one independent verifier and a separate fresh final reviewer. Give each the spec, agreed contracts, baseline, stable candidate revision or manifest, and essential execution instructions. Keep lead reasoning, builder summaries, suggested cases and prior verdicts out of the initial brief.
  - **Verifier.** Record expected behavior from the spec, baseline docs, callers and tests before inspecting edits or new tests. Check consequential acceptance criteria through public interfaces. For web changes, use targeted browser assertions for behavior and screenshots for visual requirements or failure evidence. Check a lane earlier when a consequential contract failure would be costly to discover after integration.
  - **Final reviewer.** Review the integrated diff and independently probe the highest-risk assumptions or edge cases. Record expectations before inspecting edits. Repeat an acceptance flow when probing a distinct failure mode or when the existing evidence is insufficient.
  - **Specialist reviewer.** Add one only for a concrete unresolved risk that calls for distinct expertise. Name the question and expected evidence, such as whether older clients handle a changed response or whether a new setting is discoverable at mobile width. Give them the relevant spec and candidate in a fresh context. Sequence reviews if slots are limited.
- Verifiers and reviewers leave product files and repo tests untouched. Save probes and logs in isolated ignored scratch space. Return short bullets with the checked version, verdict, gaps and evidence links. Distinguish defects, ambiguities and optional improvements. Give defects a location, expected and observed behavior, and steps to reproduce. Read detailed evidence on demand.

## Repair and accept

- Route defects to owners for reproduction, repair and regression coverage. Have reporters recheck. Replace unavailable checkers with fresh agents who derive cases before seeing reproductions. Repeat invalidated checks and return subsequent changes to the final reviewer. Reuse evidence only for unchanged inputs and environment.
- Accept when required checks pass on the final version and blocking findings are fixed, disproved or explicitly accepted. Report missing required independence and withhold full acceptance. Summarize roles, requested and confirmed models, evidence, assumptions, skipped checks and residual risks.

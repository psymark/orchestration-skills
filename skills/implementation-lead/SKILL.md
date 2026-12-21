---
name: implementation-lead
description: Use when the caller requests Implementation Lead or wants the main session to implement an agreed spec, own backend work and delegate independent verification and specialist reviews.
---

# Implementation Lead

## Build

- The lead implements all work by default. For frontend-only or backend-only tasks, the lead is the sole builder.
- For full-stack tasks, the lead owns the backend. Delegate the frontend to a builder using the same model as the lead only when the frontend is complex enough to warrant a second builder and can proceed independently.
- Before parallel work, the lead settles how the frontend and backend communicate. Show the caller the shared contract, an example and any compatibility impact. Get agreement before either builder starts dependent work. Reuse an already agreed contract.
- When the frontend is delegated, both builders work in parallel against the agreed contract. Each builder independently finds and edits the files in their own domain. If the contract changes, pause affected work and renew agreement.
- Each builder reviews their diff and runs focused checks. Once all builders finish, make the complete change available to the verifier in one runnable checkout.

## Delegate explicitly

- Only the lead delegates. Start each new worker with fresh context. Explicitly set its model and reasoning effort, even when matching the lead. Avoid inheriting conversation history or model settings.
- When waiting is the only work left, prefer a long wait that returns on worker updates. Avoid polling for progress.
- Respect caller and platform constraints. On every assignment, retry and fallback, keep only the newest generally available version per family. Compare versions numerically and exclude preview, legacy and superseded models.
- Choose the cheapest capable option within each role's requirements. Prefer a lightweight model for isolated read-only probes when it can reliably judge the result.

## Keep context lean

- Record the baseline and preserve existing edits. For delegated work, keep one shared note outside the source tree. Update it at handoffs or pauses with the contract, owners, progress, open findings, evidence links and next steps.
- Resume the original builders for fixes. After a context reset, check the note against the live diff and active workers before continuing.
- Start each verifier and reviewer in a fresh, read-only session with the spec, agreed contract, baseline, completed change and run instructions. Omit builder reasoning, suggested cases and prior verdicts. Keep test output outside the source tree.

## Verify the whole change

- Assign one independent verifier to the complete change. The verifier derives expected behavior from the spec and baseline before inspecting edits or new tests. Flag plausible competing interpretations even when checks pass.
- Start the required services in an isolated test environment. Exercise real entry points and any affected frontend/backend interactions, run relevant regressions and probe risky boundaries and failure paths with targeted experiments.
- For web flows, use Playwright assertions. Capture screenshots for visual requirements or failure evidence.

## Review after verification

- Start separate read-only reviewers in parallel on the same verified version. Each inspects the diff and probes risks in their area.
- Limit specialist review to three rounds. The initial parallel review counts as round one. Each recheck of a revised version counts as one more round, regardless of how many reviewers participate.
- **Logic** checks correctness, edge cases and failure handling across affected services and clients.
- **Simplicity** checks for unnecessary complexity, duplication and avoidable abstractions. Explain the concrete maintenance benefit of each proposed simplification.
- **User experience** joins for web changes. Walk the user journey and check clarity, feedback, accessibility and layout at relevant screen sizes.

## Repair and accept

- Block only on reproducible spec or contract failures, regressions, broken builds, failed required checks or concrete security, privacy or data-loss risks. Require a location, expected and observed behavior and realistic evidence. For sensitive risks, document the failure path if a safe probe is unavailable.
- The lead evaluates each proposed simplification. While another review round remains, the owning builder applies every low-risk simplification with a clear maintenance benefit. Skip speculative refactors and stylistic preferences.
- Wait for all active reviewers and checks on the current revision to finish before editing it. Investigate and reproduce findings in the meantime without changing that revision. Group compatible fixes and simplifications into one repair pass.
- Before editing, the owning builder reproduces the blocker or, if a sensitive risk cannot be reproduced safely, validates the documented failure path against the code or configuration.
- Challenge unsupported findings with evidence and add regression coverage for fixes. After two failed attempts on one finding, stop retrying, reassess and escalate unresolved decisions to the caller.
- Resume the original verifier and reviewers to repeat affected checks and reviews. Have each reporter recheck fixes for their findings. Use a fresh worker for a recheck only if the original is unavailable, its context is stale or independent arbitration is needed. Reuse evidence only for unchanged inputs and environment.
- After round three, stop the repair loop. Escalate unresolved blockers to the caller and report remaining simplifications as follow-ups. The cap never waives required checks or reviews.
- Accept when required checks and reviews cover the final version and blockers are fixed, disproved or explicitly accepted by the caller. Withhold acceptance if required checks or independent reviews are missing.
- Return short bullets with outcomes, blockers, evidence links and remaining risks.

# Checkpoint and recovery

Copy [state.yaml](../assets/state.yaml) to the project’s local run directory, defaulting to `.super-team/<run-id>/state.yaml`. Keep run files outside the product diff. One orchestrator writes the checkpoint by atomic rename from a temporary file in the same directory.

## During the run

- **Start.** Pin the agreed brief and acceptance criteria. Record the target checkout, baseline, and paths and fingerprints of pre-existing user edits. Isolate overlapping changes. Save lane ownership, prerequisites and required checks before dispatch.
- **Dispatch and return.** Before dispatch, save the attempt ID, role, lane or review area, round, input candidate, and status. Add the runtime agent ID when available. On return, record the artifact or check result with its command or scenario and observed evidence. Identify checked content by commit or reproducible snapshot including relevant uncommitted and untracked files. Retain artifacts through completion.
- **Rounds and findings.** Advance the verification or review round for a new candidate. A retry on the same candidate gets a new attempt ID in that round. Link each finding to its source attempt, owner, fix and passing recheck, or the caller’s explicit acceptance. Invalidate affected checks when inputs change. Record why any reused evidence covers the new candidate.
- **Integration.** Before applying a lane, save its artifact, target checkout, intended operation, and starting candidate in `integration.pending_operation`. Clear it in the same checkpoint that records the outcome and resulting candidate.
- **Progress.** Save the next action at each handoff or phase change. Track the overall phase (`implementation`, `integration`, `review`, `blocked`, `complete`) separately from each lane’s status (`pending`, `building`, `verifying`, `verified`, `integrated`, `blocked`). Save the resume phase when blocked.

## On resume

Open the supplied checkpoint or the unique matching active run. Compare the pinned spec, actual checkout, preserved user edits, and lane artifacts with recorded inputs before trusting earlier passes.

Reconcile outstanding attempts with live agent status and recovered artifacts. Before reassigning a writer, establish that the old writer has stopped, use an isolated checkout, or wait. Rerun checks with missing evidence.

For a pending integration, compare history, working files, and any in-progress merge with the recorded baseline and lane artifact before retrying. If ownership of changes is unclear, reconstruct in isolation or record a blocker. Continue from the earliest unmet dependency or check, preserving earlier rounds.

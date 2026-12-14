# Checkpoint and recovery

For delegated or resumable work, copy [state.yaml](../assets/state.yaml) to a durable local run directory outside the product diff, defaulting to `.super-team/<run-id>/state.yaml`. For a short solo task, the chat is sufficient unless the caller requests a checkpoint.

## During the run

Only the lead writes state. Replace it atomically using a temporary file in the same directory. Update the next action at handoffs, findings, integration and stops. Record decisions, active assignments, open findings and links to evidence so the lead can resume after compaction. Retain full attempt history when needed for audit or diagnosis.

- Before edits, pin the brief, acceptance criteria, checkout, baseline and fingerprints of pre-existing changes. Preserve originals or isolate overlapping work. Record ownership and dependencies before dispatch and add live agent IDs when available.
- Add required checks and review areas to `checks` as `pending` when selected, before dispatching affected work. Update their status and evidence as results arrive.
- Identify checked inputs by commit or a manifest covering relevant modified and untracked files, dependencies and environment. Keep commands, custom probes and observed results. Retain a patch including new files or a snapshot when needed to reconstruct work or test in isolation. Reuse identical artifacts.
- Before a merge or patch application, record the operation, source, target and starting state. Clear it in the same update that records the outcome and resulting version.
- Record each finding’s reporter agent ID or originating check alongside its fix owner. Link the fix and recheck or explicit caller acceptance. Record blockers and what's needed to resume.

## On resume

Open the supplied checkpoint or the unique matching active run. For version 1, use lanes and attempts to recover assignments and evidence, check `integration.pending_operation` and preserve existing records and required checks.

Compare the brief, actual files, user edits and live writers with saved state. Confirm previous writers stopped before reassignment or isolate replacements. Reconcile pending operations against history and working files before retrying. If ownership is unclear, preserve changes and block conflicting work.

Invalidate checks affected by changed inputs or missing evidence. Continue from the earliest unmet dependency or check.

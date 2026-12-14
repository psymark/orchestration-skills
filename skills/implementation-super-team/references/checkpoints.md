# Checkpoint and recovery

Before edits, note the brief and acceptance criteria, checkout, starting revision and fingerprints of existing changes. Preserve originals or isolate overlapping work. Short solo tasks can keep these notes in chat. If the task grows, create a checkpoint from the original notes and subsequent decisions as soon as delegation or a long run becomes likely. Never treat later edits as the starting state.

For planned delegation or resumable work, create the checkpoint before edits. Start new checkpoints from [state.yaml](../assets/state.yaml). Set a unique run ID. Default to `.super-team/<run-id>/state.yaml` at the checkout root. Keep logs and artifacts alongside the checkpoint.

If Git doesn't already ignore `.super-team/`, create `.super-team/.gitignore` containing `*` without overwriting existing files. Exclude run files from staging, product diffs and input manifests. Read-only workers may write logs and isolated test outputs but must leave product files unchanged.

## During the run

Only the lead updates state. Replace it atomically via a temporary file in the same directory. Save decisions, evidence links and next action at handoffs, findings, integration and stops. Use stable IDs for work, checks and findings. Update `mode` to reflect actual delegation. Any builder makes the run delegated implementation. Delegating only verification or review counts as review-only.

- Before dispatch, record ownership, dependencies, checkout and base revision or manifest. Add agent IDs when available. Track work from pending to running to done. On return, identify each builder's output by commit, patch or checkout plus manifest.
- Record required checks and review areas as pending when selected, before dispatching affected work. Distinguish automated checks, lane verification, integration verification and specialist review. Record commands, scenarios and observed results. Mark omitted planned checks with a reason, using `skipped` for optional checks and `blocked` for required ones. Keep custom probes. Identify inputs by commit or manifest covering relevant edits, untracked files, dependencies and environment. Save patches including new files or snapshots when needed for reconstruction or isolation.
- Before merging or applying a patch, record source, target, operation and starting state. Clear it alongside the outcome and resulting version. Reset affected checks to pending when inputs change.
- Link each open finding to its reporter or originating check and fix owner. Record a verified fix, disproof with evidence or explicit caller acceptance.
- Set run status to `blocked` with the missing input, `active` when continuing and `complete` only after final acceptance.

## On resume

Open the supplied checkpoint or the unique matching active or blocked run for this checkout and brief. Skip completed runs. Preserve version 1 in place, including lanes, attempts, `integration.pending_operation`, required checks, `review.required_lenses`, `phase` and `blocker.resume_phase`.

Compare the brief, checkout, user edits, live writers and each builder's base and artifact with recorded state. Confirm previous writers stopped before reassignment or isolate replacements. Reconcile pending operations against history and working files before retrying. Preserve ambiguous changes and block conflicting work.

Invalidate checks affected by changed inputs or missing evidence. Continue from the earliest unmet dependency or check.

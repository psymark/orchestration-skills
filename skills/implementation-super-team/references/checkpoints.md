# Worker evidence and recovery

## Worker evidence

Use a unique `.super-team/<run-id>/` directory for delegation and checkpointing. Share it across workers when accessible. Tell verifiers to stay out of other workers' evidence directories until they record their cases and expected results. Before writing evidence, ensure Git ignores `.super-team/` in that checkout. Include this instruction in worker briefs. Where needed, create `.super-team/.gitignore` containing `*` without overwriting existing files. Exclude run files from staging, product diffs and input manifests.

Give each worker a separate directory under the run and record its agent ID there when available. For each attempt, record the requested model, tier, effort and any escalation reason in worker evidence. Note unavoidable inheritance. Record runtime-confirmed settings separately. Share paths accessible to the recipient, copying artifacts across isolated checkouts as needed. Verifiers and reviewers may write evidence and isolated test outputs where permitted, but must leave product files unchanged. If a worker cannot write evidence, have the lead capture its output directly to a file when possible. Otherwise have it return concise supporting evidence for the lead to save. Record the tested commit or input manifest with every check, including evidence captured by the lead.

## When to checkpoint

Create `state.yaml` from [the template](../assets/state.yaml) in the run directory before edits for planned handoffs to another lead, cross-session work or multiple delegated builders. Otherwise evidence files suffice regardless of verifier or reviewer count.

Record the brief, acceptance criteria, checkout, starting revision and fingerprints of existing changes. If the run grows, checkpoint the original baseline and subsequent decisions before a second builder starts, a change of lead or a planned pause.

## During a checkpointed run

Only the lead updates state. Replace it atomically via a temporary file in the same directory. Save decisions, evidence links and next action at handoffs, findings, integration and stops. Use stable IDs for work, checks and findings. Update `mode` to reflect actual delegation. Any builder makes the run delegated implementation. Delegating only verification or review counts as review-only.

- Before dispatch, record ownership, dependencies, checkout and base revision or manifest. Append the requested model, tier, effort and any escalation reason to the work or check entry for each attempt. Add agent IDs and confirmed settings when available. Track work from pending to running to done. On return, identify each builder's output by commit, patch or checkout plus manifest.
- Record required checks and review areas as pending when selected, before dispatching affected work. Distinguish automated checks, lane verification, integration verification and specialist review. For combined checks, list every requirement covered. Record commands, scenarios and observed results. Mark omitted planned checks with a reason, using `skipped` for optional checks and `blocked` for required ones. Keep custom probes. Identify inputs by commit or manifest covering relevant edits, untracked files, dependencies and environment. Save patches including new files or snapshots when needed for reconstruction or isolation.
- Before merging or applying a patch, record source, target, operation and starting state. Clear it alongside the outcome and resulting version. Reset affected checks to pending when inputs change.
- Link each open finding to its reporter or originating check and fix owner. Record a verified fix, disproof with evidence or explicit caller acceptance.
- Set run status to `blocked` with the missing input, `active` when continuing and `complete` only after final acceptance.

## On resume

Open the supplied checkpoint or the unique matching active or blocked run for this checkout and brief. Skip completed runs. Preserve version 1 in place, including lanes, attempts, `integration.pending_operation`, required checks, `review.required_lenses`, `phase` and `blocker.resume_phase`.

Compare the brief, checkout, user edits, live writers and each builder's base and artifact with recorded state. Confirm previous writers stopped before reassignment or isolate replacements. Reconcile pending operations against history and working files before retrying. Preserve ambiguous changes and block conflicting work.

Invalidate checks affected by changed inputs or missing evidence. Continue from the earliest unmet dependency or check.

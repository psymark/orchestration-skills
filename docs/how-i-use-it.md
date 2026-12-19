# How I use it

A short guide to the workflow these skills are built for. It's how I work today, not a rule.

## One main session

I keep one main session open per project. It is the hub: I talk to it, it holds the plan, and it decides what runs where. It owns shared contracts, integration and final acceptance.

1. **Agree on the spec first.** In the main session, talk the task through until there's a spec with clear acceptance criteria. Getting grilled on the plan at this stage saves more time than anything the team does later. If the spec has natural parallel parts, write them down as *Implementation lanes*: the skill uses them as-is.
2. **Invoke the super team from the main session.** *"Use an implementation super team to build this spec."* The main session becomes the orchestrator. It handles routine work itself, delegates independent pieces when useful and checks the integrated workflow. For consequential risks, one independent worker verifies behavior and probes failure cases. Resumable runs and runs with multiple delegated builders save state in `.super-team/<run-id>/state.yaml` at the checkout root by default.
3. **Stay in the main session while it works.** Answer the trade-offs it surfaces, and accept or reject review findings. If a checkpointed run stops, ask the lead to resume from the earliest unmet step.

## Other sessions, run from the main one

Not everything belongs in the super team run. When a separate task turns up, such as a bug found in passing, a research question or an unrelated change, I start it as its own session from the main one instead of letting it creep into the current run. Each side session gets its own worktree and a short brief, and reports back to the main session when it's done.

The rule of thumb:

- **Subagents** for pieces of the task in hand: builders, verifiers, reviewers. Their results come back to the orchestrator.
- **Separate sessions** for tasks with their own outcome: their own branch, PR or repo.
- **The main session** keeps the overview and never loses the thread.

## When not to use it

For a small, low-risk change, I usually keep the work in the main session. The super team pays for itself when the work splits into lanes, or when being wrong is expensive enough to justify independent verification. We're measuring where that line actually is with [swe-orchestration-bench](https://github.com/psymark/swe-orchestration-bench).

# How I use Implementation Lead

## One main session

I keep one main session open per project. I talk to it, it holds the plan, and it owns integration and final acceptance.

1. **Agree on the spec first.** In the main session, talk the task through until there are clear acceptance criteria.
2. **Invoke Implementation Lead.** Ask “Use Implementation Lead to build this spec.” The lead usually builds the whole change. If a complex frontend can proceed independently, the lead owns the backend and agrees on the shared contract with me before delegating the frontend.
3. **Stay in the main session through acceptance.** Once the complete change is runnable, an independent verifier checks it against the spec. Logic and Simplicity reviewers follow, with UX review for web changes. The lead groups fixes and asks the original verifier and reviewers to repeat affected checks.

## Other sessions

When a separate task turns up, such as an unrelated bug or a research question, I give it its own session with a short brief. If it needs code changes, I give it its own worktree. The main session coordinates the implementation run. Each verifier and reviewer starts in a fresh, read-only session.

For a small, low-risk edit, I usually ask the main session to make the change directly. I reach for Implementation Lead when I have an agreed spec and want independent verification and review.

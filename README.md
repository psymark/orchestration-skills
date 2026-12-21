# orchestration-skills

One lead session coordinates implementation, verification and review of an agreed spec.

Each skill here is a hypothesis about what a good team looks like. We test those hypotheses with [swe-orchestration-bench](https://github.com/psymark/swe-orchestration-bench), which runs a skill and a set of baselines on the same coding tasks and grades them with hidden acceptance tests. We compare success, cost and time against simpler setups.

> **Status: early.** Both workflows are experimental. Neither is published to a marketplace yet.

## Skills

| Skill | What it does |
| --- | --- |
| [`implementation-super-team`](skills/implementation-super-team/SKILL.md) | Delegates independent work when useful. The lead can verify simple, low-risk changes directly and assigns independent reviewers to consequential risks. |
| [`implementation-lead`](skills/implementation-lead/SKILL.md) | The lead implements the change by default. On full-stack tasks, the lead owns the backend and may delegate complex, independent frontend work. Every run gets one independent verifier followed by Logic and Simplicity reviewers. Web changes also get UX review. |

## Install

Clone the repository, then copy or link either folder from `orchestration-skills/skills/` into your agent’s skills directory. Keep the folder name and its contents together.

```bash
git clone https://github.com/psymark/orchestration-skills.git
```

With an agreed spec in the session, ask for either workflow.

- “Use Implementation Lead to build this spec.”
- “Use an implementation super team to build this spec.”

## How I use Super Team

See [docs/how-i-use-it.md](docs/how-i-use-it.md): one main session that holds the plan, with other sessions and subagents fanned out from it.

## Super Team patterns and the open question

The lead keeps the five stages even on solo tasks. Workers get scoped briefs and return concise results with links to detailed evidence. The lead searches those files as needed.

- **Plan** around shared contracts and assign independent work only when it justifies the cost.
- **Build + verify** pairs builders with independent verifiers. The lead may verify a simple, low-risk lane directly if a deterministic check covers the entire change.
- **Integrate** in dependency order and verify the combined workflow. A lane verifier can check the integrated result if they authored none of the changes.
- **Review** consequential risks independently. One reviewer can also verify the integrated version.
- **Repair** findings with the original author and repeat affected checks.

Each of these holds up on its own. Whether they still pay off when you stack all of them, or whether coordination cost eats the gains, is what the benchmark is for. [docs/background.md](docs/background.md) collects the research behind each pattern and the arguments against multi-agent setups.

## Credits

The idea for the super team came from [CS Dojo](https://www.youtube.com/@CSDojo) (YK Sugi). His approach to running a team of coding agents is where this skill started. Thank you!

## License

[Apache 2.0](LICENSE)

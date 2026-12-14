# orchestration-skills

Agent skills for orchestrating teams of coding agents: one session that plans and coordinates, many workers that build, check and review.

Each skill here is a hypothesis about what a good team looks like. We test those hypotheses with [swe-orchestration-bench](https://github.com/psymark/swe-orchestration-bench), which runs a skill and a set of baselines on the same coding tasks and grades them with hidden acceptance tests. A skill earns its place by beating simpler setups on success, cost and time, not by sounding sophisticated.

> **Status: early.** One skill, being refined as the benchmark results come in. Not published to any marketplace yet.

## Skills

| Skill | What it does |
| --- | --- |
| [`implementation-super-team`](skills/implementation-super-team/SKILL.md) | Implements an agreed spec with one integration owner. Delegates independent work when useful, checkpoints team runs and assigns independent reviewers to consequential risks. |

Small changes can stay with the lead. A change to a critical calculation may still need an independent reviewer even if it touches only one file.

## Install

Clone the repo and link the skill into your Claude Code skills folder:

```bash
git clone https://github.com/psymark/orchestration-skills.git
```

```bash
ln -s "$PWD/orchestration-skills/skills/implementation-super-team" ~/.claude/skills/implementation-super-team
```

Then, in a session that already has an agreed spec, ask for it: *"Use an implementation super team to build this spec."* The skill also ships an `agents/openai.yaml`, so Codex can pick it up from `~/.codex/skills` (or wherever your Codex install reads skills from).

## How I use it

See [docs/how-i-use-it.md](docs/how-i-use-it.md): one main session that holds the plan, with other sessions and subagents fanned out from it.

## The patterns, and the open question

The super team combines several patterns, each with its own research behind it:

- **Builder + verifier**: builders run targeted checks. The lead adds an independent lane verifier when errors would be costly or hard to detect.
- **Lanes**: split the work by owned files so builders can run in parallel without stepping on each other.
- **Single integration owner**: the lead combines changes in dependency order. When builders implement any part, an independent verifier checks the integrated workflow, shared contracts and relevant regressions.
- **Specialist review**: separate reviewers look for failures beyond the acceptance criteria and recheck fixes.
- **Checkpointing**: delegated and resumable runs save progress under `.super-team/` in the checkout. Short solo tasks can keep notes in chat.

Each of these holds up on its own. Whether they still pay off when you stack all of them, or whether coordination cost eats the gains, is what the benchmark is for. [docs/background.md](docs/background.md) collects the research behind each pattern and the arguments against multi-agent setups.

## Credits

The idea for the super team came from [CS Dojo](https://www.youtube.com/@CSDojo) (YK Sugi). His approach to running a team of coding agents is where this skill started. Thank you!

## License

[Apache 2.0](LICENSE)

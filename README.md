# orchestration-skills

These skills help a lead coding agent coordinate workers as needed.

Each skill here is a hypothesis about what a good team looks like. We test those hypotheses with [swe-orchestration-bench](https://github.com/psymark/swe-orchestration-bench), which runs a skill and a set of baselines on the same coding tasks and grades them with hidden acceptance tests. A skill earns its place by beating simpler setups on success, cost and time, not by sounding sophisticated.

> **Status: early.** One skill, being refined as the benchmark results come in. Not published to any marketplace yet.

## Skills

| Skill | What it does |
| --- | --- |
| [`implementation-super-team`](skills/implementation-super-team/SKILL.md) | Implements an agreed spec with one integration owner. Works solo by default and delegates independent work or consequential review when useful. |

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

The lead runs routine checks directly. When model selection is available, the lead chooses from eligible models at low reasoning effort. Lightweight models handle lookups and mechanical edits. General coding models handle implementation and review. Escalation requires evidence of a reasoning limitation.

- **Lanes** give builders separate paths and shared contracts. Group related work under one owner.
- **Self-review** requires each author to check for unnecessary complexity and duplication before handoff.
- **Integration** stays with the lead, who checks the combined workflow and relevant regressions.
- **Independent review** combines verification and failure testing in one read-only pass for consequential risks.
- **Checkpointing** saves resumable runs and runs with multiple delegated builders under `.super-team/`. Short runs can use chat notes.

The benchmark measures when these patterns justify their coordination costs. [docs/background.md](docs/background.md) collects the research behind each pattern and the arguments against multi-agent setups.

## Credits

The idea for the super team came from [CS Dojo](https://www.youtube.com/@CSDojo) (YK Sugi). His approach to running a team of coding agents is where this skill started. Thank you!

## License

[Apache 2.0](LICENSE)

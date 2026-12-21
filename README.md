# orchestration-skills

One lead session coordinates a team of coding agents through Plan, Build + verify, Integrate, Review and Repair.

Each skill here is a hypothesis about what a good team looks like. We test those hypotheses with [swe-orchestration-bench](https://github.com/psymark/swe-orchestration-bench), which runs a skill and a set of baselines on the same coding tasks and grades them with hidden acceptance tests. We compare success, cost and time against simpler setups.

> **Status: early.** Both workflows are experimental. Not published to any marketplace yet.

## Skills

| Skill | What it does |
| --- | --- |
| [`implementation-super-team`](skills/implementation-super-team/SKILL.md) | Implements an agreed spec with one integration owner. Delegates independent work when useful and assigns independent reviewers to consequential risks. |
| [`implementation-lead`](skills/implementation-lead/SKILL.md) | The lead builds the backend and services. One verifier tests the integrated change before Logic and Simplicity reviewers check it. Web changes also get UX review. |

With Super Team, small changes can stay with the lead. A change to a critical calculation may still need an independent reviewer even if it touches only one file.

## Install

Clone the repo and link the skill into your Claude Code skills folder:

```bash
git clone https://github.com/psymark/orchestration-skills.git
```

```bash
ln -s "$PWD/orchestration-skills/skills/implementation-super-team" ~/.claude/skills/implementation-super-team
```

Then, in a session that already has an agreed spec, ask for it: *"Use an implementation super team to build this spec."* The skill also ships an `agents/openai.yaml`, so Codex can pick it up from `~/.codex/skills` (or wherever your Codex install reads skills from).

To use Implementation Lead in Codex, run these commands from the same directory where you ran `git clone`.

```bash
mkdir -p ~/.codex/skills
ln -s "$PWD/orchestration-skills/skills/implementation-lead" ~/.codex/skills/implementation-lead
```

> Use $implementation-lead to build this spec. Keep backend work here and delegate the frontend to a builder using the same model.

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

# orchestration-skills

[Implementation Lead](skills/implementation-lead/SKILL.md) is the foundation for this collection. One lead session implements an agreed spec and coordinates independent verification and specialist review.

We use [swe-orchestration-bench](https://github.com/psymark/swe-orchestration-bench) to compare workflows on the same coding tasks. Hidden acceptance tests measure success, and we track cost and wall-clock time alongside it.

Implementation Lead is experimental and available to install from this repository.

## Implementation Lead

The lead builds by default and owns the backend on full-stack tasks. It may delegate complex frontend work that can proceed independently against an agreed contract. An independent verifier checks the complete change, then Logic and Simplicity reviewers inspect it. Web changes also get UX review.

## Install

Clone the repository, then copy or link the `orchestration-skills/skills/implementation-lead` folder into your agent’s skills directory. Keep the folder name and its contents together.

```bash
git clone https://github.com/psymark/orchestration-skills.git
```

With an agreed spec in the session, ask “Use Implementation Lead to build this spec.”

See [How I use it](docs/how-i-use-it.md) for the workflow and [Background](docs/background.md) for the research behind it.

## Credits

Thank you to [YK Sugi (CS Dojo)](https://www.youtube.com/@CSDojo). His approach to coordinating a team of coding agents inspired many of the ideas behind this project.

[Google Research’s study of agent coordination](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/) examines when parallel workers help and when coordination costs hurt performance.

## License

[Apache 2.0](LICENSE)

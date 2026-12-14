# Background: the patterns and the research behind them

The super team stacks several orchestration patterns. Each is well supported on its own. This page lists where each comes from, and the evidence that stacking them might not help. Whether the combination beats its parts is the question [swe-orchestration-bench](https://github.com/psymark/swe-orchestration-bench) is built to answer.

## Builder + verifier

The agent that wrote the code is a poor judge of whether it works. A separate check, grounded in execution rather than opinion, is more reliable.

- Cobbe et al., [*Training Verifiers to Solve Math Word Problems*](https://arxiv.org/abs/2110.14168) (2021). Generating many candidates and letting a verifier pick beats fine-tuning the generator alone.
- Lightman et al., [*Let's Verify Step by Step*](https://arxiv.org/abs/2305.20050) (2023). Checking each step of the work beats checking only the final answer.
- Huang et al., [*Large Language Models Cannot Self-Correct Reasoning Yet*](https://arxiv.org/abs/2310.01798) (2023). Without external feedback, models asked to review their own answers often make them worse. The skill asks independent reviewers to produce reproducible evidence for consequential behavior.
- Chen et al., [*CodeT: Code Generation with Generated Tests*](https://arxiv.org/abs/2207.10397) (2022) and Li et al., [*Competition-Level Code Generation with AlphaCode*](https://arxiv.org/abs/2203.07814) (2022). Executing candidates against tests is a strong filter for code.
- Huang et al., [*AgentCoder*](https://arxiv.org/abs/2312.13010) (2023). Separate programmer, test-designer and executor agents outperform a single agent doing all three.

## Iterate on feedback

Failures go back to the builder with the finding, and the fix is verified independently.

- Madaan et al., [*Self-Refine*](https://arxiv.org/abs/2303.17651) (2023) and Shinn et al., [*Reflexion*](https://arxiv.org/abs/2303.11366) (2023). Feedback loops improve results, most of all when the feedback comes from something external, such as test output.
- Anthropic, [*Building effective agents*](https://www.anthropic.com/engineering/building-effective-agents) (2024). Names this the *evaluator–optimizer* workflow.

## Lanes and an orchestrator

Split the work into lanes with owned files, run them in parallel, and have one orchestrator coordinate and integrate.

- Anthropic, [*Building effective agents*](https://www.anthropic.com/engineering/building-effective-agents) (2024). The *orchestrator–workers* and *parallelization (sectioning)* workflows.
- Anthropic, [*How we built our multi-agent research system*](https://www.anthropic.com/engineering/built-multi-agent-research-system) (2025). A lead agent with parallel subagents beat a single agent on breadth-first tasks, at several times the token cost, and worked best when subtasks had clear boundaries.
- Hong et al., [*MetaGPT*](https://arxiv.org/abs/2308.00352) (2023) and Qian et al., [*ChatDev*](https://arxiv.org/abs/2307.07924) (2023). Role-based software teams with standard procedures and structured handoffs.

## Specialist review

A fresh specialist can verify related risks together on the integrated candidate and return to check fixes.

- Du et al., [*Improving Factuality and Reasoning through Multiagent Debate*](https://arxiv.org/abs/2305.14325) (2023). Several independent agents catch errors that one misses.

## The case against stacking them

- Cognition, [*Don't Build Multi-Agents*](https://cognition.ai/blog/dont-build-multi-agents) (2025). Parallel agents that don't share full context make conflicting decisions. The skill answers this with owned paths, shared contracts released before dependent work, and a single integration owner, but that answer has to be measured.
- Cemri et al., [*Why Do Multi-Agent LLM Systems Fail?*](https://arxiv.org/abs/2503.13657) (2025). Most failures come from specification, coordination and verification problems, not from weak models. Each added role is another handoff that can go wrong.
- Cost. Every verifier and reviewer spends tokens and wall-clock time. A team that is a bit more reliable but costs five times as much may lose to one agent run twice.

## What we measure

On the same tasks, from the same starting state, graded by hidden acceptance tests (in the spirit of Jimenez et al., [*SWE-bench*](https://arxiv.org/abs/2310.06770), 2023):

- the full super team against a single agent and simpler variants (builder + verifier only, lanes without review, and so on);
- success rate with confidence intervals, tokens, cost and time for each.

If a pattern doesn't earn its keep in the combination, it comes out of the skill.

# agent-skills

**Small, reusable playbooks for AI agents: the SKILL.md files I use across a team of Grok Bots.**

Each skill is a short, opinionated checklist an agent loads before a class of task, so the behavior is consistent across agents and doesn't depend on whatever the last chat happened to say.

| skill | what it makes the agent do |
|---|---|
| [`data-chart-style`](skills/data-chart-style/SKILL.md) | headline with the number first, one chart per point, colorblind-safe, source and date range in small print |
| [`data-report-page`](skills/data-report-page/SKILL.md) | when a data answer should become a shareable page |
| [`experiment-analysis`](skills/experiment-analysis/SKILL.md) | A/B design and readout: power, sample-ratio check, CI, guardrails, ship / don't ship / extend |
| [`metric-anomaly-investigation`](skills/metric-anomaly-investigation/SKILL.md) | rule out data quality and calendar first, then segment, then product causes; end with confidence and next query |
| [`routine-healthcheck`](skills/routine-healthcheck/SKILL.md) | audit scheduled agent routines for token waste and report only what is actionable |
| [`check-in`](skills/check-in/SKILL.md) | verify, then walk the owner through every open item until each has a decision |
| [`offload-to-cheap-llm`](skills/offload-to-cheap-llm/SKILL.md) | send mechanical text work to a cheap model; keep judgment for the strong one |

Format: Markdown with YAML front matter (`name`, `description`), compatible with agents that load skills by name and description. Drop the folders into your agent's skills directory.

Companion repos: `agent-ledger`, `llm-offload`, `grok-bot-team-playbook`.

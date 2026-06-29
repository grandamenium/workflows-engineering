# Workflows Engineering

A standalone skill for designing Claude Code Dynamic Workflows.

Use it when you need to turn repeatable agent work into an auditable, observable, repeatable, and optimizable process. The skill helps decide when to use Dynamic Workflows versus skills, subagents, MCP, slash commands, hooks, or schedulers.

## What It Covers

- Claude Code Dynamic Workflow mechanics and limits
- JavaScript workflow script anatomy
- Session transcripts and generated script storage under `~/.claude/projects/`
- Saved workflow command storage under `.claude/workflows/` and `~/.claude/workflows/`
- `/workflows` observability, phase views, subagent details, and run controls
- Loop design: trigger, goal, inputs, phases, workers, checks, stop rule, artifacts, and metrics
- Workflow spec templates
- Maker and reviewer patterns
- Use cases for research, code review, content analysis, QA, and data extraction
- Runtime risks, testing strategy, improvement metrics, and failure modes
- Validation notes separating official docs, observed behavior, and design advice

## Install

Copy this directory into your skills folder:

```bash
mkdir -p ~/.claude/skills/workflows-engineering
cp -R SKILL.md references metadata.json ~/.claude/skills/workflows-engineering/
```

Then ask your agent about Claude Code Dynamic Workflows, workflow design, agentic loops, or when to use workflows versus neighboring primitives.

## Structure

- `SKILL.md`: trigger guidance, core mechanics, and design procedure
- `references/`: deeper reference docs loaded only when needed
- `metadata.json`: catalog metadata

## License

MIT

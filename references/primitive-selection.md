# Primitive Selection

Use this reference when deciding whether a task should become a Dynamic Workflow, skill, subagent, MCP integration, hook, slash command, or scheduled job.

## Dynamic Workflow

Use a Dynamic Workflow when:

- The process has multiple phases.
- Many parts can run in parallel.
- Intermediate results would clutter the main chat.
- The process should be saved and reused.
- The result needs structured artifacts.
- The process needs independent review.
- The user wants to compare runs over time.

Avoid a Dynamic Workflow when:

- The task is a one-off question.
- The task needs frequent back-and-forth with the user.
- A single small subagent is enough.
- The process has no clear stop rule.

## Skill

Use a skill when:

- The main value is reusable guidance.
- Claude needs a compact procedure or policy.
- The task has templates or reference files.
- The user wants repeatable behavior, not a new runtime process.

## Subagent

Use a subagent when:

- One bounded task needs isolation.
- The main chat should stay clean.
- The work has clear ownership.
- A separate perspective is useful.

## MCP

Use MCP when:

- Claude needs a tool boundary to another system.
- Data should be queried through an API instead of pasted into chat.
- Updates should happen through a structured integration.

## Hook

Use a hook when:

- A rule must run automatically.
- The result should not depend on model compliance.
- The action belongs to a lifecycle event.

Examples:

- Format after edits
- Block unsafe commands
- Run checks before completion
- Add deterministic logging

## Slash Command

Use a slash command when:

- The user needs a fast entry point.
- The process starts from a simple command.
- The command can wrap a saved workflow or a reusable prompt.

## Scheduler

Use a scheduler when:

- The process must start at a time or interval.
- The scheduled action can launch a saved workflow command.
- The workflow itself remains responsible for the actual work.

Keep scheduling separate from workflow design: the scheduler starts the process, the workflow performs the process.

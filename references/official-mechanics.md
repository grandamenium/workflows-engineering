# Official Mechanics

This reference summarizes the Claude Code Dynamic Workflows behavior that should be treated as documented product behavior. Check the current Claude Code docs before quoting version gates, limits, or provider availability in public material.

## Feature Shape

Dynamic Workflows let Claude Code turn a large task into a JavaScript workflow script. The script runs in the workflow runtime, coordinates phases and subagents, and returns a final result to the session.

The generated script is coordination code. Subagents perform tool work through Claude Code permissions. This separation matters:

- The script decides phase order, branching, aggregation, and final return values.
- Subagents read files, edit files, run commands, fetch web content, and call MCP tools when permitted.
- Tool use still follows normal Claude Code permission settings.

## Starting a Workflow

Common entry points include:

- Asking Claude Code to run a task as a workflow.
- Using a documented workflow trigger.
- Enabling a workflow-oriented effort mode.
- Running a built-in workflow feature.
- Running a saved workflow command.

Before launch, Claude Code may show planned phases and a way to inspect the generated script.

## Live Inspection

Use `/workflows` or the task panel to inspect active and recent runs. Useful signals include:

- Phase progress
- Subagent count and status
- Token use
- Elapsed time
- Recent tool calls
- Results
- Pause, resume, stop, or save controls where available

## Storage Surfaces

Documented storage surfaces include:

- `~/.claude/projects/`: session transcript area
- `.claude/workflows/`: project-scoped saved workflow commands
- `~/.claude/workflows/`: personal saved workflow commands

Session transcripts are plaintext JSONL. They can include messages, tool calls, tool results, subagent conversations, and generated workflow script references. Avoid exposing sensitive values through tool output.

## Reuse

Save useful workflows as commands when the process is repeatable. Good saved workflows have:

- Clear input schema through `args`
- Short command name
- Documented output files
- Bounded scope
- Visible verification step
- Small test mode

## Limits and Cautions

Important constraints:

- Workflows can use many more tokens than normal conversation.
- Workflows can spawn many subagents, so broad runs need scope limits.
- Mid-run user input is not available except permission prompts.
- Long processes should be split at points where a person must make a decision.
- Same-session pause and resume is not the same as durable continuity after exiting Claude Code.

Design every serious workflow with a small test mode, clear output artifacts, and a verification phase.

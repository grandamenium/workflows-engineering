# Workflow Design Patterns

Use these patterns to turn a large agent task into a workflow that can be inspected, rerun, and improved.

## Basic Loop

```text
TRIGGER -> GOAL -> INPUTS -> PLAN -> WORKERS -> CHECKS -> OUTPUT -> METRICS
```

Each part should be explicit before the workflow is saved.

## Phase Structure

A practical default phase layout:

1. Validate inputs.
2. Build the plan.
3. Split work into independent units.
4. Run maker subagents.
5. Run reviewer subagents.
6. Aggregate results.
7. Verify final output.
8. Write artifacts.
9. Return a concise summary.

## Maker and Reviewer

Use separate roles for generation and checking.

Maker prompt should define:

- Assigned input
- Allowed sources
- Output schema
- Evidence requirements
- Failure label rules

Reviewer prompt should define:

- What to verify
- What counts as enough evidence
- What should be rejected
- How to label uncertainty
- What must be rerun or escalated to a human

## Artifacts

Recommended artifact set:

```text
runs/<run-id>/
  args.json
  plan.json
  phase-log.jsonl
  agent-log.jsonl
  evidence.jsonl
  decisions.jsonl
  verification.json
  metrics.json
  final-report.md
  improvement-notes.md
```

Artifacts make the workflow auditable. Metrics make it improvable.

## Stop Rules

Define stop rules before launch:

- Success criteria met
- No relevant results
- No progress after N passes
- Max items reached
- Max time reached
- Budget cap reached
- Human decision required
- Permission blocked

Never leave a workflow with an open-ended "keep trying" instruction.

## Metrics

Track process and outcome metrics:

- Elapsed seconds
- Subagent count
- Token estimate
- Items processed
- Items verified
- Failed checks
- False positives
- Duplicates removed
- Human decisions needed
- Final confidence

## Improvement Method

Change one variable at a time:

- Prompt wording
- Output schema
- Phase order
- Number of subagents
- Review strictness
- Input scope
- Model selection
- Artifact format

Rerun the same small input before scaling up.

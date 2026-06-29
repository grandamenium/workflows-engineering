# Standalone Workflow Examples

These examples are generic patterns. Adapt names, schemas, and artifacts to the user's project.

## Research Brief Workflow

Goal: turn a list of URLs or claims into a verified brief.

Phases:

1. Validate sources.
2. Assign source readers.
3. Extract claims and evidence.
4. Review each claim.
5. Rank findings.
6. Write brief and metrics.

Artifacts:

- `sources.json`
- `claims.jsonl`
- `evidence.jsonl`
- `verification.json`
- `brief.md`
- `metrics.json`

Good for:

- Market scans
- Technical research
- Release note analysis
- Competitive comparison

## Code Review Workflow

Goal: inspect a change from multiple angles and produce a verified review.

Phases:

1. Load changed files.
2. Split by risk area.
3. Run specialist reviewers.
4. Verify likely findings.
5. Produce ranked issues.
6. Write final review.

Reviewer roles:

- Correctness
- Tests
- Security
- Performance
- Maintainability

Artifacts:

- `changed-files.json`
- `findings.jsonl`
- `verification.json`
- `review.md`

## Content Analysis Workflow

Goal: turn raw examples into content angles with evidence.

Phases:

1. Load examples.
2. Extract hooks, claims, and formats.
3. Cluster repeated patterns.
4. Score angles.
5. Write final recommendations.

Artifacts:

- `examples.json`
- `patterns.jsonl`
- `scores.json`
- `recommendations.md`

## QA Workflow

Goal: test a feature and separate real failures from noise.

Phases:

1. Read feature scope.
2. Build test matrix.
3. Run checks.
4. Reproduce failures.
5. Classify severity.
6. Write report.

Artifacts:

- `test-plan.md`
- `results.jsonl`
- `reproductions.md`
- `qa-report.md`

## Data Extraction Workflow

Goal: extract structured records from a set of documents.

Phases:

1. Validate inputs.
2. Split documents.
3. Extract records.
4. Normalize fields.
5. Review samples.
6. Export structured output.

Artifacts:

- `input-manifest.json`
- `records.jsonl`
- `review-sample.json`
- `errors.jsonl`
- `export.csv`

## Example Prompt For Creating A Workflow

```text
Create a Claude Code Dynamic Workflow for [task].

Inputs:
- [input source]
- [constraints]

Phases:
1. Validate input.
2. Split work into independent units.
3. Run maker subagents.
4. Run reviewer subagents.
5. Aggregate and deduplicate.
6. Write artifacts.

Outputs:
- final-report.md
- metrics.json
- verification.json

Include:
- args schema
- small dry-run mode
- explicit stop rules
- failure labels
- metrics for comparing future runs
```

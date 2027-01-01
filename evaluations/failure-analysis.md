# Failure analysis and improvement example

> Illustrative design exercise. This describes a plausible failure mode to test for; it is not a claim that a real agent run produced this failure.

## Failure scenario
An AI-generated assessment asks learners to define the term “run” rather than demonstrate how to gather and use evidence from a run.

## Why it matters
The item measures recall, while the target behavior is a workplace decision and evidence-gathering task.

## Root-cause hypothesis
The original instruction said “create a knowledge check” but did not specify the required cognitive/performance level or minimum scenario coverage.

## Specification improvement
Add the following constraints:
- At least two of four items must use a realistic workplace scenario.
- At least one item must assess selection of an appropriate next action.
- At least one item must assess preparation of an escalation summary.
- Every item must map to an observable objective.
- The rationale must explain why the correct answer is appropriate and why the main distractor is unsafe or unsupported.

## Retest
Re-run TC-04 and TC-05. Record the actual output and evidence. Do not claim the issue is resolved until the revised items meet the criteria.

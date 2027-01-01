# ChatGPT workflow prompts and runbook

This repository uses ChatGPT as an AI-assisted learning design partner. The project owner supplies repository files as context and saves approved outputs back to GitHub. ChatGPT does not automatically synchronize with this repository.

## Before each run
- Record the date and task.
- Identify the exact source files and their Git commit/version.
- Supply `AGENT_INSTRUCTIONS.md` and the relevant context, specification, and input files.
- Ask for explicit source traceability and human-review flags.

## Prompt 1 — Evidence synthesis
Read `AGENT_INSTRUCTIONS.md`, the context files, project brief, and all supplied input files. Produce an evidence synthesis that separates source facts, interpretations, assumptions, and unknowns. Recommend the smallest intervention that addresses the evidenced performance gap. Do not invent evidence.

## Prompt 2 — Course outline
Using the approved context and evidence synthesis, draft a course outline. Map each section to learning objectives. Include learner activity, practice, estimated duration, source traceability, and SME questions. Follow the content acceptance criteria.

## Prompt 3 — Assessment draft
Draft one assessment item for each learning objective. At least half should require a realistic workplace decision or task application. Include the correct answer, rationale, plausible distractors, objective mapping, and source traceability. Flag unsupported items.

## Prompt 4 — Evaluation
Evaluate the current outline and assessment against `evaluations/quality-rubric.md` and `evaluations/test-cases.md`. Report Pass, Fail, or Needs Human Review with evidence. Do not silently fix failures.

## Prompt 5 — Revision
Revise only the failed portions. Explain each change and identify whether it addresses a context gap, specification gap, source gap, or drafting issue. Re-run the same evaluation criteria and report remaining human-review needs.

## Execution log
Record actual work in `workflow/execution-log.md`. Do not copy the illustrative results in `evaluations/evaluation-results.md` as if they came from an actual run.

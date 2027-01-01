# AI-Assisted Technical Learning Development System

**Portfolio project | Agentic Learning Design**

> **Project status:** Demonstration prototype using a fictional enterprise software product called FlowPilot. The sample content, evidence, evaluation outcomes, and review records are illustrative. They do not represent a production deployment, a real customer dataset, or measured learner outcomes.

## Project overview

This project demonstrates a structured approach to using ChatGPT as an AI-assisted learning design partner. A Git-maintained context layer defines the audience, learning objectives, terminology, instructional standards, source boundaries, and acceptance criteria. ChatGPT is then given those materials to support needs analysis, course design, assessment drafting, and quality review. A human remains responsible for validating product facts, instructional decisions, accessibility, and release approval.

## Demonstration scenario

FlowPilot is a fictional enterprise workload automation product. In the scenario, new administrators have difficulty gathering the right information when a workflow run does not complete as expected. The learning intervention focuses on locating run details, interpreting available evidence, selecting an approved next action, and preparing a useful escalation.

All product names, terminology, and scenario evidence are invented for this demonstration.

## What the project demonstrates

- A learning context layer maintained in version control.
- Explicit AI task instructions and boundaries.
- A needs-analysis decision based on supplied scenario evidence.
- A role-based course outline and sample assessment.
- Instructional quality criteria and test cases.
- Human review checkpoints and a documented release boundary.
- A method for improving specifications when generated content is weak.

## How to use this repository with ChatGPT

1. Open the relevant repository files and provide their contents to ChatGPT. For a focused task, start with `AGENT_INSTRUCTIONS.md`, then supply the relevant files from `context/`, `specifications/`, and `inputs/`.
2. Ask ChatGPT to perform one defined task at a time, such as evidence synthesis, course outlining, assessment drafting, or evaluation.
3. Require source traceability, assumptions, open questions, and human-review notes in each output.
4. Compare the output with `evaluations/quality-rubric.md` and `evaluations/test-cases.md`.
5. Record the actual prompt, date, source version, output, failures, and human decision in the execution log.
6. Save approved revisions to the appropriate folder and commit the changes to GitHub.

ChatGPT does not automatically read or update this GitHub repository in this workflow. Repository files are supplied to ChatGPT as task context, and changes are saved back to GitHub by the project owner.

## Repository map

| Folder / file | Purpose |
|---|---|
| `AGENT_INSTRUCTIONS.md` | Main task instructions and governance rules |
| `agents/` | Role instructions and reusable task prompts |
| `context/` | Personas, terminology, objectives, and design standards |
| `specifications/` | Project brief and acceptance criteria |
| `inputs/` | Fictional evidence and approved scenario facts |
| `outputs/` | Sample course outline and assessment draft |
| `evaluations/` | Rubric, test cases, illustrative evaluation, and failure analysis |
| `human-review/` | Review checklist and review-record template |
| `workflow/` | Workflow and human/AI responsibility model |

## Governance and limitations

- AI-generated drafts are not product-approved content.
- Product claims must be checked against authoritative product documentation and a qualified subject matter expert.
- The agent must flag missing information rather than inventing details.
- AI evaluation is a screening aid, not a substitute for SME, instructional design, accessibility, or learner review.
- No content should be published without human approval.
- The sample evaluation results in this repository are illustrative and must not be represented as actual execution or learner results.

## Measures for a real deployment

A real implementation would establish a baseline and evaluate:
- Learner success on representative job tasks.
- Completeness and quality of support escalations.
- Repeat contacts for the same unresolved issue.
- Time to complete the target task, where appropriate.
- Support demand and issue resolution patterns.

Completion rates may indicate reach, but they are not sufficient evidence of capability or business impact.

## Project owner workflow

Use Git commits to preserve meaningful changes. Suggested commit messages:

- `docs: establish learning context and project specification`
- `feat: add first AI-assisted course and assessment drafts`
- `test: evaluate draft against instructional quality criteria`
- `fix: revise specification based on evaluation findings`
- `docs: record human review and decision`

For a real project, replace fictional examples only with information you are authorized to share. Do not publish confidential customer, employer, product, or learner information.

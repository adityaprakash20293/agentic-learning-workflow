# End-to-end workflow and governance

```mermaid
flowchart TD
    A[Evidence intake] --> B[Human verifies evidence]
    B --> C[Agent synthesizes needs]
    C --> D[Human confirms learning decision]
    D --> E[Agent drafts outline]
    E --> F[Agent drafts assessment]
    F --> G[Evaluation against rubric and test cases]
    G --> H{Checks pass?}
    H -- No --> I[Improve context or specification]
    I --> E
    H -- Yes --> J[SME and instructional designer review]
    J --> K{Human approval?}
    K -- No --> I
    K -- Yes --> L[Production and release]
    L --> M[Measure task behavior and support signals]
    M --> N[Revise, retain, or retire content]
```

## Human / agent responsibility split

| Activity | Agent contribution | Human responsibility |
|---|---|---|
| Evidence synthesis | Organize and summarize supplied evidence | Verify evidence and decide what it means |
| Needs analysis | Identify patterns and propose hypotheses | Confirm the performance gap and solution |
| Course outline | Draft structure and objective mapping | Approve scope, sequence, and design |
| Assessment | Draft items and rationales | Validate accuracy, fairness, and soundness |
| Evaluation | Run checklist-style review and flag issues | Interpret failures and approve corrections |
| Release | Prepare hand-off notes | Approve, publish, and own the result |
| Measurement | Help summarize supplied data | Select measures and make business decisions |

## Git operating model
- Keep context and specifications in version control.
- Use pull requests for changes to shared context.
- Require a named human reviewer for product facts and release-critical changes.
- Link each output to the context/specification version used.
- Keep a change log when a failed evaluation leads to a context or specification update.
- Never store confidential customer data, credentials, or restricted product documentation in a public repository.

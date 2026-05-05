# Paper Rewrite Revision Framework

Use this reference when constructing the revision plan for a NeurIPS/ICML/ICLR-style paper rewrite.

## Phase 1: Diagnosis

Capture:
- Central claim: what problem the paper solves and why the venue should care.
- Contribution shape: benchmark, method, dataset, analysis, system, or theory.
- Evidence map: which tables, figures, appendices, and experiments support each claim.
- Reader risk: what a skeptical reviewer may misunderstand or dismiss.

## Phase 2: Internal Review

Use this structure:

```markdown
### Summary
3–5 sentences on the current paper.

### Strengths
- What is already convincing.

### Weaknesses
- Framing risks.
- Novelty/motivation gaps.
- Evaluation/result-interpretation gaps.
- Evidence or citation gaps.

### Actionable Revision Plan
| Section | Revision | Purpose | Evidence / Appendix support |
|---|---|---|---|
```

## Phase 3: Revision Principles

- Strengthen framing without marketing language.
- Turn scattered results into explicit takeaways.
- Explain why different metrics or subtasks measure different capabilities.
- Use reviewer feedback as guidance, not as a target to exploit.
- Add appendix citations only for support, not for bulk transfer of appendix content.
- Preserve limitations and scope boundaries.

## Phase 4: PDF Verification Checklist

- Compiles without fatal errors.
- No undefined citations/references in the final log, or they are documented as pre-existing.
- Main-body page limit is satisfied.
- Figures/tables appear and are referenced correctly.
- Paragraph final lines are not frequently 2–3 words.
- Newly added claims have source support.

---
name: paper-rewrite
description: |
  Guide rigorous academic paper rewriting for NeurIPS/ICML/ICLR-style submissions, especially when the user asks to polish/rewrite a LaTeX paper, Overleaf project, main body, or manuscript using prior reviews. Trigger on phrases like "rewrite my paper", "polish the paper with reviewer feedback", "revise for NeurIPS/ICML/ICLR", "论文润色", "根据审稿意见重写". Do NOT use for casual abstract-only edits, rebuttal-only drafting, grammar-only proofreading of a short paragraph, or requests to game reviewers / optimize superficial scores.
---

# Paper Rewrite

## Inputs to collect

Collect only missing items before starting substantive work:

- Paper source: Overleaf link, local project path, zip, or specific `.tex` files.
- Target venue/style: NeurIPS, ICML, ICLR, or a similar ML/NLP conference.
- Target files and scope: main body only, full paper, abstract, appendix, or camera-ready cleanup.
- Existing reviewer feedback and author responses, if any. Ask explicitly: "Do you have prior reviews or rebuttal notes I should use?"
- Hard constraints: page limit, section-structure constraints, files allowed to edit, required PDF verification, and any claims the user wants preserved.

If the paper source is inaccessible, ask for the source archive or relevant files instead of guessing content.

## Procedure

1. Establish source access and compile path.
   Reason: rewriting a paper without compiling context often breaks references, figures, or page limits.

2. Inspect the paper before editing.
   Read the target `.tex`, main wrapper, abstract/introduction/method/experiment sections, appendix, bibliography, figure/table captions, and build instructions. Capture the paper's core claim, contributions, evaluation story, and evidence boundaries.

3. Diagnose the current draft.
   Produce a short diagnosis covering the top 3–5 issues, reviewer concerns that need explicit handling, and sections that need the heaviest revision. Keep this diagnosis concise so the user can redirect before large edits.

4. Run an internal conference-style review.
   Structure it as Summary, Strengths, Weaknesses, and Actionable Revision Plan. Use prior reviews when available, but distinguish reviewer concerns from your own diagnosis.

5. Build a revision plan before rewriting.
   Map each major concern to a concrete text-level action: framing, novelty, motivation, method clarity, metric explanation, result takeaway, limitation honesty, or appendix citation. Use `references/revision-framework.md` for the canonical plan shape.

6. Rewrite for clarity and evidence-backed strength.
   Improve academic tone, paragraph topic sentences, transitions, contribution specificity, and result interpretation. Use cautious language for empirical claims. Add appendix citations only when they directly support a statement.

7. Preserve scientific integrity.
   Do not invent experiments, numbers, citations, ablations, theorems, or claims. Avoid instructions that optimize for reviewer scores, hidden persuasion, or superficial laundering. If a desired claim lacks support, either weaken the wording or flag it for the user.

8. Preserve structure and LaTeX stability.
   Keep section structure, labels, figures, tables, commands, citation style, and bibliography style unless there is a concrete error. Edit only the target file unless compilation or references require a small related change; explain any extra-file edit.

9. Compile and verify the PDF.
   Check for fatal LaTeX errors, undefined citations/references, missing assets, page-limit compliance, broken cross-references, and obvious typesetting issues such as many 2–3 word final lines. Prefer natural prose compression over hard spacing hacks.

10. Iterate once if verification fails.
    First fix correctness issues, then page length, then typography. If the paper still exceeds constraints, report the trade-off rather than deleting important arguments silently.

## Output contract

Return:

- Revised source files or a patch summary with file paths.
- Compiled PDF when producing files is part of the task.
- A concise changelog.
- A reviewer-concern → revision-response table when prior reviews were provided.
- A PDF verification report: compile status, page count/limit, unresolved warnings, and content risks requiring human confirmation.

## Failure handling

- Inaccessible Overleaf/project: ask for a zip or local source path; do not fabricate a rewrite.
- Missing reviewer feedback: proceed with internal review, but ask whether the user has reviews before finalizing the plan.
- Unsupported user-requested claim: preserve accuracy by softening the claim or marking it as needing evidence.
- Page limit conflict: compress repetition and tighten transitions before removing evidence or core arguments.
- Compile failure from existing project state: separate pre-existing errors from errors introduced by the rewrite.

## Example

Input: "Rewrite my ICLR paper main body using these reviews. Keep the structure, stay under 8 pages, and verify the PDF."

Good output:
1. Ask for source access and whether the listed reviews are complete.
2. Diagnose the draft and produce an internal review.
3. Revise the main `.tex` without changing section structure.
4. Compile, fix page/LaTeX issues, then return changelog, reviewer-response table, and verification report.

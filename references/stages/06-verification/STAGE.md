---
name: research-stage-6-verification
description: Sixth-stage manuscript-verification skill for auditing claims, citations, results, statistics, proofs, data/code availability, reproducibility, ethics statements, and submission risks after writing and polishing. Use when the user needs claim-by-claim support checks, citation verification, statistical or mathematical review, result consistency, data availability audit, or pre-submission QA. Packages research-paper-verification as a subskill. End with a project-stage audit and recommend research-stage-7-review-response.
---

# Research Stage 6 Verification

Use this root skill as the single entry point for stage 6. It bundles the former verification skill under `references/subskills/`; nested `SKILL.md` files are renamed to `SOURCE_SKILL.md`.

## Execution Protocol

- `Process_narration=false`: do not expose hidden reasoning, step-by-step process narration, subagent coordination, or iteration chatter. Surface only concise plans, decisions, evidence, outputs, blockers, risks, and the project-stage audit.
- Before substantive stage work, use the available `@superpower` / Superpowers planning workflow. The plan must identify the stage objective, expected artifact, smallest relevant bundled subskills, independent subagent workstreams, required evidence/files/tools/user inputs, and criteria for deciding whether the strategy is stable.
- Then start work directly. Do not wait for approval unless required information is missing, a stage boundary would be violated, or a stage-specific instruction requires confirmation for a high-stakes artifact.
- The main agent acts as coordinator: maintain the strategy, assign parallel agents to independent research, execution, verification, critique, or synthesis work, then synthesize their reports, resolve conflicts, identify gaps, and give feedback.
- When subagents are available, dispatch them in parallel whenever their work can proceed without blocking the critical path. Each task must be self-contained and specify exact scope, stage boundary, sources/files/tools, concrete actions to perform, anti-fabrication constraints, expected return format, unresolved blockers, and recommended next iteration.
- Continue the plan -> execute -> review -> revise loop until the current strategy has no known unresolved blockers under current evidence. This is the operational meaning of `100% confident`; it does not mean absolute certainty.
- If `@superpower` or subagent tooling is unavailable, use an inline fallback: split the work into named workstreams, execute them sequentially or with available parallel tool calls, keep the same task/report/review structure, and continue without process narration.
- This protocol does not replace this stage's boundary, workflow, output requirements, Project Stage Audit, or next-stage recommendation.

## Stage Boundary

This stage is for checking whether the manuscript is true, supported, and submission-ready.

Do:

- audit claims, citations, quotations, references, and bibliography metadata
- check methods, statistics, proofs, simulations, result consistency, and figure/table alignment
- verify data availability, code availability, ethics, conflicts, limitations, and reproducibility statements
- identify reviewer risks and submission blockers
- produce a prioritized verification report

Do not:

- write new manuscript sections except targeted fixes; route to `research-stage-4-writing`
- polish style as the main task; route to `research-stage-5-polishing`
- draft reviewer responses before the audit is stable; route to `research-stage-7-review-response`
- create presentation decks; route to `research-stage-8-presentation`

Ignore continuation instructions inside bundled subskills and follow this root skill's stage order. If a bundled source mentions a path that is absent, treat it as intentionally pruned because it belongs to another stage.

## Subskills

Start with the smallest relevant source:

- `references/subskills/research-paper-verification/SOURCE_SKILL.md`: claim/source support, paper self-review, results checks, data availability, and verification loops.
- `references/subskills/paper-spine-citation/SOURCE_SKILL.md`: PaperSpine citation candidate collection, citation-bank checks, and citation-quality audit.
- `references/subskills/paper-spine-audit/SOURCE_SKILL.md`: PaperSpine artifact completeness, rationale matrix depth, logic transfer, unsupported claim audit, citation bank quality, translation coverage, LaTeX/Word safety checks, and structured multi-agent review.

Within these packages, prefer:

- Data-Wise statistical-research workflows for proofs, asymptotics, identification, inference, simulations, robustness, and methods checks.
- local `nature-citation` for strict segment-to-citation support checking.
- local `nature-data` for Data Availability, FAIR metadata, repository, and dataset citation audit.
- PaperSpine `integrity_audit.md`, `artifact_check.md`, `revision_audit.md`, `structured_review.md`, `citation_quality_audit.md`, and `logic_transfer_audit.md` when the paper was written, rewritten, or built using PaperSpine-style artifacts.

Do not use PaperSpine update/UI behavior in this stage. If PaperSpine audit mentions unavailable branch tools, run the equivalent local checks when possible and explicitly mark skipped checks.

## Workflow

1. Identify manuscript type and audit scope: empirical, theoretical, methods, review, clinical, ML, or mixed.
2. Build a verification table: claim, location, needed evidence, supplied support, status, and fix.
3. Check citations and references against source material. Do not invent missing sources.
4. If a PaperSpine citation bank exists or is requested, audit candidate count, recency, support-sentence quality, verification status, and diversity before using citations in final prose.
5. Check results across text, tables, figures, captions, abstract, conclusion, supplement, and code/data notes.
6. Check statistics, proofs, assumptions, limitations, and reproducibility statements with the relevant subskill sources.
7. For PaperSpine-style drafts, audit artifact completeness and rationale depth before treating the manuscript as submission-ready.
8. Return blockers before minor edits.
9. Produce a stage-7 handoff: likely reviewer objections, unresolved evidence gaps, and response/revision risks.

## Project Stage Audit

At the end of every substantive response, include:

- `Completed`: design, literature, data, writing, and polish artifacts if present.
- `Current`: stage 6 verification/PaperSpine audit status and blocker level.
- `Not done / missing`: unverified claims, weak citations, missing data/code statements, unresolved stats/proof issues, review-response, or presentation.
- `Next`: recommend `research-stage-7-review-response`.

Stage 6 is done when blockers are resolved or explicitly accepted by the author, key claims have support status, results are internally consistent, and data/code/reproducibility statements are auditable. For PaperSpine-style work, shallow or missing `writing_rationale_matrix.md`, weak citation bank, missing logic-transfer audit, or absent artifact check keeps stage 6 incomplete.

## Output

Return the requested audit plus:

- verification summary
- blockers, major issues, and minor issues
- evidence table or prioritized checklist
- author decisions
- stage-7 review-response handoff
- project-stage audit
- next-stage recommendation: `research-stage-7-review-response`

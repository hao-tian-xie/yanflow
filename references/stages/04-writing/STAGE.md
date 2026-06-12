---
name: research-stage-4-writing
description: Fourth-stage manuscript-writing skill for drafting, restructuring, and expanding paper sections from completed design, literature, and analysis evidence. Use when the user needs title, abstract, introduction, related work, methods, results, discussion, conclusion, full outline, Nature-style manuscript structure, citation placeholders, data-availability wording, or section-by-section drafting. Packages research-paper-writing as a subskill. End with a project-stage audit and recommend research-stage-5-polishing.
---

# Research Stage 4 Writing

Use this root skill as the single entry point for stage 4. It bundles the former paper-writing skill under `references/subskills/`; nested `SKILL.md` files are renamed to `SOURCE_SKILL.md`.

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

This stage is for turning evidence into manuscript prose and structure.

Do:

- draft or rebuild manuscript sections from supplied evidence
- create titles, abstracts, introductions, related work, methods, results, discussions, and conclusions
- turn stage-2 synthesis and stage-3 results into an argument
- prepare data availability, citation placeholders, figure captions, and section-level logic
- produce a coherent full-paper outline or manuscript draft

Do not:

- conduct a new literature review except for small citation gaps; route to `research-stage-2-literature`
- run new data analysis; route to `research-stage-3-data`
- perform final copy-edit/humanization; route to `research-stage-5-polishing`
- certify citations, statistics, or reproducibility; route to `research-stage-6-verification`
- answer reviewers or build slides

Ignore continuation instructions inside bundled subskills and follow this root skill's stage order. If a bundled source mentions a path that is absent, treat it as intentionally pruned because it belongs to another stage.

## Subskills

Start with the smallest relevant source:

- `references/subskills/research-paper-writing/SOURCE_SKILL.md`: manuscript drafting, section architecture, Nature-style writing, data availability drafts, and citation placeholders.
- `references/subskills/paper-spine-citation/SOURCE_SKILL.md`: PaperSpine `citation_support_bank.md` for Introduction, Related Work, Discussion, background, limitation, and application claims.
- `references/subskills/paper-spine-rewrite/SOURCE_SKILL.md`: PaperSpine deep rewrite from an existing draft using original logic maps, evidence banks, writing rationale matrices, rewrite matrices, and logic-transfer audits.
- `references/subskills/paper-spine-build/SOURCE_SKILL.md`: PaperSpine build-from-materials workflow for notes, figures, PDFs, reports, result summaries, partial drafts, and experiment descriptions.

Within these packages, prefer:

- strategist/composer material only for argument execution and section planning.
- local `nature-writing` for paper sections.
- local `nature-citation` only for drafting citation needs or candidate support, not final verification.
- local `nature-data` only for draft Data Availability language, not final reproducibility audit.
- PaperSpine `writing_rationale_matrix.md` whenever the task is a substantive rewrite or from-materials build; shallow "improve clarity" rows are a failure.

Do not use PaperSpine `paper-spine-ui`, `paper-spine-update`, `paper-spine-latex`, or `paper-spine-translate` behavior unless those branches are explicitly added later. If a selected PaperSpine source mentions unavailable branches, route to the closest existing workflow stage instead: LaTeX/Word safety belongs to stage 6 verification or existing document skills; translation belongs to a separate user request.

## Workflow

1. Identify manuscript type, target venue if known, audience, word limits, available evidence, and whether this is `rewrite_existing` or `build_from_materials`.
2. Build or update the paper argument before drafting sentences. If target-scene/SOTA research is missing for a PaperSpine-style task, route back to stage 2.
3. Build or update the citation support bank before writing literature-heavy Introduction, Related Work, or Discussion claims.
4. For an existing draft, create an original logic map and rewrite matrix before substantive rewriting. For materials-only work, create a source inventory, evidence bank, figure asset map, and claim register before drafting.
5. Create a section blueprint and writing rationale matrix before final prose.
6. Draft from evidence outward. Use placeholders for missing data, citations, line numbers, or author decisions.
7. Keep claims bounded and traceable to supplied materials.
8. Produce a stage-5 handoff: stable draft sections, unresolved author decisions, and text areas needing polish.

## Project Stage Audit

At the end of every substantive response, include:

- `Completed`: design, literature, and data/analysis artifacts if present.
- `Current`: stage 4 writing/PaperSpine rewrite-build status by section or artifact.
- `Not done / missing`: missing sections, unsupported claims, absent figures/citations, polish pass, verification report, review-response, or presentation.
- `Next`: recommend `research-stage-5-polishing`.

Stage 4 is done when a stable manuscript draft or requested sections exist with explicit evidence links, placeholders marked, and no major argument holes hidden in prose. For PaperSpine-style work, `section_blueprints.md` and `writing_rationale_matrix.md` must exist or be represented in the response before final drafting is treated as stable.

## Output

Return the requested draft or structure plus:

- assumptions and missing inputs
- claim/evidence notes
- unresolved placeholders
- stage-5 polish handoff
- project-stage audit
- next-stage recommendation: `research-stage-5-polishing`

---
name: research-stage-2-literature
description: Second-stage literature skill for searching, screening, reading, extracting, citation-chaining, and synthesizing scholarly literature after a research design exists. Use when the user needs literature search strategy, paper discovery, full-paper reading, evidence matrices, thematic synthesis, gap validation, related-work notes, or reproducible review records. Packages research-literature-review and local Nature search/reader support as subskills. End with a project-stage audit and recommend research-stage-3-data.
---

# Research Stage 2 Literature

Use this root skill as the single entry point for stage 2. It bundles the former literature skill under `references/subskills/`; nested `SKILL.md` files are renamed to `SOURCE_SKILL.md`.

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

This stage is for building the evidence base.

Do:

- turn stage-1 questions into search strings, databases, and screening criteria
- search, deduplicate, screen, and rank papers
- read papers with source anchors, figure/table awareness, and extraction notes
- build evidence matrices, concept maps, citation chains, and gap validation
- draft literature memos, review outlines, and related-work synthesis notes

Do not:

- choose a new research direction unless the evidence invalidates stage 1; route back to `research-stage-1-design`
- run primary data analysis; route to `research-stage-3-data`
- write a full manuscript section beyond literature notes; route to `research-stage-4-writing`
- polish style, verify final claims, answer reviewers, or build slides

Ignore continuation instructions inside bundled subskills and follow this root skill's stage order. If a bundled source mentions a path that is absent, treat it as intentionally pruned because it belongs to another stage.

## Subskills

Start with the smallest relevant source:

- `references/subskills/research-literature-review/SOURCE_SKILL.md`: systematic search, screening, citation traversal, open-access discovery, paper reading, relevance scoring, and synthesis.
- `references/subskills/paper-spine-research/SOURCE_SKILL.md`: PaperSpine target-scene research, local reference indexing, strong exemplar learning, SOTA gap mapping, style profile, and research-grounded motivation options.

Within these packages, prefer:

- local `nature-academic-search` support for multi-source search, citation metadata, MeSH/search strategy, and reference formats.
- local `nature-reader` support for full-paper bilingual reading artifacts, figure/table-aware extraction, and source-grounded notes.
- PaperSpine `research_dossier.md`, `exemplar_learning_dossier.md`, `style_profile.md`, `sota_gap_map.md`, and `motivation_options_after_research.md` when the literature task is tied to a target journal, conference, report/review, or competition paper.

Do not use citation-insertion, manuscript-writing, presentation, or reviewer-response material from bundled sources in this stage except to flag a future handoff. Do not let PaperSpine's own orchestrator override `research-workflow`; use only the selected branch source files bundled in this stage.

## Workflow

1. Restate the stage-1 research question, constructs, and evidence needs. If missing, create a minimal provisional version and mark stage 1 incomplete.
2. Define search scope: databases, query concepts, time range, inclusion/exclusion criteria, paper types, and must-have metadata.
3. Search and screen in batches. Keep reasons for inclusion/exclusion.
4. Extract paper cards: question, method, data, findings, limitations, citations, and relevance to the user's claim.
5. For PaperSpine-style writing preparation, split work into scene analysis, exemplar learning, and SOTA mapping; merge them into motivation options without writing the manuscript yet.
6. Synthesize by theme, not paper-by-paper, unless the user explicitly asks for annotated bibliography.
7. Produce a handoff to stage 3 or stage 4: data needs, measurable variables, datasets, experiments, writing motivation, target-scene norms, or a note that no primary data stage is required.

## Project Stage Audit

At the end of every substantive response, include:

- `Completed`: stage 1 artifacts if present and any completed search/screening/extraction work.
- `Current`: stage 2 literature/PaperSpine research status, coverage gaps, and confidence.
- `Not done / missing`: missing search runs, unread key papers, absent evidence matrix, data/analysis artifacts, draft, polish, verification, review-response, or presentation.
- `Next`: recommend `research-stage-3-data`.

Stage 2 is done only when the project has a defensible search trail, selected core papers, extraction notes, evidence matrix, and synthesis/gap statement.

## Output

Return the user's requested literature product plus:

- search strategy or source trail
- inclusion/exclusion logic
- evidence synthesis
- gaps and uncertainties
- stage-3 data/analysis handoff
- project-stage audit
- next-stage recommendation: `research-stage-3-data`

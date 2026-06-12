---
name: research-stage-3-data
description: Third-stage research data skill for data acquisition planning, cleaning, exploratory analysis, statistical or ML analysis, modeling, robustness checks, result interpretation, and publication-grade figures after literature groundwork. Use when the user needs data workflows, notebooks, analysis plans, figures, tables, EDA, validation, or analysis reports without requiring external API setup. Packages research-data-analyse and local Nature figure support as subskills. End with a project-stage audit and recommend research-stage-4-writing.
---

# Research Stage 3 Data

Use this root skill as the single entry point for stage 3. It bundles the former data-analysis skill under `references/subskills/`; nested `SKILL.md` files are renamed to `SOURCE_SKILL.md`.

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

This stage is for producing the project's empirical or computational evidence.

Do:

- design data acquisition and cleaning workflows
- inspect, clean, join, document, and version data
- run exploratory analysis, statistical tests, modeling, validation, and robustness checks
- interpret results against stage-1 questions and stage-2 evidence
- create publication-ready figures, tables, captions, and analysis reports

Do not:

- invent a research question without stage-1 grounding
- replace a systematic literature review; route gaps to `research-stage-2-literature`
- draft manuscript prose beyond result notes and figure captions; route to `research-stage-4-writing`
- polish style, verify final manuscript claims, answer reviewers, or build slides

Ignore continuation instructions inside bundled subskills and follow this root skill's stage order. If a bundled source mentions a path that is absent, treat it as intentionally pruned because it belongs to another stage.

## Subskill

Start with `references/subskills/research-data-analyse/SOURCE_SKILL.md`, then read its referenced files only as needed.

Within that package, prefer:

- data-science-team workflows for cleaning, EDA, modeling, validation, and report generation
- local `nature-figure` support for manuscript figures, multi-panel plots, export formats, visual QA, and figure-risk checks

If the task is figure generation and the backend is not clear, follow the local Nature figure gate: ask "Python or R?" and stop before plotting.

## Workflow

1. Confirm the analysis question, data sources, expected variables, and target outputs.
2. Inventory raw data, permissions, missingness, provenance, and reproducibility constraints.
3. Produce or update a cleaning and analysis plan before running high-impact analyses.
4. Run EDA and model/statistical work with explicit assumptions.
5. Check robustness, leakage, confounding, measurement validity, and figure-to-claim alignment.
6. Produce a stage-4 handoff: result claims, figure/table list, limitations, methods facts, and unresolved analysis risks.

## Project Stage Audit

At the end of every substantive response, include:

- `Completed`: design and literature artifacts if present, plus completed data/analysis outputs.
- `Current`: stage 3 data, analysis, and figure status.
- `Not done / missing`: absent cleaned data, missing robustness checks, unmade figures, manuscript draft, polish, verification, review-response, or presentation.
- `Next`: recommend `research-stage-4-writing`.

Stage 3 is done when cleaned data, analysis scripts or reproducible notes, main results, figures/tables, limitations, and an analysis report exist. If the project is theory/review-only, mark stage 3 as `not applicable` with a reason.

## Output

Return the requested analysis artifact plus:

- data/provenance notes
- methods and assumptions
- results and uncertainty
- figures/tables or figure plan
- reproducibility and risk notes
- stage-4 writing handoff
- project-stage audit
- next-stage recommendation: `research-stage-4-writing`

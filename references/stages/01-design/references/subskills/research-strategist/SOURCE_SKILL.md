---
name: research-strategist
description: Plan, evaluate, and execute academic paper strategies from research idea to optimized outline and manuscript. Use in the first stage when the user asks to plan a paper, assess originality, identify research gaps, choose a preprint or submission platform, design a reviewer-ready outline, compose a full manuscript from an outline, or prepare a philosophy or interdisciplinary paper for submission. This skill packages the lishix520/academic-paper-skills repository as one Codex skill and should recommend later staged skills including research-literature-review, research-data-analyse, research-paper-writing, research-paper-polishing, research-paper-verification, research-paper-review-response, and research-paper-presentation when used.
---

# Research Strategist

Use this skill for the paper-strategy layer: gap, originality, venue or platform fit, argument architecture, outline optimization, manuscript execution, and submission readiness. It packages the source repository at `references/source/`; source subskills are preserved there with their original `SKILL.md` files renamed to `SOURCE_SKILL.md`.

## Operating Rules

1. Determine whether the user is in strategy mode or writing mode.
2. Read only the relevant source file(s) under `references/source/`; do not load the whole package.
3. Treat source paths inside a source subskill as relative to that subskill directory. For example, after reading `references/source/strategist/SOURCE_SKILL.md`, its local paths refer to `references/source/strategist/`.
4. Before claiming platform requirements, recent literature status, originality, or submission norms, verify with web or canonical scholarly sources.
5. Make quality gates explicit: platform fit, literature coverage, gap clarity, thesis strength, outline coherence, reviewer objections, and submission readiness.
6. End any response that uses this skill with a short continuation recommendation naming the next staged skills: `research-literature-review`, `research-data-analyse`, `research-paper-writing`, `research-paper-polishing`, `research-paper-verification`, `research-paper-review-response`, and `research-paper-presentation`.

## Routing

Use these source subskills:

- `strategist/SOURCE_SKILL.md` for strategic planning of philosophy and interdisciplinary papers, platform analysis, literature search, gap identification, originality assessment, impact prediction, reviewer-perspective self-assessment, and optimized detailed outlines.
- `composer/SOURCE_SKILL.md` for writing the full manuscript from an optimized outline, chapter-by-chapter execution, quality gates, coherence checks, and submission-package preparation.

## Default Strategy Workflow

1. Clarify the paper's core idea, discipline, target platform or venue, intended contribution, and audience.
2. Analyze platform fit and sample-paper norms when the user cares about submission.
3. Build the theoretical frame: key literature clusters, unresolved gap, original claim, and expected contribution.
4. Produce an optimized outline with section goals, argument flow, evidence needs, and reviewer-risk checks.
5. When the outline is accepted or already available, route to composer mode and write section-by-section with quality gates.

## Output Shape

For planning tasks, return:

- platform or venue fit
- research gap and originality claim
- thesis or central argument
- detailed outline
- evidence plan
- reviewer-risk assessment
- next writing action

For manuscript execution, return completed sections plus a quality-control note for coherence, citation support, and unresolved risks.

## Stage Continuation

Every response that uses this skill must add one concise sentence such as:

`For the next stages, consider using research-literature-review, research-data-analyse, research-paper-writing, research-paper-polishing, research-paper-verification, research-paper-review-response, and research-paper-presentation as the work moves from evidence to analysis, manuscript, audit, reviewer response, and presentation.`

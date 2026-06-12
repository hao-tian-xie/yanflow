---
name: research-stage-5-polishing
description: Fifth-stage manuscript-polishing skill for copy-editing, de-AI style reduction, academic humanization, Nature-style polish, introduction strengthening, and line-level refinement after a stable draft exists. Use when the user needs publication-ready prose, controlled human-style polishing, anti-AI writing cleanup, copy-edit reports, line editing, or introduction revision without changing evidence or claims. Packages research-paper-polishing as a subskill. End with a project-stage audit and recommend research-stage-6-verification.
---

# Research Stage 5 Polishing

Use this root skill as the single entry point for stage 5. It bundles the former polishing skill under `references/subskills/`; nested `SKILL.md` files are renamed to `SOURCE_SKILL.md`.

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

This stage is for improving a stable manuscript's language, flow, and reader experience.

Do:

- copy-edit, line-edit, and restructure paragraphs without changing the scientific record
- reduce AI-like prose while preserving facts, numbers, formulas, citations, labels, and terminology
- apply controlled academic humanization and Nature-style polishing
- improve introductions and section openings when the evidence is already known
- provide edit logs, risk flags, and author-decision points

Do not:

- reposition the core contribution without explicit user approval
- invent or alter data-source statements, statistical significance, citations, experiments, methods, or results
- conduct new literature search, data analysis, verification, reviewer response, or slide generation
- treat a rough idea as polish-ready; route back to earlier stages

The user-supplied principles `copy-edit-master` and `introduction-writer` are part of this stage through the bundled polishing subskill. Use their structure-editor, line-editor, quality-reviewer, intro-strategist, intro-drafter, intro-reviewer, and intro-reviser ideas as workflow patterns, not as claims that external agents actually ran unless you run equivalent checks.

Ignore continuation instructions inside bundled subskills and follow this root skill's stage order. If a bundled source mentions a path that is absent, treat it as intentionally pruned because it belongs to another stage.

## Subskill

Start with `references/subskills/research-paper-polishing/SOURCE_SKILL.md`, then read its referenced files only as needed.

Within that package, prefer:

- `skill-deslop` and `humanizer_academic` for de-slopping and academic naturalness
- local `anti-ai-writing-style` and `paper-polish-human` for controlled de-AI/human-style passes
- local `nature-polishing` and `nature-writing` only for polishing or introduction restructuring, not for new manuscript drafting
- `copy-edit-master-principles.md` for structure/line/quality-review workflow
- `introduction-writer-principles.md` for four-role introduction revision logic

## Workflow

1. Confirm the text is stable enough for polishing. If not, route back to `research-stage-4-writing`.
2. Classify the edit depth: structure edit, line edit, humanization, de-AI audit, introduction revision, or final copy-edit.
3. Preserve all scientific content unless the user explicitly asks for substantive revision.
4. Mark unsafe edits instead of making them silently: contribution repositioning, data-source statements, and statistical significance.
5. Return polished text and a concise change/risk log.
6. Produce a stage-6 handoff: claims, citations, data statements, figures, and statistical assertions that require verification.

## Project Stage Audit

At the end of every substantive response, include:

- `Completed`: earlier stage artifacts and polished sections if present.
- `Current`: stage 5 polish status and remaining language/structure risks.
- `Not done / missing`: unpolished sections, unsupported claims needing verification, absent citation/data audit, review-response, or presentation.
- `Next`: recommend `research-stage-6-verification`.

Stage 5 is done when the manuscript has passed structure/line/style polish, de-AI cleanup if requested, and risky scientific edits are logged rather than hidden.

## Output

Return the requested polished text plus:

- edit scope
- preservation notes
- unsafe-change warnings
- remaining author decisions
- stage-6 verification handoff
- project-stage audit
- next-stage recommendation: `research-stage-6-verification`

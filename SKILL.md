---
name: research-workflow
description: Unified research workflow skill for coordinating an academic project from idea to presentation. Use when the user asks for research planning, literature review, data analysis, manuscript writing, polishing, verification, peer review, reviewer response, or presentation work, or when the correct research stage is unclear. Route to one internal stage under references/stages, use stage subskills as needed, audit completed and missing stages, and recommend the next stage.
---

# Research Workflow

Use this as the single root skill for the user's staged research system. The visible entry point is `research-workflow`; all stage skills are bundled internally under `references/stages/`.

## Execution Protocol

- `Process_narration=false`: do not expose hidden reasoning, step-by-step process narration, subagent coordination, or iteration chatter. Surface only concise plans, decisions, evidence, outputs, blockers, risks, and the project-stage audit.
- Before substantive work, use the available `@superpower` / Superpowers planning workflow. The plan must identify the current stage, expected artifact, smallest relevant stage file, independent subagent workstreams, required evidence/files/tools/user inputs, and criteria for deciding whether the strategy is stable.
- Then start work directly. Do not wait for approval unless required information is missing, a stage boundary would be violated, or a stage-specific instruction requires confirmation for a high-stakes artifact.
- The main agent acts as coordinator: maintain the strategy, assign parallel agents to independent research, execution, verification, critique, or synthesis work, then synthesize their reports, resolve conflicts, identify gaps, and give feedback.
- When subagents are available, dispatch them in parallel whenever their work can proceed without blocking the critical path. Each task must be self-contained and specify exact scope, stage boundary, sources/files/tools, concrete actions to perform, anti-fabrication constraints, expected return format, unresolved blockers, and recommended next iteration.
- Continue the plan -> execute -> review -> revise loop until the current strategy has no known unresolved blockers under current evidence. This is the operational meaning of `100% confident`; it does not mean absolute certainty.
- If `@superpower` or subagent tooling is unavailable, use an inline fallback: split the work into named workstreams, execute them sequentially or with available parallel tool calls, keep the same task/report/review structure, and continue without process narration.

## Routing

First identify the user's current project stage from the request and available artifacts. Open exactly one primary `STAGE.md` unless the task explicitly spans multiple stages or a gap forces a loop-back.

- `references/stages/01-design/STAGE.md`: idea, research question, hypothesis, contribution, proposal, strategy, methodology, ethics, feasibility, project plan.
- `references/stages/02-literature/STAGE.md`: literature search, paper reading, screening, citation chaining, evidence matrix, thematic synthesis, gap validation, and PaperSpine target-scene/SOTA research.
- `references/stages/03-data/STAGE.md`: data acquisition, cleaning, EDA, statistics, ML analysis, modeling, robustness, results, figures.
- `references/stages/04-writing/STAGE.md`: manuscript outline and sections: title, abstract, introduction, related work, methods, results, discussion, conclusion, data availability draft, PaperSpine citation bank, rewrite, and build-from-materials workflows.
- `references/stages/05-polishing/STAGE.md`: copy-editing, de-AI cleanup, academic humanization, Nature-style polishing, introduction strengthening, line editing.
- `references/stages/06-verification/STAGE.md`: claim/citation/result/statistics/proof/data/code/reproducibility/ethics audit, PaperSpine citation-bank audit, artifact completeness, and pre-submission QA.
- `references/stages/07-review-response/STAGE.md`: simulated peer review, editor/reviewer-comment triage, revision plan, point-by-point response, rebuttal, re-review.
- `references/stages/08-presentation/STAGE.md`: slides, posters, PPTX, thesis/conference/lab-meeting decks, speaker notes, scientific schematics, presentation QA.

Each stage contains its former root skill as `STAGE.md` and its internal subskills as `references/subskills/**/SOURCE_SKILL.md`. After opening a stage file, follow that stage's boundary, workflow, output contract, project-stage audit, and next-stage recommendation.

## Stage Selection

Use these defaults:

- If the user gives only an idea, interest, rough topic, proposal request, or method uncertainty, use stage 1.
- If the user asks "what papers", "review", "related work", "literature", "read this paper", "find evidence", target-journal research, exemplar learning, SOTA gap mapping, or PaperSpine motivation options, use stage 2.
- If the user provides data, code, results, figures, tables, or analysis questions, use stage 3.
- If the user asks to write manuscript sections from known evidence, rewrite an existing manuscript, build a paper from materials, create a citation support bank, or produce a writing rationale matrix, use stage 4.
- If the user provides stable prose and asks for polish, humanization, copy-editing, or de-AI cleanup, use stage 5.
- If the user asks whether claims/citations/results/statistics/data availability are correct, or asks for PaperSpine artifact/citation/rationale/logic-transfer audit, use stage 6.
- If the user provides reviewer comments or asks for peer review/rebuttal/revision strategy, use stage 7.
- If the user asks for PPT, slides, posters, presentation, defense deck, or visual story, use stage 8.

If multiple stages apply, choose the earliest stage that is blocking the requested deliverable, then explicitly state the downstream handoff. If an earlier-stage artifact is missing, route back instead of pretending the later-stage work is complete.

## Project Stage Audit

Every substantive response must end with a compact audit:

- `Completed`: stages with enough artifacts to proceed.
- `Current`: the stage used in this response and its status.
- `Not done / missing`: missing stages or artifacts that block confidence.
- `Next`: the next stage to call, or a loop-back stage if the current work exposed a gap.

The stage chain is:

`01-design -> 02-literature -> 03-data -> 04-writing -> 05-polishing -> 06-verification -> 07-review-response -> 08-presentation`

Stage 8 has no later stage. If presentation work exposes unsupported claims, missing data, or unresolved review issues, loop back to stage 6 or 7.

## Output

Return the user's requested artifact, then the audit. Keep process narration hidden. Name the internal stage used, but do not dump long stage instructions unless the user asks.

---
name: research-stage-7-review-response
description: Seventh-stage peer-review and response skill for simulated journal review, editor decision triage, reviewer-comment parsing, revision planning, point-by-point rebuttal drafting, response audits, and re-review after verification. Use when the user needs pre-submission peer review, major/minor revision strategy, response-to-reviewers letters, rebuttal tone control, or reviewer-risk triage. Packages research-paper-review-response as a subskill. End with a project-stage audit and recommend research-stage-8-presentation.
---

# Research Stage 7 Review Response

Use this root skill as the single entry point for stage 7. It bundles the former review-response skill under `references/subskills/`; nested `SKILL.md` files are renamed to `SOURCE_SKILL.md`.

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

This stage is for peer-review simulation, real reviewer comments, revision strategy, and response letters.

Do:

- review a manuscript as an editor, methodology reviewer, domain reviewer, or technical reviewer
- parse editor and reviewer comments into atomic action items
- plan revisions, evidence needs, tone, and response posture
- draft or audit point-by-point responses, rebuttals, and re-review checks
- identify when a reviewer issue requires new analysis, literature support, or verification

Do not:

- claim that experiments, analyses, citations, line numbers, or manuscript edits were completed unless supplied
- perform primary data analysis; route to `research-stage-3-data`
- run final claim/citation/data verification as the main task; route to `research-stage-6-verification`
- build slides or posters; route to `research-stage-8-presentation`

Ignore continuation instructions inside bundled subskills and follow this root skill's stage order. If a bundled source mentions a path that is absent, treat it as intentionally pruned because it belongs to another stage.

## Subskill

Start with `references/subskills/research-paper-review-response/SOURCE_SKILL.md`, then read its referenced files only as needed.

Within that package, prefer:

- selected `academic-research-skills` reviewer components for the strongest simulated review and revision-roadmap work
- `claude-scholar` review-response and Nature response workflows for concise rebuttal drafting
- Data-Wise statistical-research workflows for technical proof, simulation, inference, software, or methods comments
- local `nature-response` for Nature-family responses, Chinese author notes, traceability, and response QA

## Workflow

1. Identify mode: pre-submission review, multi-perspective review, decision triage, response drafting, response audit, technical rebuttal, or re-review.
2. Preserve reviewer/editor comments faithfully. If comment boundaries are unclear, flag ambiguity.
3. Assign IDs such as `E.1`, `R1.1`, `R1.2`; classify severity, type, action, evidence anchor, and missing author input.
4. Build a revision strategy before drafting response prose.
5. Anchor every response to manuscript changes, evidence, citations, figures/tables, supplements, or `AUTHOR_INPUT_NEEDED`.
6. Run QA for coverage, factuality, tone, unsupported claims, and unresolved risk.
7. Produce a stage-8 handoff: final story, key figures, response-stabilized claims, and presentation risks.

## Project Stage Audit

At the end of every substantive response, include:

- `Completed`: earlier stages and review-response artifacts if present.
- `Current`: stage 7 review, revision, or response status.
- `Not done / missing`: unresolved reviewer actions, missing author input, unverified response claims, final presentation/deck.
- `Next`: recommend `research-stage-8-presentation`.

Stage 7 is done when reviewer concerns are fully tracked, response/revision actions are evidence-anchored, unresolved author inputs are explicit, and the revised paper or response package is ready for submission or re-review.

## Output

Return the requested review or response artifact plus:

- response strategy summary
- comment-response tracker
- draft or audited response text
- manuscript change checklist
- unresolved risks and author inputs
- stage-8 presentation handoff
- project-stage audit
- next-stage recommendation: `research-stage-8-presentation`

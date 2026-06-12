---
name: research-stage-1-design
description: First-stage research design skill for turning interests, problems, or rough notes into a research idea, proposal, strategy, contribution claim, methodology, ethics/risk plan, and evidence plan. Use when the project lacks a clear research question, hypothesis, venue fit, feasible method, contribution architecture, or project plan. Packages research-idea-gen, research-proposal, research-strategist, and research-designer as subskills. End with a project-stage audit and recommend research-stage-2-literature.
---

# Research Stage 1 Design

Use this root skill as the single entry point for stage 1. It bundles the former first-stage skills as subskills under `references/subskills/`; their `SKILL.md` files have been renamed to `SOURCE_SKILL.md` so they are source material, not independent triggers.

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

This stage is for deciding what the project is and how it can be studied.

Do:

- generate and compare research ideas
- define research questions, hypotheses, contributions, and falsification criteria
- design methods, variables, validity controls, ethics/risk checks, and feasibility plans
- draft proposals, doctoral/project plans, research contracts, and strategy outlines
- identify what evidence, literature, data, and writing artifacts are needed next

Do not:

- run a full literature review; hand off to `research-stage-2-literature`
- clean or analyze data; hand off to `research-stage-3-data`
- draft the full manuscript; hand off to `research-stage-4-writing`
- polish, verify, respond to reviewers, or build slides

Ignore continuation instructions inside bundled subskills and follow this root skill's stage order. If a bundled source mentions a path that is absent, treat it as intentionally pruned because it belongs to another stage.

## Subskills

Read only the needed source files:

- `references/subskills/research-idea-gen/SOURCE_SKILL.md`: brainstorming, topic selection, gap discovery, hypotheses, research contracts.
- `references/subskills/research-proposal/SOURCE_SKILL.md`: PhD/project proposals, structured research plans, proposal templates, and survey-director planning.
- `references/subskills/research-strategist/SOURCE_SKILL.md`: contribution strategy, originality, venue/platform fit, and argument architecture. Full composition belongs to stage 4.
- `references/subskills/research-designer/SOURCE_SKILL.md`: methodology choice, validity, ethics, grant framing, hypothesis testing, qualitative/quantitative design, critical analysis, and systematic-review protocol design.

## Workflow

1. Classify the user's input: idea search, proposal, paper strategy, method design, ethics/risk, or project orchestration.
2. Open the smallest relevant subskill source and any directly referenced file needed for the request.
3. Produce a stage-1 artifact: research contract, proposal outline, method plan, strategy memo, or decision matrix.
4. Make assumptions, unknowns, and author decisions explicit.
5. Define the stage-2 handoff: search questions, seed papers, inclusion/exclusion rules, key constructs, and evidence matrix columns.

## Project Stage Audit

At the end of every substantive response, include a compact audit:

- `Completed`: stages with enough artifacts to proceed.
- `Current`: stage 1 design status and remaining design decisions.
- `Not done / missing`: later stages lacking artifacts, such as literature matrix, cleaned data, draft, polish pass, verification report, reviewer-response plan, or presentation.
- `Next`: recommend `research-stage-2-literature`.

Stage 1 is done only when the project has a clear question, contribution, method, feasibility/risk notes, and a literature/data evidence plan.

## Output

For most tasks, return:

- research question or thesis
- contribution claim
- method and evidence plan
- feasibility and risk notes
- immediate next actions
- project-stage audit
- next-stage recommendation: `research-stage-2-literature`

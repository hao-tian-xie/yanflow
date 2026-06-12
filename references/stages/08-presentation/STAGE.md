---
name: research-stage-8-presentation
description: Eighth-stage research presentation skill for turning a verified or revised paper into academic slides, posters, PPTX decks, conference talks, thesis-defense decks, lab-meeting decks, speaker notes, visual abstracts, and presentation QA. Use after writing, verification, or review-response when the user needs paper-to-slide conversion, scientific schematics, posters, PPTX creation/editing/export, or figure-heavy research storytelling. Packages research-paper-presentation as a subskill. End with a project-stage audit and mark the workflow complete or route back to verification/review if gaps appear.
---

# Research Stage 8 Presentation

Use this root skill as the single entry point for stage 8. It bundles the former presentation skill under `references/subskills/`; nested `SKILL.md` files are renamed to `SOURCE_SKILL.md`.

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

This stage is for communicating a stable research output visually and orally.

Do:

- turn verified or revised papers into conference slides, seminar decks, thesis defenses, posters, and PPTX files
- create slide outlines, action titles, speaker notes, figure plans, and appendix structure
- build or edit PPTX/poster artifacts using bundled presentation workflows
- create scientific schematics, visual abstracts, and paper-to-slide decks
- run presentation QA for readability, citations, figure legibility, timing, export, and overflow

Do not:

- use slides to silently repair unsupported manuscript claims
- replace manuscript verification or reviewer response; route back to `research-stage-6-verification` or `research-stage-7-review-response` when gaps appear
- invent figures, results, citations, or line numbers
- perform unrelated office-document work unless it directly supports the presentation artifact

Ignore continuation instructions inside bundled subskills and follow this root skill's stage order. If a bundled source mentions a path that is absent, treat it as intentionally pruned because it belongs to another stage.

## Subskill

Start with `references/subskills/research-paper-presentation/SOURCE_SKILL.md`, then read its referenced files only as needed.

Within that package, prefer:

- academic-pptx workflows for argument structure, action titles, and slide patterns
- scientific-agent-skills for scientific slides, schematics, and posters
- claude-office-skills for PPTX creation, editing, export, thumbnails, and visual QA
- luwill paper-slide-deck for paper-to-slide conversion
- local `nature-paper2ppt` for Nature-style Chinese journal-club, group-meeting, or thesis-seminar decks

## Workflow

1. Identify presentation type, audience, venue, time limit, output format, template constraints, and available assets.
2. Extract the paper story: problem, gap, method, evidence, limitations, and central takeaway.
3. Plan a slide/poster structure with action titles and one main visual per evidence slide.
4. Ask for outline confirmation for long or high-stakes decks unless the user asked for direct execution.
5. Build or edit the artifact with the relevant PPTX/poster workflow.
6. Run QA: readability, citation presence, figure legibility, layout overflow, timing, export, and missing-source risks.

## Project Stage Audit

At the end of every substantive response, include:

- `Completed`: earlier research stages and presentation artifacts if present.
- `Current`: stage 8 deck/poster/presentation status.
- `Not done / missing`: missing slides, speaker notes, figures, citations, export, or any earlier-stage gap exposed by presentation work.
- `Next`: if complete, say there is no later stage in this staged skill chain. If gaps appear, recommend the correct loop-back skill, usually `research-stage-6-verification` or `research-stage-7-review-response`.

Stage 8 is done when the presentation artifact is created or planned, source claims are traceable, visual QA is complete, and remaining presentation risks are explicit.

## Output

Return the requested presentation artifact or plan plus:

- slide/poster table or file path when an artifact is created
- main visuals and citations
- speaker-note or timing notes
- QA checks and unresolved risks
- project-stage audit
- completion or loop-back recommendation

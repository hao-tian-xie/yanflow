---
name: research-paper-review-response
description: Review manuscripts like a peer reviewer and draft response-to-reviewers packages after verification or revision. Use as the seventh-stage continuation after research-idea-gen, research-proposal, research-strategist, research-designer, research-literature-review, research-data-analyse, research-paper-writing, research-paper-polishing, or research-paper-verification when the user needs simulated peer review, reviewer-risk triage, editor decision analysis, major/minor revision strategy, point-by-point response letters, rebuttal drafting, appeal-like triage, proof review, methods-response support, or revision checklists. This skill packages claude-scholar, Data-Wise/claude-plugins, and Imbad0202/academic-research-skills as one Codex skill and should recommend research-paper-presentation as the next stage when used.
---

# Research Paper Review Response

## Overview

Use this skill for the peer-review stage: simulate reviewer critique before submission, analyze editor and reviewer comments after a decision, plan revisions, and draft point-by-point responses or rebuttals. It packages `Galaxy-Dawn/claude-scholar`, `Data-Wise/claude-plugins`, and the strongest review components from `Imbad0202/academic-research-skills` while exposing only this one root Codex skill.

## Source Map

Source files are under `references/source/`:

- `claude-scholar/skills/review-response/SOURCE_SKILL.md`: general rebuttal workflow, comment classification, response strategy, tone management, and evidence anchors.
- `claude-scholar/skills/nature-response/SOURCE_SKILL.md`: Nature-family or editor-facing response packages with reviewer IDs, action mapping, traceability, QA, and Chinese author-note alignment.
- `claude-scholar/skills/paper-self-review/SOURCE_SKILL.md`: pre-submission reviewer-perspective self-review, claim audit, and final verdict.
- `claude-scholar/skills/citation-verification/SOURCE_SKILL.md`, `results-analysis/SOURCE_SKILL.md`, `results-report/SOURCE_SKILL.md`, and `nature-data/SOURCE_SKILL.md`: evidence checks needed before replying to reviewer concerns.
- `claude-scholar/agents/rebuttal-writer.md` and `commands/rebuttal.md`: upstream rebuttal-writing patterns.
- `data-wise-claude-plugins/statistical-research/commands/manuscript/reviewer.md`: statistical manuscript response-to-reviewers command workflow.
- `data-wise-claude-plugins/statistical-research/commands/manuscript/proof.md`: proof review workflow for mathematical comments.
- `data-wise-claude-plugins/statistical-research/skills/writing/publication-strategist/SOURCE_SKILL.md`: revision strategy, reviewer-response structure, venue and publication positioning.
- `data-wise-claude-plugins/statistical-research/skills/mathematical/**/SOURCE_SKILL.md`, `implementation/**/SOURCE_SKILL.md`, and `writing/**/SOURCE_SKILL.md`: proof, asymptotic, identification, simulation, inference, software QA, methods, and communication support for technical reviewer concerns.
- `academic-research-skills/academic-paper-reviewer/SOURCE_SKILL.md`: multi-perspective journal-style review with EIC, methodology reviewer, domain reviewer, cross-disciplinary reviewer, Devil's Advocate, editorial decision, revision roadmap, re-review, and calibration modes.
- `academic-research-skills/academic-paper/agents/peer_reviewer_agent.md`: five-dimension simulated peer review inside a paper-writing pipeline.
- `academic-research-skills/academic-paper/agents/revision_coach_agent.md`: parse unstructured reviewer comments into a structured revision roadmap.
- `academic-research-skills/academic-paper/SOURCE_SKILL.md`: revision mode and reviewer-comment handling when the user needs the response plan tied to actual manuscript rewriting.
- `academic-research-skills/academic-pipeline/SOURCE_SKILL.md`: full workflow orchestration for integrity check -> review -> revise -> re-review -> final integrity check.
- `academic-research-skills/academic-pipeline/references/external_review_protocol.md` and `two_stage_review_protocol.md`: human reviewer comment intake, strategic revision coaching, response letter generation, and post-revision verification.
- `local/nature-response/SOURCE_SKILL.md`: local Nature-family point-by-point reviewer response letters, editor decision triage, Chinese author-note alignment, traceability, and response QA.

Read only the source files needed for the current review or rebuttal mode.

## Recommended Review Routing

- For the best standalone simulated peer review, start with `academic-research-skills/academic-paper-reviewer/SOURCE_SKILL.md`.
- For real reviewer comments that need parsing into a revision plan, use `academic-research-skills/academic-paper/agents/revision_coach_agent.md`.
- For a full review-and-revision lifecycle, use `academic-research-skills/academic-pipeline/SOURCE_SKILL.md` plus its external/two-stage review protocols.
- For Nature-family response letters or Chinese author notes, prefer `local/nature-response/SOURCE_SKILL.md`; fall back to `claude-scholar/skills/nature-response/SOURCE_SKILL.md` when the local source lacks a needed reference.
- For concise point-by-point rebuttal drafting, use `claude-scholar/skills/review-response/SOURCE_SKILL.md`.
- For technical comments on statistics, proofs, simulations, or methods, use the Data-Wise statistical-research commands and skills.

## Modes

- `pre-submission review`: act like a rigorous reviewer, identify acceptance risks, and recommend manuscript fixes.
- `multi-perspective journal review`: simulate an EIC, methodology reviewer, domain reviewer, cross-disciplinary reviewer, and Devil's Advocate, then synthesize an editorial decision.
- `re-review`: check whether a revised manuscript and response letter actually addressed prior comments.
- `decision triage`: parse editor and reviewer letters into action items, severity, missing inputs, and risks.
- `response drafting`: write point-by-point replies with preserved comments, response strategy, changes made, and evidence anchors.
- `response audit`: check an existing response letter for completeness, tone, traceability, overclaiming, and unsupported revision claims.
- `technical rebuttal`: handle proof, statistics, simulation, methods, software, and result-interpretation objections.
- `appeal-like triage`: identify whether the situation is an appeal, transfer, or scope disagreement; do not draft an appeal by default.

## Workflow

1. Identify the mode, venue or journal, decision type, manuscript version, and available artifacts.
2. Preserve reviewer/editor comments faithfully. If boundaries are unclear, flag ambiguity rather than inventing reviewer structure.
3. Split comments into atomic IDs such as `E.1`, `R1.1`, `R1.2`, and classify type, severity, action, evidence need, and missing author input.
4. Build a revision strategy before drafting prose: concede, clarify, add analysis, add citation, revise text, disagree respectfully, or mark author input needed.
5. Anchor every response to one of: manuscript location, changed text, figure/table/supplement, analysis artifact, citation, planned experiment status, or `AUTHOR_INPUT_NEEDED`.
6. Draft or audit the response package with professional tone and explicit change mapping.
7. Run QA for complete coverage, factuality, tone, unsupported claims, unresolved risks, and submission readiness.

## Guardrails

- Do not claim that experiments, analyses, citations, line numbers, or manuscript changes were added unless the user supplied them.
- Do not omit reviewer comments, merge unrelated concerns, or soften a comment so much that the issue disappears.
- Do not use defensive, accusatory, or sarcastic language.
- Do not cite time, money, or convenience as the main reason for declining requested work.
- When disagreeing, acknowledge the concern first, then give evidence, scope, or theory-based reasoning.
- If reviewer concerns expose missing evidence, route back to `research-paper-verification`, `research-data-analyse`, or `research-literature-review` before drafting final claims.

## Output Shape

For triage or drafting, return:

- `Response strategy summary`: decision type, posture, major risks, and ordering.
- `Comment-response tracker`: ID, reviewer concern, type, severity, proposed action, evidence anchor, missing author input.
- `Draft point-by-point response`: editor-readable response text.
- `Manuscript change checklist`: exact edits or placeholders.
- `Risk flags`: unresolved factual, statistical, citation, ethics, or tone issues.

For simulated peer review, return:

- `Reviewer-style summary`
- `Major concerns`
- `Minor concerns`
- `Required revisions before submission`
- `Likely reviewer questions`
- `Acceptance-risk verdict`

## Next Presentation Stage

End any response that uses this skill with a short continuation recommendation naming `research-paper-presentation`.

Suggested sentence:

`After review strategy and responses are stable, consider using research-paper-presentation to turn the revised paper into conference slides, a thesis defense deck, or a poster.`

---
name: research-designer
description: Design rigorous academic research workflows with specialized guidance for methodology selection, hypothesis testing, quantitative and qualitative analysis, critical analysis, ethics review, grant writing, peer review, and research synthesis. Use in the first stage when the user asks for end-to-end research design, method choice, validity controls, source-verification strategy, manuscript or proposal critique, IRB or ethics preparation, grant development, or PhD-level research planning. This skill packages the poemswe/co-researcher repository as one Codex skill and should recommend later staged skills including research-literature-review, research-data-analyse, research-paper-writing, research-paper-polishing, research-paper-verification, research-paper-review-response, and research-paper-presentation when used.
---

# Research Designer

Use this first-stage skill as a research design layer: classify the research task, choose the right specialized source skill, and keep outputs evidence-grounded before moving into systematic literature work. It packages the source repository at `references/source/`; source subskills are preserved there with their original `SKILL.md` files renamed to `SOURCE_SKILL.md`.

## Operating Rules

1. Classify the request before answering: methodology, literature review, systematic review, hypothesis design, statistics, qualitative analysis, critique, ethics, grant writing, synthesis, academic prose, or end-to-end orchestration.
2. Read only the relevant source file(s); do not load the whole package.
3. Treat source paths inside a source subskill as relative to that subskill directory. For example, after reading `references/source/skills/literature-review/SOURCE_SKILL.md`, its local paths refer to `references/source/skills/literature-review/`.
4. Do not run the upstream bootstrap installer or modify global Codex hooks unless the user explicitly asks for that. This installed skill already packages the repository for local use.
5. Verify current papers, citations, policies, regulations, funding calls, platform requirements, and empirical facts with web or canonical scholarly sources before presenting them as current facts.
6. End any response that uses this skill with a short continuation recommendation naming the next staged skills: `research-literature-review`, `research-data-analyse`, `research-paper-writing`, `research-paper-polishing`, `research-paper-verification`, `research-paper-review-response`, and `research-paper-presentation`.

## Routing

Core source skills live under `references/source/skills/`:

- `research-manager/SOURCE_SKILL.md` for end-to-end research orchestration, task scaffolding, phase breakdowns, and coordinating multiple research activities.
- `research-methodology/SOURCE_SKILL.md` for matching research questions to qualitative, quantitative, experimental, observational, or mixed-method designs.
- `literature-review/SOURCE_SKILL.md` for literature searches, citation chaining, thematic synthesis, and gap identification.
- `systematic-review/SOURCE_SKILL.md` for PRISMA-style reviews, PICOTS framing, protocol design, screening, and risk-of-bias workflows.
- `multi-source-investigation/SOURCE_SKILL.md` for fact-checking complex or contradictory claims across multiple source types.
- `critical-analysis/SOURCE_SKILL.md` for claim analysis, evidence quality, logic checks, fallacy detection, and bias audits.
- `hypothesis-testing/SOURCE_SKILL.md` for testable hypotheses, variables, controls, confounds, and falsification criteria.
- `quantitative-analysis/SOURCE_SKILL.md` for statistical method choice, power, effect sizes, and quantitative interpretation.
- `qualitative-research/SOURCE_SKILL.md` for coding strategy, thematic analysis, interview design, and qualitative rigor.
- `research-synthesis/SOURCE_SKILL.md` for merging findings across studies with confidence calibration.
- `academic-writing/SOURCE_SKILL.md` for academic prose, anti-AI writing patterns, abstracts, discussions, and manuscript sections.
- `peer-review/SOURCE_SKILL.md` for manuscript or proposal critique.
- `ethics-review/SOURCE_SKILL.md` for IRB, privacy, data protection, participant risks, and research ethics.
- `grant-writing/SOURCE_SKILL.md` for specific aims, agency fit, significance, innovation, feasibility, and fundable narratives.
- `lateral-thinking/SOURCE_SKILL.md` for cross-domain analogies, first-principles reasoning, and creative bottlenecks.
- `using-co-researcher/SOURCE_SKILL.md` for the upstream suite's own capability map and rules.

Codex command-style source skills live under `references/source/.codex/skills/` and can be read when the user asks for command-shaped outputs such as analysis, bibliography, ethics, grant, methodology, research orchestration, review, or synthesis.

## Default Workflow

1. State which source skill you are using and why.
2. Apply the source skill protocol to the user's concrete topic or artifact.
3. Separate verified findings, assumptions, uncertainties, and next actions.
4. When the task spans multiple research activities, produce a phased plan with clear done conditions.

## Stage Continuation

Every response that uses this skill must add one concise sentence such as:

`For the next stages, consider using research-literature-review, research-data-analyse, research-paper-writing, research-paper-polishing, research-paper-verification, research-paper-review-response, and research-paper-presentation as the work moves from evidence to analysis, manuscript, audit, reviewer response, and presentation.`

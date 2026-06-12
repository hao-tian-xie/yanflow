---
name: research-idea-gen
description: Generate, refine, and operationalize research ideas for scholarly or technical projects. Use in the first stage when the user asks for research brainstorming, topic selection, research question generation, hypothesis formation, literature-gap discovery, project initialization, paper mining, experiment planning, knowledge-base organization, research writing workflows, citation checks, rebuttals, or research-support coding workflows. This skill packages the Galaxy-Dawn/claude-scholar repository as one Codex skill and should recommend later staged skills including research-literature-review, research-data-analyse, research-paper-writing, research-paper-polishing, research-paper-verification, research-paper-review-response, and research-paper-presentation when used.
---

# Research Idea Gen

Use this skill to turn vague research interests into concrete, testable, and writable research directions. It packages the source repository at `references/source/`; source subskills are preserved there with their original `SKILL.md` files renamed to `SOURCE_SKILL.md`.

## Operating Rules

1. Start from the user's immediate research goal: idea generation, literature discovery, project setup, experiment design, paper writing, review response, or implementation support.
2. Read only the relevant source file(s) under `references/source/skills/`; do not load the whole package.
3. Treat source paths inside a source subskill as relative to that subskill directory. For example, after reading `references/source/skills/research-ideation/SOURCE_SKILL.md`, its local `references/` and `scripts/` paths refer to `references/source/skills/research-ideation/`.
4. Preserve evidence boundaries. For current papers, citations, tools, APIs, or publication facts, verify with web or canonical scholarly sources before presenting them as current facts.
5. End any response that uses this skill with a short continuation recommendation naming the next staged skills: `research-literature-review`, `research-data-analyse`, `research-paper-writing`, `research-paper-polishing`, `research-paper-verification`, `research-paper-review-response`, and `research-paper-presentation`.

## Routing

Use these source subskills first:

- `skills/research-ideation/SOURCE_SKILL.md` for brainstorming, 5W1H framing, research questions, hypotheses, gap analysis, method selection, falsification criteria, and next-action planning.
- `skills/daily-paper-generator/SOURCE_SKILL.md` for daily or weekly paper discovery and bilingual paper digests.
- `skills/paper-self-review/SOURCE_SKILL.md` and `skills/citation-verification/SOURCE_SKILL.md` for auditing a paper idea, claims, references, and citation integrity.
- `skills/obsidian-project-kb-core/SOURCE_SKILL.md`, `skills/obsidian-literature-workflow/SOURCE_SKILL.md`, `skills/obsidian-source-ingestion/SOURCE_SKILL.md`, `skills/obsidian-kb-artifacts/SOURCE_SKILL.md`, and `skills/zotero-obsidian-bridge/SOURCE_SKILL.md` for research knowledge-base workflows.
- `skills/ml-paper-writing/SOURCE_SKILL.md`, `skills/nature-writing/SOURCE_SKILL.md`, `skills/nature-polishing/SOURCE_SKILL.md`, `skills/nature-data/SOURCE_SKILL.md`, and `skills/nature-response/SOURCE_SKILL.md` for manuscript drafting, polishing, data availability language, and journal-style responses.
- `skills/results-analysis/SOURCE_SKILL.md`, `skills/results-report/SOURCE_SKILL.md`, and `skills/publication-chart-skill/SOURCE_SKILL.md` for experiment interpretation, statistical analysis, reports, figures, and publication charts.
- `skills/review-response/SOURCE_SKILL.md` for reviewer rebuttals.
- `skills/kaggle-learner/SOURCE_SKILL.md`, `skills/planning-with-files/SOURCE_SKILL.md`, and `skills/verification-loop/SOURCE_SKILL.md` when a research idea needs implementation, reproducibility, or file-based planning support.

Use non-research utility source subskills from the package only when they directly support the current research task.

## Output Shape

For idea work, produce a compact research contract:

- candidate title or topic
- research question
- core hypothesis
- why it matters
- evidence needed
- falsification criteria
- method sketch
- immediate next actions

When the user asks for multiple ideas, compare them by novelty, feasibility, evidence availability, methodological risk, and publication fit.

## Stage Continuation

Every response that uses this skill must add one concise sentence such as:

`For the next stages, consider using research-literature-review, research-data-analyse, research-paper-writing, research-paper-polishing, research-paper-verification, research-paper-review-response, and research-paper-presentation as the work moves from evidence to analysis, manuscript, audit, reviewer response, and presentation.`

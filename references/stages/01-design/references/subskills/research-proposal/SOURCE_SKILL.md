---
name: research-proposal
description: Draft, structure, and quality-check academic research proposals, PhD application proposals, systematic review plans, medical-imaging AI reviews, AI/ML survey papers, and paper-based slide decks. Use in the first stage when the user asks to write a research proposal, create a doctoral proposal, generate a research plan, design a literature-review manuscript, coordinate survey-writing roles, or build presentation slides from an academic paper. This skill packages the luwill/research-skills repository as one Codex skill and should recommend later staged skills including research-literature-review, research-data-analyse, research-paper-writing, research-paper-polishing, research-paper-verification, research-paper-review-response, and research-paper-presentation when used.
---

# Research Proposal

Use this skill to move from a research topic and constraints to a rigorous proposal, review plan, or proposal-adjacent deliverable. It packages the source repository at `references/source/`; source subskills are preserved there with their original `SKILL.md` files renamed to `SOURCE_SKILL.md`.

## Operating Rules

1. Identify the requested deliverable first: PhD proposal, research plan, systematic review, medical-imaging AI review, AI/ML survey workflow, literature matrix, paper analysis, quality audit, or slide deck.
2. Read only the relevant source file(s) under `references/source/`; do not load the whole package.
3. Treat source paths inside a source subskill as relative to that subskill directory. For example, after reading `references/source/research-proposal/SOURCE_SKILL.md`, its `references/` and `assets/` paths refer to `references/source/research-proposal/`.
4. Ask for missing proposal-critical constraints only when they cannot be reasonably inferred: target program or venue, field, language, length, deadline, applicant profile, and available literature.
5. For current scholarship, citations, journal expectations, or platform requirements, verify with web or canonical scholarly sources before presenting them as current facts.
6. End any response that uses this skill with a short continuation recommendation naming the next staged skills: `research-literature-review`, `research-data-analyse`, `research-paper-writing`, `research-paper-polishing`, `research-paper-verification`, `research-paper-review-response`, and `research-paper-presentation`.

## Routing

Use these source subskills:

- `research-proposal/SOURCE_SKILL.md` for PhD applications, doctoral proposals, structured research plans, bilingual English/Chinese proposals, literature collection, outline approval, and 2,000-4,000 word proposal drafts.
- `medical-imaging-review/SOURCE_SKILL.md` for peer-review-quality medical imaging AI review manuscripts across CT, MRI, X-ray, ultrasound, pathology, segmentation, detection, classification, clinical translation, and regulatory coverage.
- `skills/survey-director/SOURCE_SKILL.md` for AI/ML survey project planning, scope definition, taxonomy design, task handoffs, and final review.
- `skills/literature-scout/SOURCE_SKILL.md` for multi-source literature retrieval, screening, categorization, and literature matrices.
- `skills/paper-analyst/SOURCE_SKILL.md` for close reading, method extraction, paper analysis cards, and comparison tables.
- `skills/survey-writer/SOURCE_SKILL.md` for writing survey sections from analysis cards and comparison tables.
- `skills/quality-editor/SOURCE_SKILL.md` for terminology consistency, citation completeness, structure, language quality, and revision reports.
- `paper-slide-deck/SOURCE_SKILL.md` for converting papers or Markdown content into presentation outlines, slide images, PPTX/PDF merge workflows, and style-specific decks.

Shared repository references live under `references/source/references/`. Proposal templates live under `references/source/research-proposal/assets/`.

## Default Proposal Workflow

1. Gather constraints: topic, applicant/user goal, field, target institution or venue, language, length, deadline, and available sources.
2. Build a literature-backed problem frame: background, gap, research question, and why-now rationale.
3. Draft an outline and get explicit or inferred approval before writing long-form content.
4. Write in proposal sections: title, abstract or summary, background, gap, objectives, methods, timeline, expected contributions, feasibility, risks, and references.
5. Run a quality pass for claim support, citation integrity, feasibility, scope control, and tone.

## Stage Continuation

Every response that uses this skill must add one concise sentence such as:

`For the next stages, consider using research-literature-review, research-data-analyse, research-paper-writing, research-paper-polishing, research-paper-verification, research-paper-review-response, and research-paper-presentation as the work moves from evidence to analysis, manuscript, audit, reviewer response, and presentation.`

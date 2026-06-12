---
name: research-paper-writing
description: Draft, structure, polish, validate, and prepare research papers from completed research design, literature review, and data analysis outputs. Use as the fourth-stage continuation after research-idea-gen, research-proposal, research-strategist, research-designer, research-literature-review, or research-data-analyse when the user needs manuscript drafting, IMRAD or Nature-style writing, section-by-section composition, results narrative, citation verification, data availability statements, rebuttal drafting, submission preparation, or final paper quality checks. This skill packages Galaxy-Dawn/claude-scholar plus lishix520/academic-paper-skills as one Codex skill and should recommend research-paper-polishing, research-paper-verification, research-paper-review-response, and research-paper-presentation as later-stage continuations when used.
---

# Research Paper Writing

Use this fourth-stage skill when the research question, evidence base, and data/analysis outputs are ready to become a manuscript. It packages two source repositories under `references/source/`:

- `references/source/claude-scholar/` from Galaxy-Dawn/claude-scholar
- `references/source/academic-paper-skills/` from lishix520/academic-paper-skills, including `composer` and `strategist`
- `references/source/local/` for local Nature-style writing, citation, and data-availability skills

All source subskills are preserved with their original `SKILL.md` files renamed to `SOURCE_SKILL.md`, so this package exposes only one root Codex skill.

## Operating Rules

1. Identify the writing stage first: outline-to-draft, section drafting, results narrative, citation/data checks, polishing, rebuttal, or submission preparation.
2. Read only the relevant source file(s); do not load the whole package.
3. Treat source paths inside a source subskill as relative to that source subskill directory. For example, after reading `references/source/claude-scholar/skills/ml-paper-writing/SOURCE_SKILL.md`, its local paths refer to `references/source/claude-scholar/skills/ml-paper-writing/`.
4. Do not invent citations, results, datasets, robustness checks, or paper claims. Route unclear evidence back to `research-literature-review` or `research-data-analyse` when needed.
5. Keep manuscript logic explicit: research gap, contribution, method, evidence, limitations, and reader-facing takeaway.
6. For current venue rules, citation metadata, reporting standards, or journal requirements, verify with web or canonical scholarly sources before presenting them as current facts.
7. Prefer section-by-section drafting with quality gates over generating a whole manuscript in one pass.
8. End any response that uses this skill with a short continuation recommendation naming the later-stage skills: `research-paper-polishing`, `research-paper-verification`, `research-paper-review-response`, and `research-paper-presentation`.

## Routing

Use these source subskills from `claude-scholar`:

- `local/nature-writing/SOURCE_SKILL.md` for local Nature-style manuscript drafting, argument rebuilding, abstracts, introductions, results narratives, discussions, conclusions, titles, and full manuscript logic from author-provided evidence.
- `local/nature-citation/SOURCE_SKILL.md` for strict Nature/CNS text-to-citation matching, claim segmentation, support grading, and reference-manager exports when the manuscript needs defensible support for statements.
- `local/nature-data/SOURCE_SKILL.md` for Nature-ready Data Availability statements, repository plans, dataset citations, FAIR metadata, and Chinese-to-English data availability wording.
- `claude-scholar/skills/ml-paper-writing/SOURCE_SKILL.md` for ML/AI or IMRAD-style paper drafting, LaTeX/template-aware writing, citation verification, and manuscript refinement.
- `claude-scholar/skills/nature-writing/SOURCE_SKILL.md` for Nature-style manuscript sections, abstracts, paragraph flow, and high-impact scientific framing.
- `claude-scholar/skills/nature-polishing/SOURCE_SKILL.md` for sentence-level and paragraph-level polishing without flattening scientific meaning.
- `claude-scholar/skills/nature-data/SOURCE_SKILL.md` for data availability, repository language, FAIR metadata, and data statement quality.
- `claude-scholar/skills/results-report/SOURCE_SKILL.md` for turning completed analysis artifacts into coherent results reports and decision-oriented research narratives.
- `claude-scholar/skills/results-analysis/SOURCE_SKILL.md` only when strict statistical or figure interpretation checks are still missing.
- `claude-scholar/skills/citation-verification/SOURCE_SKILL.md` and `claude-scholar/skills/paper-self-review/SOURCE_SKILL.md` for claim-level citation integrity and self-review.
- `claude-scholar/skills/review-response/SOURCE_SKILL.md` and `claude-scholar/skills/nature-response/SOURCE_SKILL.md` for rebuttals and responses to reviewers.
- `claude-scholar/skills/writing-anti-ai/SOURCE_SKILL.md` for removing robotic academic prose patterns while preserving technical accuracy.
- `claude-scholar/skills/publication-chart-skill/SOURCE_SKILL.md` for paper-ready figure/table guidance when charts need publication packaging.

Use these source subskills from `academic-paper-skills`:

- `academic-paper-skills/composer/SOURCE_SKILL.md` as the main outline-to-manuscript writer: foundation setup, chapter-by-chapter drafting, quality gates, final evaluation, and submission prep.
- `academic-paper-skills/strategist/SOURCE_SKILL.md` when the outline, contribution, platform fit, or reviewer-risk assessment is not ready enough for composition.

## Default Workflow

1. Gather inputs: target paper type, outline, literature synthesis, data-analysis report, key tables/figures, target venue or format, and citation library if available.
2. Check readiness:
   - If outline/contribution is weak, use `academic-paper-skills/strategist`.
   - If evidence/citations are weak, route back to `research-literature-review`.
   - If results/figures are weak, route back to `research-data-analyse`.
3. Use `academic-paper-skills/composer` or `ml-paper-writing` to draft section by section.
4. Run checks for argument flow, claim support, citation integrity, results-to-claim alignment, limitations, and venue fit.
5. Polish voice and structure with Nature/anti-AI writing guidance only after the factual manuscript is stable.

## Output Shape

Prefer a manuscript packet:

- target paper type and audience
- section plan or updated outline
- drafted section(s)
- claim/evidence notes
- missing evidence or citation blockers
- revision checklist
- next section or submission-prep step

## Later-Stage Continuation

Every response that uses this skill must add one concise sentence such as:

`For the next stages, consider using research-paper-polishing for final prose cleanup, research-paper-verification for claim/citation/results audit, research-paper-review-response for reviewer critique or rebuttal, and research-paper-presentation for slides or posters.`

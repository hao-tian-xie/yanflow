---
name: research-paper-polishing
description: Polish research manuscripts, improve Nature-style scientific prose, remove AI-like writing traces, humanize academic text, and run final style-quality checks after paper drafting. Use as the fifth-stage continuation after research-idea-gen, research-proposal, research-strategist, research-designer, research-literature-review, research-data-analyse, or research-paper-writing when the user needs publication-quality polishing, de-AI rewriting, deslop checks, human-style post-polish, Nature-style refinement, academic humanization, structured copy editing, introduction revision, paragraph-flow repair, or manuscript voice cleanup. This skill packages deslop, humanizer_academic, local anti-AI and Nature polishing skills, copy-edit-master principles, and introduction-writer principles as one Codex skill and should recommend research-paper-verification, research-paper-review-response, and research-paper-presentation as later-stage continuations when used.
---

# Research Paper Polishing

Use this fifth-stage skill after the manuscript has a stable argument, evidence, figures, citations, and section draft. It is a final style and reader-facing polish layer, not a place to invent claims, citations, experiments, or results.

Packaged sources live under `references/source/`:

- `external/skill-deslop/` from stephenturner/skill-deslop
- `external/humanizer_academic/` from matsuikentaro1/humanizer_academic
- `local/anti-ai-writing-style/` from the local anti-AI writing style skill
- `local/paper-polish-human/` from the local final human-style paper polish skill
- `local/nature-writing/` from the local Nature-style writing skill
- `local/nature-polishing/` from the local Nature-style academic polishing skill
- `references/copy-edit-master-principles.md` for structured whole-paper copy editing
- `references/introduction-writer-principles.md` for four-role introduction writing and review

All source `SKILL.md` files are preserved as `SOURCE_SKILL.md`, so this package exposes only one root Codex skill.

## Operating Rules

1. Identify the polish mode first: de-AI cleanup, Nature-style polishing, academic medical humanization, final human-style pass, structured copy edit, introduction rewrite, paragraph-flow repair, or full-section polish.
2. Read only the relevant source file(s); do not load the whole package.
3. Treat source paths inside a source skill as relative to that source directory. For example, after reading `references/source/local/nature-polishing/SOURCE_SKILL.md`, its local references live under `references/source/local/nature-polishing/references/`.
4. Preserve technical content: facts, citations, numbers, formulas, units, statistical claims, labels, references, LaTeX commands, and named entities.
5. Do not introduce new claims, novelty, mechanisms, limitations, citations, experiments, or policy implications.
6. Prefer targeted edits over rewriting the whole manuscript unless the user explicitly asks for a full pass.
7. When the source text is unstable or evidence is missing, route back to `research-paper-writing`, `research-data-analyse`, or `research-literature-review` before polishing.
8. End any response that uses this skill with a short continuation recommendation naming the later-stage skills: `research-paper-verification`, `research-paper-review-response`, and `research-paper-presentation`.

## Routing

Use these source skills:

- `external/skill-deslop/SOURCE_SKILL.md` for broad deslop checks across scientific prose, grant text, rebuttals, reports, abstracts, cover letters, and general writing. Use it to remove filler, formulaic structures, AI tropes, vague declaratives, and formatting tells.
- `external/humanizer_academic/SOURCE_SKILL.md` for academic medical or biomedical manuscript humanization, especially PubMed-style AI vocabulary shifts, significance inflation, superficial `-ing` analyses, em dash removal, and restoration of classical academic wording.
- `local/anti-ai-writing-style/SOURCE_SKILL.md` for the user's strict local anti-AI writing filter in Chinese or English. Use this when the user asks for de-AI, AI-trace audit, or naturalization while preserving technical facts.
- `local/paper-polish-human/SOURCE_SKILL.md` for a controlled final human-style pass after formal polishing. Use for finished papers that need less mechanical rhythm in Introduction, Related Work, or Results.
- `local/nature-writing/SOURCE_SKILL.md` when the text still needs section reconstruction, argument rebuilding, abstract/introduction/results narrative planning, or Nature-style manuscript prose from author-provided evidence.
- `local/nature-polishing/SOURCE_SKILL.md` for Nature-leaning English polishing, article-level patterns, section logic repair, phrasebank-supported transitions, and publication-quality paragraph refinement.
- `references/copy-edit-master-principles.md` for whole-paper copy edits with document-type detection, structure-editor pass, line-editor pass, independent quality review, safety checkpoints, and escalation after two failed iterations.
- `references/introduction-writer-principles.md` for introduction drafting or revision with separated strategist, drafter, reviewer, and reviser roles using the hook -> question -> antecedents -> value added -> roadmap formula.

## Default Workflow

1. Confirm the target section, paper type, language, target venue or style, and whether the user wants audit-only or direct rewrite.
2. Check readiness:
   - If the argument is incomplete, use `nature-writing` or route back to `research-paper-writing`.
   - If the section is structurally sound but stiff, use `nature-polishing`.
   - If the issue is AI-like wording, use `deslop`, `anti-ai-writing-style`, or `humanizer_academic`.
   - If the user asks for a whole-paper copy edit, use `copy-edit-master-principles.md` before any line-level polish.
   - If the user asks for an introduction, use `introduction-writer-principles.md` and keep strategy, drafting, review, and revision separate.
   - If the full paper is already formally polished, use `paper-polish-human` as the final pass.
3. Apply the smallest sufficient edits.
4. Return the revised text plus a concise note on preserved technical content and any remaining risks, unless the user asks for clean text only.

## Output Shape

For polish requests, prefer:

- revised text
- brief change summary
- preserved technical elements
- unresolved factual or evidence risks

For audit requests, prefer:

- highest-impact AI/style patterns
- short examples
- concrete rewrite guidance
- priority order for revision

## Later-Stage Continuation

Every response that uses this skill must add one concise sentence such as:

`For the next stages, consider using research-paper-verification for claim/citation/results audit, research-paper-review-response for reviewer critique or rebuttal, and research-paper-presentation for slides or posters once the paper is stable.`

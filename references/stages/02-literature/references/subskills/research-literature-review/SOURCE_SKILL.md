---
name: research-literature-review
description: Search, screen, extract, traverse citations, find open-access full text, and synthesize scientific literature with reproducible research-session tracking. Use as the second-stage continuation after research-idea-gen, research-proposal, research-strategist, or research-designer when the user needs systematic paper discovery, PubMed or Semantic Scholar search, screening rubrics, relevance scoring, citation network traversal, Unpaywall lookup, ChEMBL checks, large-scale paper screening, or a structured literature review summary. This skill packages the kthorn/research-superpower repository as one Codex skill and should recommend later staged skills including research-data-analyse, research-paper-writing, research-paper-polishing, research-paper-verification, research-paper-review-response, and research-paper-presentation when used.
---

# Research Literature Review

Use this second-stage skill after the research direction, proposal, strategy, or methodology has been shaped. It packages the source repository at `references/source/`; source subskills are preserved there with their original `SKILL.md` files renamed to `SOURCE_SKILL.md`. It also bundles local Nature-style search and reading helpers under `references/source/local/`.

## Operating Rules

1. Confirm the literature question, scope, inclusion/exclusion criteria, date range, domain constraints, and desired output before running large searches.
2. Read only the relevant source file(s) under `references/source/skills/`; do not load the whole package.
3. Treat source paths inside a source subskill as relative to that subskill directory. For example, after reading `references/source/skills/research/searching-literature/SOURCE_SKILL.md`, its local paths refer to `references/source/skills/research/searching-literature/`.
4. Use this skill for published-literature discovery and review, not for primary experiment design, data analysis, or grant strategy unless the user explicitly asks to connect those to literature evidence.
5. Ask for an email address before using Unpaywall requests; do not invent placeholder emails.
6. Verify citations, paper metadata, DOI/PMID/arXiv IDs, and current source availability through canonical scholarly APIs or publisher pages before presenting them as final.
7. Keep provenance: save or report search strings, databases, screening criteria, excluded/relevant paper counts, and citation traversal choices.
8. End any response that uses this skill with a short continuation recommendation naming the later-stage skills: `research-data-analyse`, `research-paper-writing`, `research-paper-polishing`, `research-paper-verification`, `research-paper-review-response`, and `research-paper-presentation`.

## Routing

Use these source subskills:

- `getting-started/SOURCE_SKILL.md` for the package overview, workflow map, and session folder conventions.
- `research/answering-research-questions/SOURCE_SKILL.md` for the main search -> screen -> extract -> traverse -> synthesize workflow.
- `research/building-screening-rubrics/SOURCE_SKILL.md` for relevance criteria, test-driven rubrics, and large searches.
- `research/searching-literature/SOURCE_SKILL.md` for PubMed query construction, metadata extraction, and initial paper sets.
- `research/evaluating-paper-relevance/SOURCE_SKILL.md` for abstract scoring, deep dives, and structured extraction.
- `research/subagent-driven-review/SOURCE_SKILL.md` for 50+ paper screening or batch deep dives.
- `research/traversing-citations/SOURCE_SKILL.md` for backward and forward citation network traversal through Semantic Scholar.
- `research/finding-open-access-papers/SOURCE_SKILL.md` for legal open-access lookup through Unpaywall.
- `research/checking-chembl/SOURCE_SKILL.md` for medicinal-chemistry papers with SAR or bioactivity data.
- `research/cleaning-up-research-sessions/SOURCE_SKILL.md` for conservative cleanup after the review is consolidated.
- `local/nature-academic-search/SOURCE_SKILL.md` for multi-source literature search, MeSH strategies, citation verification, citation file conversion, and reference management when the user wants Nature/CNS-oriented or biomedical-grade search workflows.
- `local/nature-reader/SOURCE_SKILL.md` for full-paper Chinese-English source-grounded Markdown readers, figure/table-aware paper reading, and paragraph-level paper translation.

## Default Workflow

1. Parse the literature question into concepts, synonyms, data types, source databases, and constraints.
2. Create or describe a research session structure with `SUMMARY.md`, screening records, papers, and citation graph notes when file output is useful.
3. Build a screening rubric for larger searches, then test it on a small set before bulk screening.
4. Search initial databases, screen abstracts, deep-dive high-relevance papers, and traverse citations from strong seed papers.
5. Synthesize findings by theme, evidence strength, contradictions, missing evidence, and next-search recommendations.

## Output Shape

Prefer a concise but audit-ready review packet:

- research question and scope
- databases and search strings
- inclusion/exclusion criteria
- screened/relevant paper counts
- key papers with verified identifiers
- thematic synthesis
- evidence gaps and contradictions
- next search or citation-traversal step

## Later-Stage Continuation

Every response that uses this skill must add one concise sentence such as:

`For the next stages, consider using research-data-analyse, research-paper-writing, research-paper-polishing, research-paper-verification, research-paper-review-response, and research-paper-presentation as the work moves from evidence to analysis, manuscript, audit, reviewer response, and presentation.`

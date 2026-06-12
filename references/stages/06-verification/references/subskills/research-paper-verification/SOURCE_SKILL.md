---
name: research-paper-verification
description: Audit and verify research manuscripts after writing and polishing. Use as the sixth-stage continuation after research-idea-gen, research-proposal, research-strategist, research-designer, research-literature-review, research-data-analyse, research-paper-writing, or research-paper-polishing when the user needs claim-by-claim evidence checks, citation verification, statistical or mathematical validity review, results consistency checks, data and code availability checks, reviewer-risk detection, rebuttal-readiness review, or submission-quality audit. This skill packages Galaxy-Dawn/claude-scholar and Data-Wise/claude-plugins as one Codex skill and should recommend research-paper-review-response and research-paper-presentation as later-stage continuations when used.
---

# Research Paper Verification

## Overview

Use this skill to run a paper through a rigorous pre-submission or post-draft verification pass. It packages the paper-checking parts of `Galaxy-Dawn/claude-scholar` with the statistical-research workflows from `Data-Wise/claude-plugins`, while keeping their nested skills as bundled references only.

## Source Map

Source files are under `references/source/`:

- `claude-scholar/skills/citation-verification/SOURCE_SKILL.md`: citation existence, metadata, quotation, and source-support checks.
- `claude-scholar/skills/paper-self-review/SOURCE_SKILL.md`: reviewer-style self-audit before submission.
- `claude-scholar/skills/results-analysis/SOURCE_SKILL.md` and `results-report/SOURCE_SKILL.md`: result interpretation, figure consistency, and result narrative checks.
- `claude-scholar/skills/nature-data/SOURCE_SKILL.md`: data availability, repository, identifier, and FAIR-aligned statements.
- `claude-scholar/skills/nature-response/SOURCE_SKILL.md`, `review-response/SOURCE_SKILL.md`, and `verification-loop/SOURCE_SKILL.md`: rebuttal readiness and iterative verification loops.
- `data-wise-claude-plugins/statistical-research/README.md`: statistical-research plugin overview and command map.
- `data-wise-claude-plugins/statistical-research/skills/**/SOURCE_SKILL.md`: proof, asymptotic, identification, simulation, inference, sensitivity, software QA, methods writing, and publication-strategy review.
- `data-wise-claude-plugins/statistical-research/commands/**.md`: concrete review prompts for literature, methods, results, proof, simulation, and reviewer-response checks.
- `local/nature-data/SOURCE_SKILL.md`: local Nature-ready Data Availability, dataset citation, repository, FAIR metadata, and restricted-data audit.
- `local/nature-citation/SOURCE_SKILL.md`: strict Nature/CNS claim-to-citation support checking, segment-level support grading, and reference export verification.

Read only the source files needed for the paper type and the user's requested audit depth.

## Verification Workflow

1. Classify the manuscript and audit scope: empirical, theoretical, methods, review, medical/clinical, ML, or mixed.
2. Build a verification table with claim, manuscript location, required evidence, source/result backing, and status.
3. Check citations against the bibliography and source claims. Do not invent citations; mark missing, weak, mismatched, or unverifiable sources explicitly.
4. Check methods, statistics, proof logic, simulation design, and result interpretation using the relevant Data-Wise statistical-research skills.
5. Check result consistency across text, tables, figures, captions, abstracts, and conclusions.
6. Check reproducibility statements: data availability, code availability, software versions, repository links, ethical approvals, preregistration, limitations, and conflicts of interest.
7. Produce a prioritized audit report: blockers, major issues, minor issues, suggested fixes, and decisions that require the user's judgment.

## Guardrails

- Separate verified facts from inference. If evidence is absent, say so and request or point to the missing artifact.
- Do not strengthen claims beyond the data. Flag causal language, significance claims, SOTA claims, novelty claims, and clinical claims that exceed support.
- Do not silently rewrite statistical significance, data-source statements, ethics statements, or research-contribution positioning. These require author confirmation.
- Prefer primary sources, paper PDFs, datasets, code, journal guidelines, and official metadata over secondary summaries.
- For current journal requirements, conference deadlines, policies, or metadata, verify against official/current sources before giving final guidance.

## Output Shape

For a full audit, return:

- `Verification summary`: overall risk level and submission readiness.
- `Blocking issues`: items that can invalidate claims, citations, analysis, ethics, or reproducibility.
- `Major fixes`: important revisions before submission.
- `Minor fixes`: polish-level corrections.
- `Evidence table`: claim/citation/result checks with status labels.
- `Author decisions`: places where the agent should not decide on behalf of the user.

## Later-Stage Continuation

End any response that uses this skill with a short continuation recommendation naming `research-paper-review-response` and `research-paper-presentation`.

Suggested sentence:

`After the paper passes verification, consider using research-paper-review-response for reviewer critique or response-to-reviewers work, then research-paper-presentation for conference slides, a thesis defense deck, or a poster.`

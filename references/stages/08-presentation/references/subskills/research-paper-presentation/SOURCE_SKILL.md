---
name: research-paper-presentation
description: Create academic presentation outputs from verified or revised research papers, drafts, evidence tables, figures, or analysis reports. Use as the presentation-stage continuation after research-idea-gen, research-proposal, research-strategist, research-designer, research-literature-review, research-data-analyse, research-paper-writing, research-paper-polishing, research-paper-verification, or research-paper-review-response when the user needs conference slides, seminar decks, thesis-defense slides, grant briefings, paper-to-slide conversion, research posters, PPTX editing, Office export, scientific schematics, figure-heavy decks, speaker notes, or presentation QA. This skill packages Gabberflast/academic-pptx-skill, K-Dense-AI/scientific-agent-skills, tfriedel/claude-office-skills, and luwill/research-skills as one Codex skill.
---

# Research Paper Presentation

## Overview

Use this skill to turn research outputs into academic presentation artifacts: conference talks, seminar decks, thesis defenses, grant briefings, posters, PPTX files, speaker notes, and figure-centered visual explanations. It packages four presentation and scientific-communication repositories as bundled references while exposing only this one root skill.

## Source Map

Source files are under `references/source/`:

- `academic-pptx-skill/SOURCE_SKILL.md`, `content_guidelines.md`, `slide_patterns.md`: academic argument structure, action titles, slide patterns, and talk design standards.
- `scientific-agent-skills/scientific-skills/scientific-slides/SOURCE_SKILL.md`: research talk structure, story, timing, citations, and slide QA.
- `scientific-agent-skills/scientific-skills/latex-posters/SOURCE_SKILL.md` and `pptx-posters/SOURCE_SKILL.md`: conference poster workflows.
- `scientific-agent-skills/scientific-skills/scientific-schematics/SOURCE_SKILL.md`, `markdown-mermaid-writing/SOURCE_SKILL.md`, and `citation-management/SOURCE_SKILL.md`: diagrams, schematics, figure planning, and citation hygiene.
- `claude-office-skills/public/pptx/SOURCE_SKILL.md`: technical PPTX creation, reading, editing, template use, thumbnails, and visual QA.
- `claude-office-skills/public/docx/SOURCE_SKILL.md`, `pdf/SOURCE_SKILL.md`, and `xlsx/SOURCE_SKILL.md`: supporting Word, PDF, and spreadsheet outputs when the deck depends on office artifacts.
- `research-skills/paper-slide-deck/SOURCE_SKILL.md`: paper-to-slide-deck workflow, figure extraction, deck outlines, styles, and PDF/PPTX export.
- `local/nature-paper2ppt/SOURCE_SKILL.md`: local Nature-style Chinese PPTX deck generation from papers, PDFs, abstracts, figure legends, or reading notes, including figure selection, speaker notes, and lightweight PPTX verification.

Read only the relevant source files for the output format the user asks for.

## Routing

- For academic talks, conference decks, seminars, defenses, or grant briefings, start with `academic-pptx-skill/SOURCE_SKILL.md` and `scientific-agent-skills/scientific-skills/scientific-slides/SOURCE_SKILL.md`.
- For turning a PDF or manuscript into a slide deck, use `research-skills/paper-slide-deck/SOURCE_SKILL.md`, then use the PPTX source for implementation or export.
- For direct PPTX creation, editing, template matching, speaker notes, or visual QA, use `claude-office-skills/public/pptx/SOURCE_SKILL.md`.
- For posters, use `latex-posters` by default and `pptx-posters` only when the user explicitly asks for PowerPoint/PPTX poster format.
- For Nature-style Chinese journal-club, group-meeting, thesis-seminar, or lab-meeting decks from papers, use `local/nature-paper2ppt/SOURCE_SKILL.md`.
- For method diagrams, graphical abstracts, workflow figures, or conceptual visuals, use `scientific-schematics` and keep a Mermaid or text source when possible.

## Workflow

1. Identify the presentation type, audience, venue, talk length, output format, and available assets.
2. Extract the paper's argument: problem, gap, method, key evidence, limitations, and one central takeaway.
3. Plan a slide-by-slide outline with action titles. For decks over 10 slides or complex papers, ask the user to confirm the outline before building.
4. Map figures and tables to slides. Prefer one main exhibit per results slide, with a clear "so what" annotation.
5. Build or edit the artifact using the relevant Office/PPTX/poster workflow.
6. Run presentation QA: ghost-deck test, citation presence, readability, layout overflow, figure legibility, references slide, and export check.

## Design Rules

- Academic decks prioritize argument clarity over decoration.
- Use action titles, not topic labels. The titles alone should tell the argument.
- Use white or restrained backgrounds for analytical slides unless the venue/template requires otherwise.
- Keep citations visible for borrowed figures, datasets, and claims.
- Do not cram the whole paper into slides. Put secondary material in appendix slides or speaker notes.
- For posters, keep content sparse, figures large, and text readable from distance.

## Output Shape

For deck planning, return a slide table with `slide`, `action title`, `purpose`, `main visual`, `source/citation`, and `speaker note`.

For created or edited artifacts, report the file path, export path if any, QA checks run, and remaining risks such as missing source figures or citation gaps.

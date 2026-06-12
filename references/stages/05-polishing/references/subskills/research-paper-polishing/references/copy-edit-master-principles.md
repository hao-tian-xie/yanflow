# Copy-Edit Master Principles

Use these principles for full-paper copy editing when the user asks to copy-edit a draft, revise a whole manuscript, or run a structured paper-editing pass.

## Core Model

Treat copy editing as a staged system, not a single rewrite pass.

1. Detect document type.
2. Choose the edit workflow.
3. Run structure editing before line editing.
4. Use an independent quality review after each major pass.
5. Limit iteration and escalate unresolved issues to the user.

## Document-Type Routing

- General academic paper: use a 2-stage flow.
- Theory paper with theorems, formal models, proofs, or mathematical definitions: use a 5-stage flow with extra protection for formal statements.

## General Academic Paper Flow

1. Structure editor:
   - Take the full-paper view.
   - Repair argument order, section logic, contribution framing, paragraph roles, and reader workflow.
   - Do not polish isolated sentences before the manuscript architecture is coherent.
2. Line editor:
   - Edit section by section.
   - Improve sentence clarity, rhythm, transitions, precision, and academic register.
   - Preserve all facts, numbers, citations, labels, formulas, and technical terms.
3. Quality reviewer:
   - Review independently from the editor mindset.
   - Identify unsupported claims, over-edits, broken logic, damaged technical meaning, and style drift.
   - Allow at most two edit-review iterations before escalating to the user.

## Theory Paper Flow

Use five passes when formal content is present:

1. Contribution and structure pass.
2. Definition and notation pass.
3. Theorem/proposition/lemma statement pass.
4. Proof and model exposition pass.
5. Line edit and quality review pass.

Do not alter mathematical claims, assumptions, quantifiers, theorem conditions, proof dependencies, or notation unless the user explicitly requests substantive mathematical editing.

## Safety Mechanisms

For file-based editing:

- Create a backup before editing, such as `.backup`.
- Commit or checkpoint after each stage when the project is under git and the user wants file edits.
- Write a short stage report after each major pass.

## Do Not Auto-Edit These

Do not decide these three categories without the user:

1. Research contribution repositioning.
2. Data source or data availability statements.
3. Statistical significance or causal-claim wording.

When one of these is unclear, flag it and offer options.

## Escalation Rule

After two failed quality-review iterations, stop cycling. Offer three choices:

1. Accept the current edit with listed caveats.
2. Narrow the scope and rerun a targeted edit.
3. Ask the user to decide the unresolved substantive issue.

## Style Basis

Use Strunk-and-White-like principles for clarity, economy, concrete language, and active construction where appropriate. Use McCloskey-like academic writing principles for argument, reader respect, concrete examples, and avoidance of empty scholarly posturing.

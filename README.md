# YanFlow

YanFlow is a staged academic research workflow skill for Codex-style agents. It turns a vague request like "help me with this paper" into a stage-aware research operation: identify the current stage, load the smallest relevant stage contract, produce the requested artifact, and finish with a compact audit of what is done, what is missing, and what should happen next.

The public project name is **YanFlow**. The Codex skill entry point remains `research-workflow`.

## What Makes YanFlow Different

Most research prompts help with one task at a time. YanFlow is an orchestration layer for the whole research lifecycle.

- **One entry point for the full project**: planning, literature review, data analysis, writing, polishing, verification, reviewer response, and presentation all route through `research-workflow`.
- **Eight explicit research stages**: each stage has a boundary, workflow, output contract, and next-stage handoff.
- **Stage-aware routing**: YanFlow chooses the earliest blocking stage instead of pretending a later deliverable is ready.
- **Evidence-first execution**: claims, citations, data, figures, and reviewer responses are treated as auditable artifacts, not loose prose.
- **Built-in loop-back logic**: if presentation work exposes an unsupported claim, the workflow routes back to verification or review-response.
- **Compact project audit in every substantive answer**: `Completed`, `Current`, `Not done / missing`, and `Next`.
- **Agent-compatible coordination**: the root protocol can split work into independent research, execution, verification, critique, and synthesis streams when subagents are available.
- **Low-noise operation**: process narration is intentionally hidden; users see plans, decisions, evidence, outputs, blockers, and risks.

## Original Design

YanFlow's original contribution is the staged control system: a single root router, eight stage contracts, explicit handoffs, loop-back rules, and a project-stage audit that keeps academic work from drifting into unsupported output.

The design is intentionally more than a prompt collection. It is a research operating protocol:

1. classify the user's current research stage;
2. open exactly one primary stage file unless the task truly spans stages;
3. use only the smallest relevant internal subskill/source material;
4. produce the requested artifact;
5. audit completion and missing evidence;
6. recommend the next stage or route back to the stage that blocks confidence.

That structure is what gives YanFlow its practical personality: it behaves like a research coordinator rather than a one-off writing assistant.

## Research Pipeline

```mermaid
flowchart LR
  A["01 Design"] --> B["02 Literature"]
  B --> C["03 Data"]
  C --> D["04 Writing"]
  D --> E["05 Polishing"]
  E --> F["06 Verification"]
  F --> G["07 Review Response"]
  G --> H["08 Presentation"]
  H --> F
  H --> G
```

| Stage | Purpose | Typical outputs |
| --- | --- | --- |
| `01-design` | Turn interests, rough ideas, or method uncertainty into a research question and feasible plan. | Research contract, hypothesis, contribution claim, method plan, feasibility and risk notes. |
| `02-literature` | Search, screen, read, extract, and synthesize scholarly evidence. | Search strategy, evidence matrix, paper cards, gap statement, SOTA map. |
| `03-data` | Plan and run data acquisition, cleaning, EDA, modeling, robustness checks, and figure work. | Cleaning plan, analysis report, result claims, figures/tables, reproducibility notes. |
| `04-writing` | Build manuscript sections from known evidence. | Title, abstract, introduction, related work, methods, results, discussion, citation support bank, rewrite matrix. |
| `05-polishing` | Polish stable prose without silently changing scientific content. | Line edits, de-AI cleanup, academic humanization, unsafe-change warnings. |
| `06-verification` | Audit claims, citations, results, statistics, proofs, data/code availability, and reproducibility. | Verification table, blocker list, citation audit, result consistency report. |
| `07-review-response` | Simulate peer review, triage reviewer comments, plan revisions, and draft responses. | Comment tracker, response strategy, point-by-point response, revision checklist. |
| `08-presentation` | Convert verified work into slides, posters, speaker notes, and visual stories. | Slide table, PPT/poster plan, speaker notes, presentation QA. |

## How It Works

YanFlow starts from the user's request and available artifacts. It then routes to one primary stage:

- rough topic, proposal, strategy, or method uncertainty -> `01-design`
- papers, related work, SOTA, evidence, target-scene research -> `02-literature`
- data, code, results, models, figures, tables -> `03-data`
- manuscript sections, rewrite, build-from-materials, citation support -> `04-writing`
- stable prose, copy-editing, humanization, de-AI cleanup -> `05-polishing`
- claim/citation/result/statistics/data/code audit -> `06-verification`
- peer review, rebuttal, reviewer response, revision plan -> `07-review-response`
- slides, posters, PPTX, defense deck, visual story -> `08-presentation`

If multiple stages apply, YanFlow chooses the earliest stage that blocks the requested deliverable. This is especially useful in academic work, where a polished paragraph can still be weak if the evidence trail is missing.

## Output Contract

Every substantive response returns the requested artifact first, followed by a compact project-stage audit:

```text
Completed: ...
Current: ...
Not done / missing: ...
Next: ...
```

This audit is the heartbeat of the system. It makes the research state visible and prevents the agent from overclaiming completion.

## Example Prompts

```text
Use research-workflow to turn this rough idea into a research question and method plan.
```

```text
Use research-workflow to build a literature search strategy and evidence matrix for this topic.
```

```text
Use research-workflow to audit whether the claims in this introduction are supported by citations.
```

```text
Use research-workflow to turn this verified paper into a 12-minute conference talk outline.
```

## Repository Layout

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── stages/
        ├── 01-design/STAGE.md
        ├── 02-literature/STAGE.md
        ├── 03-data/STAGE.md
        ├── 04-writing/STAGE.md
        ├── 05-polishing/STAGE.md
        ├── 06-verification/STAGE.md
        ├── 07-review-response/STAGE.md
        └── 08-presentation/STAGE.md
```

Each `STAGE.md` contains the former root skill for that stage and points to internal `references/subskills/**/SOURCE_SKILL.md` files when deeper task-specific behavior is needed.

## Installation

Copy this folder into your Codex skills directory:

```bash
cp -R yanflow ~/.codex/skills/research-workflow
```

Then call the skill by its entry name:

```text
Use research-workflow to identify my current research stage and move the project forward.
```

## Extension Guide

To add a new capability:

1. decide which stage owns it;
2. add source material under that stage's `references/subskills/`;
3. update the stage's `Subskills`, `Workflow`, and `Output` sections;
4. keep the root router focused on stage selection instead of task details;
5. preserve the project-stage audit contract.

To add a ninth stage, update the root `SKILL.md`, add `references/stages/09-*/STAGE.md`, and define the handoff rules from stage 8.

## Open-Source Notes

YanFlow combines original orchestration files with bundled reference material. The original YanFlow routing protocol, stage contracts, and repository-level documentation are released under the MIT License unless a file or directory says otherwise.

The recommended public release is the **YanFlow core distribution**: root skill files, stage contracts, stage-level `SOURCE_SKILL.md` files, and YanFlow-owned helper references/scripts. Deep bundled packs under `references/source/**` should be reviewed separately before redistribution.

Some nested reference packs may carry their own licenses or redistribution constraints. See `THIRD_PARTY_NOTICES.md` before republishing, relicensing, or packaging a full distribution.

## License

Original YanFlow materials are licensed under MIT. Third-party material remains under its original license and notices.

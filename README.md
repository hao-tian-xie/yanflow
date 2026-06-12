# YanFlow

Languages: [English](#yanflow) | [中文](#中文版)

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

## 中文版

YanFlow 是一个面向 Codex 风格智能体的阶段化学术研究工作流 skill。它会把“帮我推进这篇论文”这类模糊请求，转化为一个可审计的阶段化研究操作：判断当前研究阶段，加载最小必要的阶段协议，产出用户真正需要的交付物，并在结尾给出简洁的项目审计，说明已经完成什么、还缺什么、下一步该做什么。

公开项目名是 **YanFlow**。Codex skill 的入口名仍然是 `research-workflow`。

名字里的 `Yan` 可以理解为“研”，`Flow` 指连续流动的研究流程：从想法、文献、数据、写作，到润色、核查、回复审稿和展示，整个过程不是一串孤立提示词，而是一条有状态、有边界、有回路的研究流水线。

### YanFlow 有什么不同

大多数研究提示词一次只处理一个任务。YanFlow 更像是覆盖完整科研生命周期的编排层。

- **一个入口覆盖整个项目**：选题设计、文献综述、数据分析、论文写作、语言润色、结果核查、审稿回复和报告展示，都通过 `research-workflow` 路由。
- **八个明确的研究阶段**：每个阶段都有边界、流程、输出契约和下一阶段交接要求。
- **阶段感知路由**：YanFlow 会优先处理最早阻塞当前交付物的阶段，而不是假装后续产物已经准备好。
- **证据优先**：论点、引用、数据、图表和审稿回复都会被当作可审计的研究产物，而不是松散文本。
- **内置回流逻辑**：如果做展示时发现某个论点缺乏支撑，流程会回到核查或审稿回复阶段。
- **每次实质性回答都带项目审计**：`Completed`、`Current`、`Not done / missing` 和 `Next` 会让项目状态保持可见。
- **适合智能体协作**：在有子智能体可用时，根协议可以把研究、执行、核查、批判和综合拆成相互独立的工作流。
- **低噪声运行**：隐藏冗余过程叙述，让用户看到计划、决策、证据、产物、阻塞点和风险。

### 原创设计

YanFlow 的原创性在于它把科研工作抽象成一个阶段化控制系统：一个根路由器、八个阶段协议、明确的阶段交接、可回流的修正规则，以及贯穿始终的项目阶段审计。这个结构能防止学术写作滑向“看起来完整、实际上证据不足”的输出。

它不是简单的提示词合集，而是一套研究操作协议：

1. 判断用户当前所处的研究阶段；
2. 除非任务确实跨阶段，否则只打开一个主阶段文件；
3. 只加载最小必要的内部 subskill 或参考材料；
4. 产出用户请求的交付物；
5. 审计完成度和缺失证据；
6. 推荐下一阶段，或回到真正阻塞可信度的阶段。

这也是 YanFlow 的实用气质：它不是一次性的写作助手，而更像一个研究项目协调者。

### 研究管线

```mermaid
flowchart LR
  A["01 设计"] --> B["02 文献"]
  B --> C["03 数据"]
  C --> D["04 写作"]
  D --> E["05 润色"]
  E --> F["06 核查"]
  F --> G["07 审稿回复"]
  G --> H["08 展示"]
  H --> F
  H --> G
```

| 阶段 | 作用 | 典型输出 |
| --- | --- | --- |
| `01-design` | 把兴趣、粗略想法或方法不确定性转化为研究问题和可执行计划。 | 研究契约、假设、贡献声明、方法计划、可行性和风险说明。 |
| `02-literature` | 检索、筛选、阅读、抽取并综合学术证据。 | 检索策略、证据矩阵、论文卡片、研究缺口、SOTA 地图。 |
| `03-data` | 规划并执行数据获取、清洗、探索性分析、建模、稳健性检查和图表工作。 | 清洗计划、分析报告、结果论断、图表、可复现性说明。 |
| `04-writing` | 基于已有证据构建论文各部分。 | 标题、摘要、引言、相关工作、方法、结果、讨论、引用支持库、重写矩阵。 |
| `05-polishing` | 在不悄悄改变科学内容的前提下润色稳定文本。 | 行文修改、去 AI 腔、学术人味化、风险修改提醒。 |
| `06-verification` | 审计论点、引用、结果、统计、证明、数据/代码可用性和可复现性。 | 核查表、阻塞清单、引用审计、结果一致性报告。 |
| `07-review-response` | 模拟同行评审、拆解审稿意见、规划修订并起草回复。 | 意见追踪表、回复策略、逐点回复、修订清单。 |
| `08-presentation` | 把已核查的研究成果转化为幻灯片、海报、讲稿和视觉叙事。 | 幻灯片表、PPT/海报计划、讲稿、展示质量检查。 |

### 工作方式

YanFlow 会从用户请求和已有材料出发，路由到一个主阶段：

- 粗略选题、proposal、研究策略或方法不确定性 -> `01-design`
- 论文、相关工作、SOTA、证据、目标场景研究 -> `02-literature`
- 数据、代码、结果、模型、图、表 -> `03-data`
- 论文段落、重写、基于材料写作、引用支持 -> `04-writing`
- 稳定文本、copy-editing、人味化、去 AI 腔 -> `05-polishing`
- 论点/引用/结果/统计/数据/代码审计 -> `06-verification`
- 同行评审、rebuttal、审稿回复、修订计划 -> `07-review-response`
- 幻灯片、海报、PPTX、答辩 deck、视觉叙事 -> `08-presentation`

如果多个阶段同时适用，YanFlow 会选择最早阻塞目标交付物的阶段。这对学术工作尤其重要，因为一段文字即使被润色得很好，只要证据链缺失，仍然是不可靠的。

### 输出契约

每次实质性回答会先给出用户请求的产物，然后附上简洁的项目阶段审计：

```text
Completed: ...
Current: ...
Not done / missing: ...
Next: ...
```

这个审计是系统的心跳。它让研究状态保持可见，也防止智能体夸大完成度。

### 示例提示词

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

### 仓库结构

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

每个 `STAGE.md` 都包含对应阶段原本的根 skill，并在需要更细粒度任务行为时指向内部的 `references/subskills/**/SOURCE_SKILL.md` 文件。

### 安装

把这个文件夹复制到 Codex skills 目录：

```bash
cp -R yanflow ~/.codex/skills/research-workflow
```

然后用入口名调用 skill：

```text
Use research-workflow to identify my current research stage and move the project forward.
```

### 扩展指南

添加新能力时：

1. 判断它属于哪个研究阶段；
2. 把源材料放到该阶段的 `references/subskills/` 下；
3. 更新该阶段的 `Subskills`、`Workflow` 和 `Output` 部分；
4. 保持根路由器专注于阶段选择，而不是塞入具体任务细节；
5. 保留项目阶段审计契约。

如果要添加第九阶段，需要更新根 `SKILL.md`，新增 `references/stages/09-*/STAGE.md`，并定义从第八阶段流向新阶段的交接规则。

### 开源说明

YanFlow 结合了原创编排文件和打包参考材料。除非某个文件或目录另有说明，原创的 YanFlow 路由协议、阶段契约和仓库级文档均以 MIT License 发布。

推荐公开发布的是 **YanFlow core distribution**：根 skill 文件、阶段契约、阶段级 `SOURCE_SKILL.md` 文件，以及 YanFlow 自有的辅助参考和脚本。`references/source/**` 下的深层打包材料在重新分发前需要单独审阅。

部分嵌套参考包可能带有自己的许可证或再分发限制。在重新发布、重新授权或打包完整分发版之前，请先阅读 `THIRD_PARTY_NOTICES.md`。

### 许可证

YanFlow 原创材料采用 MIT License。第三方材料仍然遵循其原始许可证和声明。

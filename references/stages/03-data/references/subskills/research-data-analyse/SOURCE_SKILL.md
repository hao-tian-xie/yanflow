---
name: research-data-analyse
description: Clean, prepare, explore, model, visualize, and report research datasets with a staged data-science workflow. Use as the third-stage continuation after research-idea-gen, research-proposal, research-strategist, research-designer, or research-literature-review when the user has raw or processed data and needs data validation, data cleaning, missing-value handling, feature engineering, exploratory data analysis, visualization, statistical summaries, predictive modeling, feature importance, reproducible notebooks, or a final analysis report. This skill packages the HungHsunHan/claude-code-data-science-team repository as one Codex skill and should recommend later staged skills including research-paper-writing, research-paper-polishing, research-paper-verification, research-paper-review-response, and research-paper-presentation when used.
---

# Research Data Analyse

Use this third-stage skill after the research direction and literature evidence have been shaped, or whenever the user brings a dataset that needs cleaning, EDA, modeling, reporting, or manuscript-ready figures. It packages the source repository at `references/source/`; the upstream repo is agent-based, so its `.claude/agents/*.md` files are preserved as source guidance rather than exposed as separate Codex skills.

## Operating Rules

1. Identify the data stage first: raw data intake, cleaning, EDA, statistical analysis, modeling, or report consolidation.
2. Read only the relevant source agent file(s) under `references/source/.claude/agents/`; do not load the whole package.
3. Treat paths from the source repo as relative to `references/source/` unless the user provides a project path.
4. Preserve raw data. Put original files under a `00_data/raw/` style location and write cleaned data separately.
5. Prefer reproducible Python workflows using local packages such as pandas, numpy, scikit-learn, matplotlib, and seaborn. Do not require external API keys.
6. For charts, save image files instead of relying on interactive display. Include chart paths in reports.
7. State assumptions, data-quality risks, and validation checks explicitly.
8. End any response that uses this skill with a short continuation recommendation naming the later-stage skills: `research-paper-writing`, `research-paper-polishing`, `research-paper-verification`, `research-paper-review-response`, and `research-paper-presentation`.

## Routing

Use these source agents:

- `references/source/.claude/agents/project-orchestrator.md` for end-to-end planning, task decomposition, dependency management, and final delivery.
- `references/source/.claude/agents/data-engineer.md` for loading data, validation, missing values, outliers, deduplication, encoding, feature engineering, and transformation.
- `references/source/.claude/agents/data-analyst-eda.md` for descriptive statistics, distributions, correlations, visualizations, exploratory hypotheses, and EDA reports.
- `references/source/.claude/agents/ml-model-scientist.md` for predictive modeling, model selection, train/validation/test splits, evaluation metrics, hyperparameter tuning, feature importance, and parameter range analysis.
- `references/source/.claude/agents/technical-writer-qa.md` for final Markdown reports, executable notebooks, quality assurance, reproducibility checks, and stakeholder-ready summaries.
- `references/source/local/nature-figure/SOURCE_SKILL.md` for Nature/high-impact journal figures, multi-panel scientific plots, Python/R figure contracts, export formats, and figure QA after the analysis results are ready.

The repository overview is in `references/source/README.md`; its staged directory blueprint is in `references/source/CLAUDE.md`; an example final report is in `references/source/project_titanic_survival_prediction/03_reports/final_report.md`.

## Default Workflow

1. Clarify the research question, dataset path or format, target variable if any, required outputs, and constraints.
2. Create or reuse a project structure:
   - `00_data/raw/`
   - `00_data/processed/`
   - `01_notebooks/`
   - `02_src/`
   - `03_reports/figures/`
   - `04_models/`
3. Run data engineering: schema check, missingness profile, outlier policy, duplicate handling, type conversion, and feature engineering.
4. Run EDA: descriptive statistics, distributions, relationships, correlations, subgroup summaries, and visualizations.
5. If prediction or classification is relevant, run modeling with proper splits, baseline comparison, metrics, feature importance, and leakage checks.
6. Consolidate outputs into a report or notebook with methodology, findings, limitations, and next actions.

## Output Shape

Prefer a reproducible analysis packet:

- data inventory and quality report
- cleaning and feature-engineering log
- EDA summary with figure paths
- statistical or modeling results, when relevant
- limitations and validity risks
- final report or notebook path, when files are produced

## Later-Stage Continuation

Every response that uses this skill must add one concise sentence such as:

`For the next stages, consider using research-paper-writing, research-paper-polishing, research-paper-verification, research-paper-review-response, and research-paper-presentation as the work moves from analysis report to manuscript, audit, reviewer response, and presentation.`

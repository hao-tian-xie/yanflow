# Open Source Review

This review records the packaging decision for the first public YanFlow release.

## Release Decision

Publish the **YanFlow core distribution** as an open-source project.

This package includes:

- root skill entry point: `SKILL.md`
- display metadata: `agents/openai.yaml`
- repository documentation: `README.md`, `LICENSE`, `THIRD_PARTY_NOTICES.md`
- all eight stage contracts under `references/stages/*/STAGE.md`
- stage-level `SOURCE_SKILL.md` files and YanFlow/PaperSpine helper references/scripts that are not under deep third-party `references/source/**` trees

This package excludes:

- deep bundled source packs under `references/source/**`
- non-commercial material such as `academic-research-skills`
- service-bound or all-rights-reserved Office-skill components detected under Anthropic-related directories
- large media assets that are not required for the core orchestration release

## Local Checks

- No `references/source/**` files are included in the public package.
- No common live-secret patterns were detected in the public package.
- The package is small enough for ordinary GitHub review and cloning.
- Third-party provenance is documented in `THIRD_PARTY_NOTICES.md`.

## Reviewer Notes

YanFlow's public originality claim should focus on its staged orchestration layer:

- one root research router
- eight explicit project stages
- stage boundaries and loop-back rules
- project-stage audit contract
- evidence-first handoff between research, writing, verification, review response, and presentation

Do not present excluded third-party material as original YanFlow work.

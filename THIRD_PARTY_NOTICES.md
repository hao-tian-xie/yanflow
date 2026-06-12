# Third-Party Notices

YanFlow is an original staged research-workflow orchestration layer. The root
router, stage contracts, repository documentation, and release packaging are
licensed under the project license unless a file or directory says otherwise.

The local development tree may include bundled reference packs that keep their
own notices. Those materials are not automatically relicensed as YanFlow
original work.

## Included Third-Party Material

The following bundled sources were detected with permissive MIT-style licenses
in the local tree and should retain their own license files when redistributed:

- `research-literature-review` source material, MIT, Research Superpowers Contributors.
- `academic-paper-skills` source material, MIT, Li Shixiong.
- `research-strategist` source material, MIT, Li Shixiong.
- `research-designer` source material, MIT, poemswe.
- `data-wise-claude-plugins` source material, MIT, Data-Wise.
- `scientific-agent-skills` source material, MIT, K-Dense Inc., except nested components with separate notices.
- `humanizer_academic` source material, MIT, Kentaro Matsui, based on `blader/humanizer`.
- `skill-deslop` source material, MIT, Stephen D. Turner.

## Material Not Treated As Open-Source YanFlow Content

Some local reference directories are not suitable for a clean MIT open-source
release without separate review or permission. In the public release package,
exclude or keep separate any material with non-commercial, service-bound, or
all-rights-reserved terms, including:

- `academic-research-skills`, detected as Creative Commons Attribution-
  NonCommercial 4.0 International.
- Anthropic Office-skill components under `scientific-agent-skills/scientific-skills`
  such as `docx`, `pdf`, `pptx`, and `xlsx`, detected with service-agreement or
  all-rights-reserved notices.

## Release Guidance

Before publishing a full repository:

1. keep all third-party license files with the material they cover;
2. do not describe third-party prompt packs, scripts, examples, or assets as
   original YanFlow work;
3. exclude non-open-source or service-bound components from a MIT public
   release unless explicit permission exists;
4. run a secret scan before pushing.

This notice is not legal advice. It is a provenance and packaging note for
maintainers.

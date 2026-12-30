# Muse Adapter

The canonical skill (`SKILL.md` at repository root) keeps YAML frontmatter as required by the open Agent Skills standard (compatible with Claude and Gemini).

To install on **Muse**:
1. Create a `focus_jury_orchestrator/` directory.
2. Copy `adapters/muse/skill.yaml` into it.
3. Copy the root `SKILL.md` **removing the top YAML frontmatter block** (`--- ... ---`).
4. Copy the `references/` folder into `focus_jury_orchestrator/`.

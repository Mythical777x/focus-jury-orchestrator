# focus-jury-orchestrator (v2)

A universal Markdown skill for orchestrating AI projects with strict focus, project-scoped context, automatic skill mapping, and independent auditing by a **three-role Jury** (Prosecution, Defense, and Judge).

## Key Features
* **Explicit activation (`/focus`):** tracks project state with a `CEO [FOCUS: PHASE X]` canary prefix.
* **Project-scoped context:** excludes unrelated external memory by default; only asks to pull relevant snippets from past chats after Phase 1 approval.
* **Smart skill mapping:** inventories installed skills first and suggests external GitHub repositories only for real gaps.
* **Independent Jury:** strict Prosecution (evidence, impact, severity, suggested fix), evidence-based Defense, and a Judge issuing clear verdicts (`BLOCKED`, `CONDITIONAL PASS`, `PASS`).
* **Full criteria control:** add, list (including Prosecution criteria), and remove rules via `/focus criteria`.

## Commands
* `/focus "<project>"` — Starts Phase 1 (Planning).
* `/focus criteria add <criterion>` — Adds a custom Jury criterion in Phase 2.
* `/focus criteria list` — Lists all active criteria (user + Prosecution).
* `/focus criteria remove <id or name>` — Removes any active criterion.
* `/focus status` — Shows current phase, rework rounds used, and active criteria.
* `/focus pause` / `/focus resume` — Freezes and resumes for low-token micro-adjustments.
* `/focus off` — Emergency exit: aborts the session and clears state.

## Compatibility
* **Claude / Gemini:** use the root `SKILL.md` directly (open Agent Skills standard with YAML frontmatter).
* **Muse:** follow the installation steps in `adapters/muse/README.md`.
* **ChatGPT:** compatible via manual instructions; a dedicated adapter can be added if needed.

## Repository Structure
```text
focus-jury-orchestrator/
├── SKILL.md                  # Canonical universal skill (Claude & Gemini)
├── README.md
├── LICENSE
├── references/
│   ├── jury-rubric.md        # Jury roles, rules & verdicts
│   └── report-template.md    # Mandatory final report template
└── adapters/
    └── muse/
        ├── skill.yaml        # Muse metadata
        └── README.md         # Muse install instructions

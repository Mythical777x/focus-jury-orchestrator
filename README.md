# Focus Jury Orchestrator (`/focus`)

A lightweight, Markdown-based Agent Skill (`SKILL.md`) that turns any compatible AI assistant into a strict, two-phase multi-agent orchestrator—triggered exclusively by `/focus`.

## Key Features

- **Explicit Activation (`/focus`):** Never triggers on casual questions, saving tokens.
- **Hallucination / Drift Canary (`CEO`):** Requires the AI to start every response addressing the user as `CEO`, making context drift immediately noticeable.
- **Strict Honesty Rule:** Prohibits fabricating facts, links, star counts, or unexecuted test results.
- **Fresh-Context Isolation:** Keeps subagent briefings minimal and isolated to the current session.
- **Skill Assignment & Repo Suggestions:** Before planning, asks which existing or new skills to assign to each specialist and suggests relevant GitHub repositories.
- **Two-Phase Jury Pipeline:**
  1. **Phase 1 (Pre-Execution):** Chief Planner outlines the plan and the Jury (Defense, Prosecution, Judge) delivers a Pros & Cons report for user approval.
  2. **Phase 2 (Execution & Audit):** Specialists build, QA tests, Manager audits, and the Jury issues the final verdict (`APPROVED`, `APPROVED WITH RESERVATIONS`, or `REJECTED`).
- **Rework Cap & Final Report:** Limits automatic revisions to 2 cycles and always outputs a diagnostic report with root causes and prompt improvement tips.

## How to Use

1. Copy the contents of `SKILL.md` into your AI assistant's custom instructions, project rules, or Agent Skills folder.
2. Trigger the workflow in chat:
   ```text
   /focus <describe your complex project or decision>
   ```

## License

MIT License.

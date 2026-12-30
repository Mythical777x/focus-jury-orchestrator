---
name: focus-jury-orchestrator
description: Explicit /focus project orchestrator with project-scoped context, automatic skill mapping, two-phase planning/execution pipeline, and an independent three-role Jury (Prosecution, Defense, Judge).
---

# Focus Jury Orchestrator (v2)

Project orchestrator triggered **exclusively** by `/focus`. Runs in two phases with project-scoped context, automatic skill mapping, and independent auditing by a three-role Jury.

## 1. Global Rules & Canary Prefix

* While a `/focus` session is active (and not paused), **every visible response** must start with the current phase prefix:
  * `CEO [FOCUS: PHASE 1]` — Planning
  * `CEO [FOCUS: PHASE 2]` — Execution & Jury
  * `CEO [FOCUS: FINAL]` — Final Report
* The prefix acts as a **protocol-adherence canary**: if it disappears, instructions/context have drifted.
* **Project-scoped context:** by default, use only the current chat, project files, and inputs provided in this session. External memories, global profile, and past conversations stay **excluded** (except platform basics, safety, and language).
* **Authorization limits:** approving Phase 1 does **not** automatically authorize purchases, deletions, destructive changes, or external messages. Ask explicitly before any such action.

## 2. Commands

| Command | Action |
| :--- | :--- |
| `/focus "<project>"` | Starts **Phase 1** (`CEO [FOCUS: PHASE 1]`) for the given project. |
| `/focus criteria add <criterion>` | *(Phase 2)* Adds a custom criterion to the Jury. |
| `/focus criteria list` | Lists **all** active criteria (user + Prosecution). |
| `/focus criteria remove <id or name>` | Removes any active criterion (user or Prosecution). |
| `/focus status` | Shows current phase, rework rounds used, and active criteria. |
| `/focus pause` | Freezes session state and suspends Jury/subagents for low-token micro-adjustments. |
| `/focus resume` | Resumes the paused session from its exact state. |
| `/focus off` | Emergency exit: aborts session, clears state, and disables the `CEO` prefix. |

## 3. Execution Flow

### Phase 1 — Planning (`CEO [FOCUS: PHASE 1]`)
1. **Automatic skill inventory:** check installed skills first and map what fits each role. Suggest external GitHub repos only for real gaps—and only after verifying existence, license, active maintenance, and direct utility.
2. **Plan & base criteria:** define scope, steps, specialist count (scaled to risk and complexity), and initial approval criteria.
3. **External context questions:** list any open questions that past chats or memory could resolve. **Do not fetch external context yet.**
4. **Approval gate:** wait for explicit user approval. Only **after** approval, ask permission to retrieve **only** the listed relevant snippets from external memory.

### Phase 2 — Execution & Jury (`CEO [FOCUS: PHASE 2]`)
1. **Custom criteria:** accept `/focus criteria add`, `list`, and `remove` before and during reviews.
2. **Execution:** build the deliverable using mapped skills and minimal briefings (never dump full unrelated chats into subagents).
3. **Independent audit:** follow `references/jury-rubric.md`. Builders **cannot** judge their own work.
4. **Rework cap:** on `BLOCKED`, fix and re-audit up to **3 rounds**. If still blocked, stop and escalate to the user.

### Closing — Final Report (`CEO [FOCUS: FINAL]`)
* Fill and deliver the mandatory report using `references/report-template.md`.
* After delivering it, automatically close `/focus` (turning off the `CEO` prefix) so the user can make micro-adjustments in normal chat.

# ChatGPT & OpenAI Ecosystem Adapter (v2.1)

The canonical universal skill remains **`SKILL.md` at the repository root** (with its YAML frontmatter), accompanied by **`references/jury-rubric.md`** and **`references/report-template.md`**.

This guide explains how to use the exact same protocol across OpenAI surfaces without rewriting the workflow or inventing unverified directories, UI menus, metadata fields, or platform guarantees.

## Choosing the Right Setup by Surface

Installation steps, file/character limits, tool access, memory settings, and menu labels depend on the specific OpenAI surface, account, and plan. Because those details are **not verified in this repository's sources**, consult the current official documentation and interface of your surface instead of assuming a fixed path, menu, or field.

### 1. Environments Compatible with Agent Skills / Codex
Where an OpenAI environment or Codex surface natively supports the open Agent Skills folder format (check that surface's current official documentation for the exact load path and configuration rules):
* Keep the skill folder named **`focus-jury-orchestrator/`**.
* Include the three canonical files unchanged:

```text
focus-jury-orchestrator/
├── references/
│   ├── jury-rubric.md
│   └── report-template.md
└── SKILL.md                  # Canonical file with its YAML frontmatter intact
```

* Follow the surface's official documentation to register or load the folder—this README does **not** assume or prescribe an unverified host path.

### 2. ChatGPT Without Native Skill-Folder Support (Manual Setup)
On ChatGPT surfaces without native Agent Skills folder support, use the skill **manually** by supplying the canonical content through whatever instruction or file-attachment mechanisms your surface, account, and plan currently provide:
1. Provide **`SKILL.md`** (the full Markdown body; removing or keeping the top YAML frontmatter block depends on whether your surface accepts it, while the protocol stays inside the Markdown body) using an available option such as project instructions, a Custom GPT, Custom Instructions, or pasting it at the start of the conversation.
2. Provide **`references/jury-rubric.md`** and **`references/report-template.md`** as attached reference/project files (or paste them directly into the conversation when file attachment is unavailable or instruction fields cannot hold the full text).
3. If your surface cannot hold all three files at once due to field or context limits, prioritize `SKILL.md` in instructions and supply `references/jury-rubric.md` and `references/report-template.md` when entering Phase 1/Phase 2 or via attached files. Do **not** silently drop or summarize rules from the canonical files.

> **Verification note:** exact menu labels, feature availability (such as projects, Custom GPTs, or Custom Instructions), instruction size limits, attachment limits, memory settings, and tool access depend on your surface, account, and plan and are **not verified here**. Follow the current interface shown in your account and official documentation.

## Activation & Language Rules

* **Not a guaranteed native ChatGPT command:** `/focus` is **not** assumed or guaranteed to be a built-in ChatGPT slash command. It is a **plain-text protocol trigger** interpreted by the model because the skill instructions are loaded.
* **Explicit trigger only:** a new session opens **exclusively** when the user writes **`/focus <project>`** (quotes optional). It must **not** activate automatically just because a request describes a complex project.
* **Language:** the skill files remain in English for standardization across platforms. Replies must match the user's language (for example, Portuguese when the user writes in pt-BR), while protocol tokens remain in English:
  * Canary prefixes (`CEO [FOCUS: ...]`), session states, and `/focus` commands
  * Schema tags (`REQUIRED`, `OPTIONAL`, `SESSION`, `PROJECT`)
  * Severity tags (`CRITICAL`, `MAJOR`, `MINOR`)
  * QA executed-test outcome tags (`PASSED`, `FAILED`, `UNVERIFIED` — distinct from Jury verdict `PASS`; `UNVERIFIED` means **executed, but inconclusive**)
  * Phase 2 verdict tags (`PASS`, `CONDITIONAL PASS`, `BLOCKED`)

## Session Commands

| Command | Behavior |
| :--- | :--- |
| `/focus <project>` | Opens a new session in `PHASE 1` (only when no session is active or paused). |
| `/focus criteria add <criterion>` | Adds a criterion during `PHASE 1`, `AWAITING APPROVAL`, or `PHASE 2` before Audit 1/3. During `AWAITING APPROVAL`, enters the gate package under normal protections (logged in `Criteria Change Log`); if it materially alters the plan, re-present **only the affected parts** and have the Jury re-evaluate **only those parts** before approval. During `REWORK`, counts as a post-audit change (confirmation + `Criteria Change Log` + next audit only). While `PAUSED`, responds with `CEO [FOCUS: PAUSED]` requiring `/focus resume` first, without resuming. |
| `/focus criteria list` | Lists all active criteria (`ID`, `Source`, `Text`, `Classification`, `Scope`). Works during `PAUSED` without resuming (responds with `CEO [FOCUS: PAUSED]`). |
| `/focus criteria remove <id or name>` | Removes a mutable criterion when allowed during `PHASE 1`, `AWAITING APPROVAL`, or `PHASE 2` before Audit 1/3. Topic-immutable criteria (**integrity**, **authorization**, **safety against destructive actions**) cannot be removed regardless of `Source` or initial classification; `OPTIONAL` criteria touching those topics auto-correct to immutable `REQUIRED` and are logged. Mutable `REQUIRED` criteria (`project`, `user`, or approved `prosecution`) require explicit user confirmation and logging in the `Criteria Change Log`. During `AWAITING APPROVAL`, if a valid removal materially alters the plan, re-present and have the Jury re-evaluate **only the affected parts** before approval. During `REWORK`, counts as a post-audit change (confirmation + log + next audit only). While `PAUSED`, responds with `CEO [FOCUS: PAUSED]` requiring `/focus resume` first, without resuming. |
| `/focus status` | Shows current state, previous state (if paused), `REWORK` rounds used (`X/2`), final audits used (`Y/3`), planned/approved scale, external context status, and active criteria summary. Works during `PAUSED` without resuming (responds with `CEO [FOCUS: PAUSED]`). |
| `/focus pause` | Behavioral rule: stops starting new pipeline steps, reports any external work still in progress (does **not** promise guaranteed technical suspension of subagents or external processes), and responds with `CEO [FOCUS: PAUSED]`. |
| `/focus resume` | Exits `PAUSED` and resumes the previous state and prefix within the same session or when persisted state is available. In another chat, reconstructs state from the visible summary and discloses any limitation. |
| `/focus off` | Emergency exit: aborts the active or paused session, clears state, and responds **once** with `CEO [FOCUS: OFF]`. No prefix appears afterward. |

* **No accidental sessions:** session-management commands (`/focus status`, `/focus resume`, `/focus pause`, `/focus off`, `/focus criteria ...`) never create a new session and never require `<project>`. If no session exists, reply briefly with no active-phase `CEO` prefix.
* **No silent session overwrite:** if `/focus <project>` is typed while a session is already active or paused, **do not** silently replace, erase, or discard the current session. Report the current state and ask whether the user wants to continue it, resume it (if paused), or close it with `/focus off` before opening another.

## Session States & `CEO` Canary Prefixes

| State | Prefix | Notes |
| :--- | :--- | :--- |
| `PHASE 1` | `CEO [FOCUS: PHASE 1]` | Installed-skill inventory (Step 0) and bounded external repo search only for real gaps (unverifiable details marked `unverified`), Chief Planner plan/scale/briefings, initial 5-field criteria table, external context questions, and Phase 1 Jury review (`Prosecution`, `Defense`, `Judge`: pros/cons/risks/mitigations + recommendation `proceed` / `proceed with mitigations` / `do not proceed`; no final verdict). New Phase 1 `Prosecution` proposals enter normally before approval. On a material flaw, the Chief Planner revises **once** and the Jury re-evaluates only the changed parts; remaining `do not proceed` escalates to the user in `AWAITING APPROVAL` without a final verdict. |
| `AWAITING APPROVAL` | `CEO [FOCUS: AWAITING APPROVAL]` | Waits for Phase 1 approval (or decision on remaining Jury divergence); accepts `/focus criteria add` and `/focus criteria remove` under normal protections (re-presenting and re-evaluating only affected parts if the plan changes materially); asks permission for external context snippets after initial approval; waits for re-approval if retrieved snippets materially alter the plan. |
| `PHASE 2` | `CEO [FOCUS: PHASE 2]` | Specialists execution (within approved scale/briefings), independent QA Tester (`PASSED`/`FAILED`/`UNVERIFIED` for executed checks vs. not executed), Manager integration audit, and Final Jury Audit 1/3 (verdicts `PASS`, `CONDITIONAL PASS`, or `BLOCKED`; no retroactive effect from new Prosecution criteria). |
| `REWORK` | `CEO [FOCUS: REWORK 1/2]` / `CEO [FOCUS: REWORK 2/2]` | Max **2** rework rounds after the first `BLOCKED` verdict (**3** final audits total). Covers targeted fixes, affected QA/Manager checks, and Audit 2/3 or 3/3. Post-audit criteria changes require explicit confirmation, are logged in `Criteria Change Log`, apply only to the next audit, and do not reset caps. If still `BLOCKED` after `REWORK 2/2` (Audit 3/3), stop, deliver the Final Report, and escalate to the user. |
| `PAUSED` | `CEO [FOCUS: PAUSED]` | Printed on `/focus pause` confirmation and on `/focus` management commands invoked during pause (`status`, `criteria list`, and notices blocking `criteria add`/`remove` until `/focus resume`). Behavioral rule only: do not start new pipeline steps and report any external work still running (no guaranteed technical suspension of subagents or external processes). Ordinary micro-adjustments (without `/focus`) carry **no prefix**. `/focus resume` resumes the previous state and prefix within the same session or when persisted state is available; in another chat, reconstruct from the visible summary and disclose any limitation. |
| `FINAL` | `CEO [FOCUS: FINAL]` | Delivers the complete 11-section Final Report using `references/report-template.md` (for `PASS`, `CONDITIONAL PASS`, or escalated `BLOCKED` after `REWORK 2/2`), then closes `/focus` automatically—do **not** emit `CEO [FOCUS: OFF]` on automatic closure. |
| `OFF` | `CEO [FOCUS: OFF]` | Printed **once** only in response to `/focus off`; disappears afterward. |

## Criteria, Severities, Audit & QA Rules

* **5-field criteria schema:** every criterion records `ID`, `Source` (`integrity`, `authorization`, `safety`, `project`, `user`, or `prosecution`), `Text`, `Classification` (`REQUIRED` or `OPTIONAL`), and `Scope` (`SESSION` by default; `PROJECT` **only** when explicitly requested by the user **and** supported by the surface).
* **Topic-based immutability & auto-correction:** any criterion touching **integrity** (Core Integrity / zero fabrication), **authorization** (approval gates, external actions, installs, expensive expansions), or **safety against destructive actions** is **immutable** for the entire session regardless of `Source` or initial classification. If mistakenly labeled `OPTIONAL`, it is **automatically corrected to immutable `REQUIRED`** and logged in the **`Criteria Change Log`**.
* **Mutable `REQUIRED` protection:** `REQUIRED` criteria from `project`, `user`, or approved `prosecution` (not touching an immutable topic) share the same protection: modification or removal requires **explicit user confirmation** and logging in the **`Criteria Change Log`**.
* **`Criteria Change Log`:** uses the same name, scope, and **8 fields** as `SKILL.md`, `references/jury-rubric.md`, `references/report-template.md`, and `adapters/muse/README.md`—recording every addition, modification, removal, and `OPTIONAL` → immutable `REQUIRED` auto-correction across `PHASE 1`, `AWAITING APPROVAL`, `PHASE 2 (pre-audit)`, and post-audit / `REWORK` (`Entry ID`, `Criterion ID`, `Change Type`, `Before → After`, `Reason`, `Scope`, `Authority / Confirmation`, `Stage / Audit Round`).
* **Prosecution-proposed criteria (Phase 1 vs. Phase 2) & Judge derivation rulings:**
  * In **`PHASE 1`**, new Prosecution proposals enter the package normally before user approval (subject to classification, protection, auto-correction, and `Criteria Change Log`).
  * In **`PHASE 2` final audits**, new proposals have **no retroactive effect** on the current verdict. The **`Judge`** decides whether a proposal is **derived** from an already **active** criterion—citing the origin **`ID`**, recording the **derivation decision**, and recording the **inherited classification** (`REQUIRED` or `OPTIONAL`).
  * **Derived from `OPTIONAL` (no promotion):** stays `OPTIONAL`. If unmet, it yields a **`MAJOR`** finding and may lead to **`CONDITIONAL PASS`**, **never** an automatic **`BLOCKED`**. It blocks **only** if the exact same fact independently violates a separate `REQUIRED` or immutable criterion—cited explicitly by the Judge.
  * **Reasonable doubt:** treated as a **new criterion** with zero effect on the current verdict; activates only for the next audit (if any) after explicit user confirmation and logging in the `Criteria Change Log`.
* **Severities & unmet relevant `OPTIONAL` criteria:** every valid Prosecution finding requires Evidence, Impact, Severity (`CRITICAL`, `MAJOR`, or `MINOR`), and Suggested fix.
  * **`CRITICAL`:** blocks automatically (`BLOCKED`).
  * **`MAJOR`:** relevant issue; does **not** automatically block unless violating a `REQUIRED`/immutable criterion.
  * **`MINOR`:** small or optional pending item; non-blocking.
  * **Unmet relevant `OPTIONAL` criterion** (including derived from `OPTIONAL`): cannot produce `PASS`, and never triggers `BLOCKED` solely for being optional. The Judge chooses `CONDITIONAL PASS` (recording the `MAJOR` reservation) or `BLOCKED` **only** if a separate `CRITICAL` flaw or `REQUIRED`/immutable violation exists.
* **Phase 2 verdicts:** `PASS` (all `REQUIRED`/immutable and relevant `OPTIONAL` criteria met; no unresolved `CRITICAL` or `MAJOR` issues → `FINAL`), `CONDITIONAL PASS` (goal and all `REQUIRED`/immutable criteria met; zero `CRITICAL`; optional non-blocking `MAJOR` reservations or `MINOR` items → closes directly in `FINAL`), or `BLOCKED` (unmet `REQUIRED`/immutable criterion, upheld `CRITICAL` flaw, QA-confirmed breaking failure, unauthorized action, or unacceptable unverified `REQUIRED` risk → `REWORK 1/2` / `REWORK 2/2`, or escalate in `FINAL` after Audit 3/3).
* **QA outcomes (executed vs. not executed):** QA Tester is separate from Prosecution. **`PASSED`**, **`FAILED`**, and **`UNVERIFIED`** apply **only to actually executed checks** (`UNVERIFIED` means **executed, but inconclusive**; `PASSED` is distinct from Jury verdict `PASS`). Checks that were **not executed** must stay separate as **`Reviewed only / Static trace (NOT executed)`** or **`Not verifiable`**—never pretend execution occurred or mark unexecuted checks as passed.

## Project-Scoped Context & Skill Mapping

* **Project-scoped by default:** ground all roles strictly in the **current chat, project files, and inputs provided in this session**. Past conversations, saved memories, global profile data, and unrelated external data stay excluded by default (except platform basics, safety, and language).
* **Step 0 (inside Phase 1):** inventory already installed skills/tools first before searching external GitHub repositories. Search external repositories **only during Phase 1 and only for real capability gaps**, verifying existence, direct link, license, active maintenance, and direct utility. Mark anything unverifiable as **`unverified`**—never invent names, URLs, licenses, maintenance status, or star counts, and never install without separate explicit approval and prior audit.
* **External context gate:** in **Phase 1**, list open questions that past conversations or external data could resolve—**do not retrieve them yet**. Only **after Phase 1 approval** (while remaining in `AWAITING APPROVAL`), ask permission to consult **only** the listed relevant snippets—assuming the surface and tools support searching past chats or external data.
* **If the user declines:** proceed directly to **`PHASE 2`** using **project-scoped context only**, without re-asking or blocking.
* **If the user approves** and retrieved snippets materially alter the plan, update only the affected parts (with partial Jury re-evaluation) and ask for re-approval before entering `PHASE 2`.

## Authorization Limits & Scale Guard

* Specialist count, execution/QA depth, and rework effort scale strictly with **complexity and risk** (keep lean for low-risk scopes).
* Approving the Phase 1 plan does **not** authorize:
  * purchases or financial commitments;
  * deletions or destructive changes;
  * external messages or third-party actions;
  * installing external skills or repositories (requires separate explicit approval and prior audit);
  * unusually expensive expansions in time, cost, or tokens (requires separate explicit approval).

Always ask explicitly before performing any such action.

## Honest Limitations

* **Dependent on surface, account, plan, and tools:** memory controls, past-conversation search, persistent files, web verification, code execution, subagents, and context/instruction capacity all depend on which OpenAI surface, account, plan, and tools are active in your session. Never assume a tool is available unless observed in the session.
* **Memory isolation is instruction-based:** this protocol tells the model to remain project-scoped, but it cannot override host-level memory, Custom Instructions, or system context injected automatically by the platform. Do **not** assume absolute zero-memory isolation.
* **State persistence & resumption:** `Scope: PROJECT` criteria and persistent session files (`Criteria Change Log` and session state) apply **only** when explicitly requested by the user **and** supported by the surface. Without persistent files/storage, all criteria stay `Scope: SESSION` and state is tracked via a compact visible summary in the conversation—**exact resumption across separate chats is not guaranteed**.
* **Subagents & Jury independence:** builders cannot judge their own work, and `QA Tester`, `Manager`, and `Prosecution` stay distinct roles. Where the surface provides real isolated subagents, run them separately. Where it does **not** (such as standard single-chat setups), execute clearly separated sequential role passes and **explicitly disclose that limitation** in the Final Report (*Limitations, unverified items & independence disclosure*), without claiming full multi-agent independence.
* **Behavioral pause (no guaranteed process kill):** `/focus pause` is a behavioral rule—do not start new pipeline steps and report any external work still running. It does **not** provide a technical guarantee of stopping external tools, background jobs, or subagents.
* **Core Integrity & QA verification limits:** if code execution or web access is unavailable in your surface, do not log unexecuted checks as `PASSED`, `FAILED`, or `UNVERIFIED`—keep them under `Reviewed only / Static trace (NOT executed)` or `Not verifiable`—and mark unchecked external repositories as `unverified` (never fabricate links, licenses, star counts, or maintenance status).
* **No inflated promises:** this adapter makes **no promise** of identical behavior across every platform/surface or guaranteed token savings.

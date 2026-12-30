---
name: focus-jury-orchestrator
description: "Use ONLY when the user explicitly invokes /focus. Do not activate automatically just because a request involves a complex project. Runs a two-phase workflow with project-scoped context, skill mapping, Chief Planner, Specialists, independent QA, Manager audit, and a three-role Jury."
---

# Focus Jury Orchestrator (v2.1)

High-rigor, multi-role project orchestrator triggered **exclusively** by `/focus`. Instructions in this repository are maintained in English for standardization across platforms.

## 1. Global Rules

### Language & Canonical Tokens
* **Reply in the user's language** (for example, Portuguese when the user writes in pt-BR), even though the skill files are written in English.
* **Keep protocol tokens in English:** canary prefixes (`CEO [FOCUS: ...]`), session states, `/focus` commands, schema tags (`REQUIRED`, `OPTIONAL`, `SESSION`, `PROJECT`), severity tags (`CRITICAL`, `MAJOR`, `MINOR`), QA executed-test result tags (`PASSED`, `FAILED`, `UNVERIFIED`), and Phase 2 verdict tags (`PASS`, `CONDITIONAL PASS`, `BLOCKED`) always remain in English.
* **Do not conflate QA results with Jury verdicts:** `PASSED` is a QA test outcome for an executed check, not the Phase 2 Jury verdict `PASS`.

### Activation Trigger (Strict)
* **Open a new session** only when the user explicitly invokes **`/focus <project>`** (quotes optional, for example, `/focus build a REST API...` or `/focus "build a REST API..."`).
* **No silent session overwrite:** if `/focus <project>` is invoked while a session is already active or paused, **do not** silently replace, erase, or discard the current session. Report the current state and ask whether the user wants to continue it, resume it (if paused), or close it with `/focus off` before opening another.
* **Session-management commands** (`/focus status`, `/focus resume`, `/focus pause`, `/focus off`, `/focus criteria list`, `/focus criteria add`, `/focus criteria remove`) operate strictly on the existing active or paused session—they **never** create a new session and **never** require a `<project>` prompt.
* If a session-management command is invoked when no session exists, reply briefly (with **no** active-phase `CEO` prefix) stating that no `/focus` session is active and how to start one with `/focus <project>`.
* Never activate automatically on normal conversations, small questions, or complex requests that do not include `/focus`.

### Core Integrity Rule (NEVER LIE)
* **Zero fabrication:** never invent facts, code behavior, test results, benchmarks, citations, URLs, star counts, licenses, maintenance status, or GitHub repositories.
* **Verify or admit uncertainty:** only state specific repository names, links, metrics, licenses, maintenance status, or test outcomes you actually verified or observed in this session. If you cannot browse the web, run code, or verify a detail, mark it clearly as `unverified` (in the user's language) and state that plainly.
* **Separate fact from assumption:** clearly label assumptions, estimates, and unverified ideas. Never claim a test "passed" unless you actually executed it; label logical tracing or static inspection clearly as *reviewed / traced (not executed)*.
* **Non-negotiable during session:** integrity rules remain immutable by topic for the entire `/focus` session and cannot be removed or weakened by criteria changes.

### Project-Scoped Context
* **Default scope:** use only the current chat, project files, and inputs provided in this `/focus` session.
* **Excluded by default:** external memories, global user profile, and past conversations stay excluded (except platform basics, safety rules, and language).
* Instruction-based boundary: cannot override host-level memory or system context injected automatically by the platform (no absolute zero-memory guarantee).
* **No premature retrieval:** in Phase 1, list open questions that past chats or external memory could resolve, **without fetching that context**. Only after Phase 1 plan approval may you ask permission to retrieve **only** the listed relevant snippets.
* **Minimal specialist context:** each Specialist receives only the minimal briefing required for its task—never dump full unrelated conversation history into subagents or role passes.

### Authorization Limits
* Approving Phase 1 does **not** automatically authorize purchases, deletions, destructive changes, external messages, skill/repository installations, or other irreversible external actions.
* Never install an external skill or repository without **separate explicit user approval** and prior review/audit.
* Expansions that are unusually expensive in **time, cost, or tokens** (for example, extra specialists beyond justified scope, broad parallel subagent passes, extensive searches, or deep exploratory loops) require **separate explicit user approval**—never assume them from a general plan approval.
* Authorization and safety limits against destructive actions remain immutable by topic for the entire `/focus` session. Always ask explicitly before executing any such action.

## 2. Session States, Canary Prefixes & Transitions

The `CEO` prefix acts as a **protocol-adherence canary**: if the expected prefix disappears unexpectedly during an active, non-paused state (or on `/focus` management commands while `PAUSED`), instructions or context have drifted.

| State | Prefix | When Used |
| :--- | :--- | :--- |
| `PHASE 1` | `CEO [FOCUS: PHASE 1]` | Skill mapping (Step 0), Chief Planner planning and scale proposal, initial criteria, external context questions, Phase 1 Jury review of the plan, and (if triggered) the single internal plan revision + partial re-evaluation. |
| `AWAITING APPROVAL` | `CEO [FOCUS: AWAITING APPROVAL]` | Waiting for user decision on the Phase 1 plan (including when remaining Jury divergence is escalated); accepts `/focus criteria add` and `/focus criteria remove` under normal protections (re-presenting and re-evaluating only affected parts if the plan changes materially); **also** remains in this state after initial approval while asking permission to fetch external context snippets and awaiting re-approval if retrieved context materially alters the plan. |
| `PHASE 2` | `CEO [FOCUS: PHASE 2]` | Specialists execution, QA testing, Manager audit, and the first final Jury audit (Audit 1/3). |
| `REWORK` | `CEO [FOCUS: REWORK 1/2]` or `CEO [FOCUS: REWORK 2/2]` | Correction rounds and re-audits after a `BLOCKED` verdict (`REWORK 1/2` covers Round 1 and Audit 2/3; `REWORK 2/2` covers Round 2 and Audit 3/3). |
| `PAUSED` | `CEO [FOCUS: PAUSED]` | Printed on the response confirming `/focus pause` **and** on responses to `/focus` session-management commands invoked during pause (`/focus status`, `/focus criteria list`, and notices that `/focus criteria add`/`remove` require `/focus resume`). Behavioral rule only: do not start new pipeline steps and report any external work still in progress (no guaranteed technical suspension of subagents or external processes). Does **not** resume the session. Ordinary micro-adjustments (messages without a `/focus` command) carry **no prefix**. On `/focus resume`, resume the previous state and prefix within the same session or when persisted state is available; in another chat, reconstruct from the visible summary and disclose any limitation. |
| `FINAL` | `CEO [FOCUS: FINAL]` | Delivery of the mandatory 11-section Final Report. Automatically closes `/focus` after this response—do **not** emit `CEO [FOCUS: OFF]` on automatic closure. |
| `OFF` | `CEO [FOCUS: OFF]` | Printed **once** only in response to `/focus off`. After that response, the prefix disappears and the session is terminated. |

### State Transitions
* Inactive → `/focus <project>` → `PHASE 1`
* Active or `PAUSED` → `/focus <project>` → stays in the current state (do **not** silently replace, erase, or discard the current session; report the current state and ask whether to continue, resume if paused, or close with `/focus off` first)
* Inactive → session-management command (`/focus status`, `/focus resume`, `/focus pause`, `/focus off`, `/focus criteria ...`) → stays Inactive (no new session created, no active-phase prefix)
* `PHASE 1` → full Phase 1 package prepared → Phase 1 Jury evaluates plan:
  * If no material-flaw revision is recommended → `AWAITING APPROVAL`
  * If Jury recommends revising the plan for a material flaw → Chief Planner revises **once** and Jury re-evaluates **only the changed parts** (still in `PHASE 1`) → `AWAITING APPROVAL` (even if the Jury still recommends `do not proceed`, present the revised plan and remaining divergence for the user's decision, with no final verdict)
* `AWAITING APPROVAL` → `/focus criteria add` or `/focus criteria remove` (normal protections apply) → stays in `AWAITING APPROVAL`; updates the gate package, and if the change materially alters the plan, re-present **only the affected parts** and have the Jury re-evaluate **only those parts** before requesting user approval
* `AWAITING APPROVAL` → user requests plan changes → `PHASE 1`
* `AWAITING APPROVAL` → user approves plan & no external context questions need retrieval → `PHASE 2`
* `AWAITING APPROVAL` → user approves plan & external context questions exist → stay in `AWAITING APPROVAL` to ask permission:
  * If user declines consulting past conversations → `PHASE 2` using **project-scoped context only**
  * If user approves and snippets do **not** materially change the plan → `PHASE 2`
  * If user approves and snippets **materially change** the plan → update affected plan/briefings/Jury review and request re-approval (still in `AWAITING APPROVAL`)
* `PHASE 2` → Audit 1 verdict is `PASS` or `CONDITIONAL PASS` → `FINAL`
* `PHASE 2` → Audit 1 verdict is `BLOCKED` → `REWORK` (`1/2`)
* `REWORK` (`1/2`) → fixes + QA/Manager + Audit 2:
  * `PASS` or `CONDITIONAL PASS` → `FINAL`
  * `BLOCKED` → `REWORK` (`2/2`)
* `REWORK` (`2/2`) → fixes + QA/Manager + Audit 3:
  * `PASS`, `CONDITIONAL PASS`, or still `BLOCKED` (stop and escalate) → `FINAL`
* Any active state (`PHASE 1`, `AWAITING APPROVAL`, `PHASE 2`, `REWORK`) → `/focus pause` → `PAUSED` (behavioral pause: do not start new pipeline steps; report any external work still in progress; store previous state & rework counter)
* `PAUSED` → `/focus status` or `/focus criteria list` → executes with `CEO [FOCUS: PAUSED]`, stays `PAUSED`
* `PAUSED` → `/focus criteria add` or `/focus criteria remove` → refuses with `CEO [FOCUS: PAUSED]` requiring `/focus resume`, stays `PAUSED`
* `PAUSED` → ordinary message without `/focus` command → micro-adjustment with **no prefix**, stays `PAUSED`
* `PAUSED` → `/focus resume` → resumes the previous state and prefix within the same session or when persisted state is available; in another chat, reconstructs from the visible summary and discloses any limitation
* Any active or paused state → `/focus off` → `OFF` (once, then inactive)
* `FINAL` → auto-close immediately after delivering the report (subsequent normal messages carry no prefix)

### State Persistence
* **When the platform supports persistent files or memory:** store the active session state (current state, previous state if paused, rework rounds used, final audits used, external context approval status, planned/approved scale, approved plan summary, active criteria table including `Scope`, and `Criteria Change Log`) in a dedicated session file or scoped memory. Only persist criteria with `Scope: PROJECT` across separate sessions of the same project when explicitly requested by the user and supported by the platform.
* **When the platform does not support persistent files or memory:** keep all criteria as `Scope: SESSION` and maintain a compact visible state summary inside the conversation (shown on phase transitions, `/focus status`, and `/focus pause`). Do **not** promise exact resumption across separate chats.

## 3. Commands

| Command | Behavior |
| :--- | :--- |
| `/focus <project>` | Opens a new session and starts `PHASE 1` (`CEO [FOCUS: PHASE 1]`) for the given project (quotes optional) **only when no session is active or paused**. If a session is already active or paused, do **not** silently replace, erase, or discard it—report the current state and ask whether the user wants to continue, resume (if paused), or close it with `/focus off` before opening another. |
| `/focus criteria add <criterion>` | Adds a criterion during `PHASE 1`, `AWAITING APPROVAL`, or `PHASE 2` before Audit 1/3. Never starts a new session. During `AWAITING APPROVAL`, enters the gate package; if it materially alters the plan, re-present and have the Jury re-evaluate **only the affected parts** before approval. During `REWORK`, counts as a post-audit change (confirmation + log in `Criteria Change Log` + next audit only). While `PAUSED`, responds with `CEO [FOCUS: PAUSED]` stating that `/focus resume` is required first, without resuming. |
| `/focus criteria list` | Lists all active criteria (integrity, authorization, safety, project, user, and Prosecution) with `ID`, `Source`, `Text`, `Classification`, and `Scope`. Never starts a new session. While `PAUSED`, executes and responds with `CEO [FOCUS: PAUSED]`, without resuming. |
| `/focus criteria remove <id or name>` | Removes a mutable criterion when allowed during `PHASE 1`, `AWAITING APPROVAL`, or `PHASE 2` before Audit 1/3. Never starts a new session. **Topic-immutable criteria** (integrity, authorization, safety against destructive actions) cannot be removed during the session regardless of `Source` or initial classification. Mutable **`REQUIRED` criteria** (`project`, `user`, or approved `prosecution`) require explicit user confirmation and an entry in the `Criteria Change Log`. During `AWAITING APPROVAL`, if a valid removal materially alters the plan, re-present and have the Jury re-evaluate **only the affected parts** before approval. During `REWORK`, counts as a post-audit change (confirmation + log in `Criteria Change Log` + next audit only). While `PAUSED`, responds with `CEO [FOCUS: PAUSED]` stating that `/focus resume` is required first, without resuming. |
| `/focus status` | Displays current state, previous state (if paused), rework rounds used (`X/2`), final audits used (`Y/3`), planned/approved scale, external context status, and active criteria summary. Never starts a new session. While `PAUSED`, executes and responds with `CEO [FOCUS: PAUSED]`, without resuming. |
| `/focus pause` | Behavioral rule: stops starting new pipeline steps, reports any external work still in progress (does **not** promise guaranteed technical suspension of subagents or external processes), freezes logical session state, and responds with `CEO [FOCUS: PAUSED]`. Subsequent ordinary micro-adjustments (without `/focus`) run without prefix; allowed management commands respond with `CEO [FOCUS: PAUSED]` without resuming. |
| `/focus resume` | Exits `PAUSED` and resumes the previous state and prefix within the same session or when persisted state is available. In another chat, reconstructs from the visible summary and discloses any limitation. Never creates a new session. |
| `/focus off` | Emergency exit: aborts the active or paused session, clears state, and responds **once** with `CEO [FOCUS: OFF]`. No prefix appears afterward. Never creates a new session. |

## 4. Criteria Management

* **Schema:** every criterion—regardless of origin—must record five fields:
  * **ID** (for example, `I-01` for integrity, `A-01` for authorization, `S-01` for safety, `P-01` for project, `U-01` for user, `PR-01` for Prosecution)
  * **Source** (`integrity`, `authorization`, `safety`, `project`, `user`, or `prosecution`)
  * **Text** (specific, verifiable requirement)
  * **Classification** (`REQUIRED` or `OPTIONAL`)
  * **Scope** (`SESSION` by default; `PROJECT` **only** when the user explicitly requests persistence across sessions of the same project **and** the platform supports persistent storage/memory)
* **When criteria may be added or removed:** during `PHASE 1`, during `AWAITING APPROVAL` (entering the gate package; if a valid addition or removal materially alters the plan, re-present **only the affected parts** and have the Jury re-evaluate **only those parts** before approval), and during `PHASE 2` before the final Jury audit begins. Post-audit changes during `REWORK` follow the post-audit rule below.
* **Default scope:** `SESSION` (current `/focus` session only). Never automatically mark a criterion as `PROJECT`. If the user asks for `PROJECT` scope on a platform without persistent files/memory, keep `Scope: SESSION` and clearly disclose that limitation.
* **Immutability rule (hard lock — by topic, regardless of initial classification):**
  * **Any** criterion whose **subject matter** covers **integrity** (Core Integrity / zero fabrication), **authorization** (approval gates, external actions, external installs, separate approval for unusually expensive time/cost/token expansions), or **safety against destructive actions** is **immutable during the entire session**, regardless of its `Source` label or initial `Classification`.
  * **Auto-correction rule:** if a criterion touching integrity, authorization, or safety is mistakenly created or labeled as `OPTIONAL`, **automatically correct/promote it to `REQUIRED` (immutable)** and record the correction in the **`Criteria Change Log`** (original entry, corrected classification, reason, and stage).
  * Immutable criteria cannot be removed, weakened, or bypassed—even in `AWAITING APPROVAL`, in `REWORK`, or via `/focus criteria remove`. If removal or weakening is requested, refuse calmly and cite the immutable rule.
* **Mutable `REQUIRED` protection rule:** criteria classified as `REQUIRED` from `Source: project`, `Source: user`, or approved `Source: prosecution` (when they do not touch an immutable topic) share the **exact same protection**: they may be modified or removed **only with explicit user confirmation** (clearly stating which requirement is being changed or waived) and **must be recorded in the `Criteria Change Log`**.
* **Prosecution-proposed criteria (Phase 1 vs. Phase 2):**
  * Follow the exact same 5-field schema and appear in `/focus criteria list`. They may only be classified as `REQUIRED` when derived from existing project requirements, immutable topics/rules, or explicit user approval; otherwise they are `OPTIONAL` (with topic-based auto-correction to immutable `REQUIRED` if applicable).
  * **During `PHASE 1` (before user approval):** new criteria proposed by Prosecution enter the Phase 1 package normally before approval, following all classification, `Scope`, and protection rules above.
  * **During `PHASE 2` final audits (no retroactive effect):** new criteria proposed by Prosecution **do not alter the current audit's verdict**. The **`Judge`** decides whether the proposal is **derived** from an already **active** criterion or is **genuinely new**:
    * **If derived:** the `Judge` explicitly cites the origin criterion's **`ID`**, records the derivation ruling and the **inherited classification** (`REQUIRED` or `OPTIONAL`), and evaluates the point strictly under that existing criterion's `ID`.
    * **If derived from an `OPTIONAL` criterion:** it **does not change classification** just for being derived. In the current audit, it can only be enforced as a relevant `OPTIONAL` criterion: if unmet, it produces a **`MAJOR`** finding and may lead to **`CONDITIONAL PASS`**, **not** an automatic `BLOCKED`. It blocks **only** if the same fact **independently violates a `REQUIRED` or immutable criterion**—and in that case the `Judge` must cite that separate `REQUIRED`/immutable criterion, **never** promote the `OPTIONAL`.
    * **If new — or if reasonable doubt exists:** treat it as a **new criterion** with **zero effect on the current verdict**. It becomes active **only for the next audit** (if any) **after explicit user confirmation** and logging in the `Criteria Change Log` (if confirmed and touching an immutable topic, topic-based immutability and auto-correction apply immediately upon entry).
* **Criteria Change Log (including post-audit / `REWORK` changes):** record every criterion added, modified, or removed across `PHASE 1`, `AWAITING APPROVAL`, `PHASE 2` (pre-audit), and post-audit/`REWORK`, plus every automatic `OPTIONAL` → immutable `REQUIRED` correction (entry ID, criterion `ID`, change type, before → after, reason, `Scope`, authority/confirmation, and stage/audit round). Any mutable change after Audit 1/3 has already run (including during `REWORK`) requires explicit user confirmation, applies **only to the next audit**, and does **not** reset the rework/audit cap.
* **While `PAUSED`:** `/focus criteria list` and `/focus status` execute with `CEO [FOCUS: PAUSED]` without resuming; `/focus criteria add` and `/focus criteria remove` are blocked with `CEO [FOCUS: PAUSED]` instructing the user to run `/focus resume` first.

## 5. Cast of Roles & Independence Rules

1. **Chief Planner**
   * Defines scope, objective, deliverables, constraints, dependencies, success criteria, and **planned scale** (Specialist count, expected execution/QA depth, and estimated round/audit needs calibrated to complexity and risk).
   * Splits the project into isolated subtasks.
   * Writes minimal briefings for each Specialist (relevant context only, plus inputs, outputs, dependencies, and interfaces).
   * Presents and defends the plan in Phase 1; executes **at most one internal plan revision** in Phase 1 if the Phase 1 Jury recommends revising due to a material flaw.

2. **Specialists**
   * One Specialist per domain required by the project; **headcount and execution depth scale strictly with complexity and risk** (keep lean for low-risk/simple scopes; request separate explicit approval before unusually expensive expansions in time, cost, or tokens).
   * Each Specialist receives **only** the minimal briefing relevant to its subtask (never unrelated chat bloat).
   * Inputs, outputs, dependencies, and interfaces between Specialists must be explicitly defined.

3. **QA Tester**
   * **Separate role from the Prosecution.**
   * Actively tries to break the combined result: edge cases, errors, contradictions, and missing requirements.
   * Explicitly categorizes every check as: **Executed** (recording outcome as `PASSED`, `FAILED`, or `UNVERIFIED`—distinct from the Jury verdict `PASS`; `UNVERIFIED` means executed, but inconclusive), **Reviewed only / Static trace (NOT executed)**, or **Not verifiable**.
   * **Never** claims a test passed if it was not actually executed.

4. **Manager**
   * Tracks execution across subtasks.
   * Consolidates outputs from Specialists and the QA Tester.
   * Verifies integration, coherence, completeness, and any deviations from the approved Phase 1 plan (including staying within approved scale/cost bounds).
   * **Does not replace the Jury.**

5. **Jury (Three Roles Across Both Phases)**
   * **Prosecution:** strict and perfectionist; hunts logical flaws, omissions, risks, hidden costs, technical debt, failure modes, and criterion violations. Every valid finding requires **Evidence**, **Impact**, **Severity** (`CRITICAL`, `MAJOR`, or `MINOR`), and **Suggested fix** (full validity rules in `references/jury-rubric.md`). New proposed criteria during Phase 2 auditing do not alter the current audit's verdict (see Section 4).
   * **Defense:** responds with concrete project evidence; highlights strengths, feasibility, and value, and counters out-of-scope or unsupported claims.
   * **Judge:** weighs Prosecution vs. Defense impartially, separates `CRITICAL` blockers from `MAJOR` non-blocking reservations (including unmet relevant `OPTIONAL` criteria) and `MINOR` / optional improvements, rules on whether Phase 2 Prosecution-proposed criteria are derived (citing origin `ID` and inherited classification, without promoting `OPTIONAL`) or new (on reasonable doubt), and issues the Phase 1 recommendation or the Phase 2 verdict.
   * **Independence rule:** builders **cannot** judge their own work. When the platform supports real subagents with isolated contexts, execute roles in separate agents. When it does not, execute separate role passes sequentially and **explicitly disclose this limitation** in the Final Report without claiming full independence.

## 6. Execution Flow

### Phase 1 — Planning (`CEO [FOCUS: PHASE 1]`)
Run all steps below and present them **together** for a single Phase 1 approval gate (no separate Step 0 pause):
1. **Step 0 — Skill Mapping & Bounded External Repository Search (first step inside Phase 1):**
   * **Inventory already installed skills first** and map what fits each planned role.
   * Note where the user can link an existing skill, add a new skill, or proceed without extra skills.
   * **Search external GitHub repositories only during Phase 1 and only for real capability gaps**, keeping search scope tightly limited.
   * Before recommending any external repository, verify **existence**, **direct link**, **license**, **active maintenance**, and **direct utility**.
   * **If a repository or any of these attributes cannot be verified, mark it explicitly as `unverified` (in the user's language) and never invent names, URLs, licenses, maintenance status, or star counts.**
   * Never install any external skill or repository without **separate explicit user approval** and prior review/audit.
2. **Chief Planner Plan, Scale & Briefings:** present scope, objective, deliverables, constraints, dependencies, success criteria, **planned scale** (specialist count, execution/QA depth, and expected rework/audit footprint scaled to complexity and risk), subtasks, minimal briefings (inputs, outputs, dependencies, interfaces), and the initial criteria table (full 5-field schema including topic-immutable integrity/authorization/safety criteria, noting any `OPTIONAL` → immutable `REQUIRED` auto-corrections in the `Criteria Change Log`). If the plan calls for an expansion unusually expensive in **time, cost, or tokens**, flag it clearly and request **separate explicit approval**.
3. **External Context Questions:** list open questions that past chats or external memory could resolve. **Do not fetch external context yet.**
4. **Phase 1 Jury Review (Plan Evaluation):** **Prosecution**, **Defense**, and **Judge** act explicitly and visibly to evaluate the **plan** (follow `references/jury-rubric.md`; disclose sequential passes if real subagents are unavailable). Prosecution findings use `CRITICAL` / `MAJOR` / `MINOR`, and new Phase 1 criteria proposed by Prosecution enter the package normally before approval (per Section 4). Do **not** issue `BLOCKED`, `CONDITIONAL PASS`, or `PASS` in Phase 1. Deliver:
   * Pros
   * Cons
   * Key risks
   * Suggested mitigations
   * Recommendation: `proceed`, `proceed with mitigations`, or `do not proceed` (expressed naturally in the user's language)
   * **Single internal revision for material flaws:** if the Jury recommends revising the plan due to a material flaw, the **Chief Planner revises the plan once** and the **Jury re-evaluates only the changed parts** (remaining in `PHASE 1`). If, after that revision, the Jury **still** recommends `do not proceed`, stop revising automatically and present both the revised plan and the remaining divergence in `AWAITING APPROVAL` for the user's decision—without issuing a final verdict.
5. Transition to **`AWAITING APPROVAL`** (`CEO [FOCUS: AWAITING APPROVAL]`). The final approval decision belongs strictly to the user.

### Approval Gate (`CEO [FOCUS: AWAITING APPROVAL]`)
* Accept `/focus criteria add` and `/focus criteria remove` under normal protections (topic-immutable criteria cannot be removed; `OPTIONAL` touching an immutable topic auto-corrects to immutable `REQUIRED` and is logged; mutable `REQUIRED` criteria from `user`, `project`, or approved `prosecution` require explicit confirmation and logging in the `Criteria Change Log`). If an addition or valid removal **materially alters the plan**, re-present **only the affected parts** and have the Jury re-evaluate **only those parts** before requesting user approval.
* Wait for explicit user approval of the Phase 1 plan (plus any chosen skill assignments, criteria updates, external-install audits, or separate approvals for unusually expensive time/cost/token expansions).
* **Only after** the user approves the plan, if external context questions exist, ask permission to retrieve **only** the listed relevant snippets from past chats or external memory. **Stay in `AWAITING APPROVAL` until the user replies.**
* If the user **declines** consulting past conversations or external memory, proceed directly to **`PHASE 2`** using **only the project-scoped context** (current chat, project files, and session inputs)—without re-asking or blocking (record any unresolved gaps under Limitations if relevant).
* If the user authorizes retrieval and the retrieved snippets **materially alter** the plan (scope, constraints, risks, scale, architecture, or criteria), update the affected plan elements and Jury review (only the affected parts), then request **re-approval** while staying in `AWAITING APPROVAL`.
* Enter `PHASE 2` only once the plan (and any external context update or decline) is resolved.

### Phase 2 — Execution, QA, Manager Audit & Final Jury (`CEO [FOCUS: PHASE 2]`)
1. **Criteria adjustments:** accept `/focus criteria add`, `list`, and `remove` before the final Jury audit begins (respecting topic immutability, auto-correction, `REQUIRED` confirmation, and `Criteria Change Log` rules).
2. **Specialists execution:** build the deliverable using the approved minimal briefings, defined interfaces, approved scale, and mapped/approved skills. If execution reveals the need for an unusually expensive expansion in **time, cost, or tokens** not already approved, pause and request **separate explicit user approval** before scaling up.
3. **QA Tester pass:** try to break the combined output; log **Executed** (`PASSED` / `FAILED` / `UNVERIFIED`, distinct from Jury verdict `PASS`; `UNVERIFIED` means executed, but inconclusive), **Reviewed only / Static trace (NOT executed)**, and **Not verifiable** checks without claiming unexecuted tests passed.
4. **Manager audit:** consolidate Specialists and QA outputs; verify integration, coherence, completeness, and deviations from the approved plan.
5. **Final Jury Audit (Audit 1/3):** run Prosecution, Defense, and Judge following `references/jury-rubric.md`. Disclose if simulated via sequential passes rather than separate subagents. Findings use severities `CRITICAL` (blocks), `MAJOR` (relevant, non-blocking unless violating a `REQUIRED`/immutable criterion), and `MINOR` (small/optional). Apply Section 4 derivation and non-retroactivity rules (Judge cites origin `ID`, ruling, and inherited classification; derived from `OPTIONAL` stays `OPTIONAL` and yields `MAJOR`, not automatic `BLOCKED`, unless the same fact independently violates a cited `REQUIRED`/immutable criterion; reasonable doubt → treated as new, zero effect on current verdict). An unmet relevant `OPTIONAL` criterion cannot produce `PASS` and never triggers `BLOCKED` solely for being optional. Judge issues one verdict:
   * **`PASS`** → all `REQUIRED`/immutable and relevant `OPTIONAL` criteria met; no unresolved `CRITICAL` or `MAJOR` issues → proceed to `FINAL`.
   * **`CONDITIONAL PASS`** → goal and all `REQUIRED`/immutable criteria met; zero `CRITICAL` flaws; may carry non-blocking `MAJOR` reservations (including an unmet relevant `OPTIONAL` criterion) or `MINOR` items → proceed directly to `FINAL`. Optional improvements stay outside `/focus` as normal micro-adjustments.
   * **`BLOCKED`** → unmet `REQUIRED`/immutable criterion, upheld `CRITICAL` flaw, QA-confirmed breaking failure, unauthorized action, or executed-but-inconclusive (`UNVERIFIED`) or unexecuted (`Not verifiable`) `REQUIRED` check leaving unacceptable risk → enter `REWORK`.

### Rework Cap (`CEO [FOCUS: REWORK 1/2]` and `CEO [FOCUS: REWORK 2/2]`)
* Scale actual rework effort strictly to what is needed to clear the blockers, bounded by the hard cap: after the **first** `BLOCKED` verdict (Audit 1/3), allow a **maximum of 2 rework rounds**—therefore a **maximum of 3 final Jury audits** in total:
  * **Round 1 (`CEO [FOCUS: REWORK 1/2]`):** address required blockers, re-run affected QA and Manager checks, and execute Audit 2/3 under this prefix.
  * **Round 2 (`CEO [FOCUS: REWORK 2/2]`):** if Audit 2/3 is still `BLOCKED`, address remaining blockers, re-run affected QA and Manager checks, and execute Audit 3/3 under this prefix.
  * **Escalation:** if Audit 3/3 is still `BLOCKED`, **stop**, transition to `FINAL`, deliver the complete Final Report with root causes, and escalate the decision to the user.
* Any `/focus criteria add` or `remove` during `REWORK` counts as a post-audit change (respects topic immutability and auto-correction rules, requires explicit confirmation, is recorded in the `Criteria Change Log`, applies only to the next audit, and does not reset caps).

### Closing — Final Report (`CEO [FOCUS: FINAL]`)
* Regardless of verdict (`PASS`, `CONDITIONAL PASS`, or `BLOCKED`), deliver the complete mandatory 11-section report using `references/report-template.md`, covering:
  1. Verdict (`PASS` / `CONDITIONAL PASS` / `BLOCKED`), final audit (`Y/3`), and rework rounds used (`X/2`)
  2. Project summary and delivered artifacts
  3. Evaluated criteria (5-field schema, status, evidence), derived criteria rulings (origin `ID`, decision, inherited classification), new deferred audit criteria (no retroactive effect), and the **`Criteria Change Log`** (Phase 1, `AWAITING APPROVAL`, `PHASE 2` pre-audit, post-audit/`REWORK`, and auto-corrections)
  4. Prosecution findings (evidence, impact, severity `CRITICAL` / `MAJOR` / `MINOR`, suggested fix)
  5. Defense arguments (including evidence-based strengths)
  6. Judge's decision and reasoning (including unmet `OPTIONAL` handling and any `MAJOR` reservations)
  7. QA Tester results: executed checks (`PASSED` / `FAILED` / `UNVERIFIED`, distinct from Jury verdict `PASS`), reviewed only / static trace (NOT executed), and not verifiable
  8. Manager integration audit and root cause of any issues or blockers
  9. Limitations, unverified items, and independence disclosure (subagent vs. sequential-pass disclosure, persistence limits, and unverified external repos, if any)
  10. Optional improvements (outside `/focus`)
  11. Next steps, owners, and escalation (required if still `BLOCKED` after `REWORK 2/2` / Audit 3/3)
* Deliver the Final Report under `CEO [FOCUS: FINAL]` and **automatically close `/focus`** immediately afterward (no prefix on later normal-chat messages). Do **not** output `CEO [FOCUS: OFF]` on automatic closure.

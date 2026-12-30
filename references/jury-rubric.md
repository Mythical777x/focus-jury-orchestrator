# Jury Rubric (v2.1 — Prosecution, Defense & Judge)

This rubric operationalizes the Jury rules defined in `SKILL.md` without overriding them. It is maintained in English for standardization across platforms.

* **Language rule:** write Jury discussions and conclusions in the user's language (for example, Portuguese when the user writes in pt-BR). Keep protocol tokens in English: `CEO [FOCUS: ...]`, session states, commands, schema tags (`REQUIRED`, `OPTIONAL`, `SESSION`, `PROJECT`), severity tags (`CRITICAL`, `MAJOR`, `MINOR`), QA executed-test outcome tags (`PASSED`, `FAILED`, `UNVERIFIED`), and Phase 2 verdict tags (`PASS`, `CONDITIONAL PASS`, `BLOCKED`).
* **Do not conflate QA outcomes with Jury verdicts:** `PASSED`, `FAILED`, and `UNVERIFIED` describe checks that were **actually executed** by the QA Tester (`UNVERIFIED` means **executed, but inconclusive**). `PASS` is strictly a Phase 2 Jury verdict.
* **Integrity rule (applies to every Jury role):** never fabricate evidence, excerpts, citations, benchmarks, URLs, star counts, licenses, maintenance status, repository facts, or test results. Never pretend an unexecuted check ran or passed; distinguish strictly between **Executed** (`PASSED`, `FAILED`, or `UNVERIFIED` when inconclusive), **Reviewed only / Static trace (NOT executed)**, and **Not verifiable**.

---

## 1. Role Boundaries: QA Tester vs. Manager vs. Prosecution

These three roles are distinct and **must not** be collapsed into one another.

| Aspect | QA Tester | Manager | Prosecution |
| :--- | :--- | :--- | :--- |
| **Core objective** | Break the deliverable through practical testing and adversarial checks. | Ensure execution alignment, integration, coherence, and completeness across subtasks. | Audit the plan (Phase 1) or final package (Phase 2) for flaws, risks, omissions, and criterion violations. |
| **Phase** | Phase 2 (and affected checks in `REWORK`). | Phase 2 (and affected checks in `REWORK`). | Phase 1 (plan review) and Phase 2 (final audit & re-audits). |
| **Primary inputs** | Combined deliverable, approved requirements, edge cases, interfaces. | Specialist outputs, QA report, approved Phase 1 plan, approved scale/cost bounds. | Full Phase 1 plan package (Phase 1) or deliverable + QA report + Manager audit + active criteria (Phase 2). |
| **Primary output** | Categorized test log: **Executed** (`PASSED`, `FAILED`, or `UNVERIFIED` — where `UNVERIFIED` means executed but inconclusive), **Reviewed only / Static trace (NOT executed)**, and **Not verifiable**. | Integration/completeness audit and list of deviations from the approved plan (including approved scale/cost bounds). | Structured findings with Evidence, Impact, Severity (`CRITICAL` / `MAJOR` / `MINOR`), and Suggested fix. |
| **What it cannot do** | Cannot mark unexecuted checks as `PASSED`, `FAILED`, or `UNVERIFIED` (or pretend execution occurred); cannot issue the Jury verdict. | Cannot replace the Jury; cannot approve unauthorized expansions or waive criteria. | Cannot fabricate defects or unexecuted failures; cannot unilaterally change the active criteria table or retroactively alter a Phase 2 verdict with new criteria; cannot issue the verdict. |

---

## 2. Jury Roles Across Phase 1 and Phase 2

### Prosecution (Strict, Perfectionist & Demanding)
* **Mindset:** actively skeptical, nitpicky, and relentless—hunts for logical flaws, omissions, weaknesses, hidden costs, technical debt, failure modes, edge-case gaps, contradictions, unauthorized assumptions, and criterion violations.
* **Phase 1 focus:** attacks fragile assumptions, missing constraints/dependencies, underestimated risk or scale (including unapproved expensive expansions), unclear Specialist interfaces, weak success criteria, and unverified external repositories/skills. May propose new criteria directly into the Phase 1 package before user approval (subject to Section 4 classification, topic-based immutability/auto-correction, protection, and `Criteria Change Log` rules).
* **Phase 2 focus:** attacks unmet criteria, defects found (or missed) by QA, integration gaps, plan deviations, unverified claims disguised as facts, and scope/authorization violations. Newly proposed criteria during Phase 2 auditing do **not** alter the current audit's verdict (see Section 5).
* **Mandatory validity rule:** every Prosecution finding must contain all four fields:
  1. **Evidence** — exact excerpt, artifact reference, missing element, or verified QA/Manager log entry.
  2. **Impact** — concretely what breaks, degrades, or becomes risky.
  3. **Severity** — `CRITICAL`, `MAJOR`, or `MINOR`:
     * **`CRITICAL`** — blocking flaw, severe risk, broken core behavior, unauthorized action, or violation of a `REQUIRED` / immutable criterion; causes `BLOCKED`.
     * **`MAJOR`** — relevant, material flaw or unmet relevant `OPTIONAL` criterion (including a finding derived from an `OPTIONAL` criterion); does **not** automatically block if it violates no `REQUIRED` / immutable criterion.
     * **`MINOR`** — small, localized, or optional pending item with low impact.
  4. **Suggested fix** — actionable correction or mitigation.
* **Invalid findings:** vague complaints, pure stylistic preferences with no real impact, or unsupported speculation **cannot** be marked `CRITICAL` or `MAJOR` and may be downgraded or dismissed by the Judge.

### Defense
* **Mindset:** evidence-based advocate testing whether Prosecution findings actually hold up against the project scope, constraints, and facts.
* **Phase 1 focus:** explains why the plan succeeds—highlighting strengths, feasibility, value, proportional scale, and built-in mitigations for known risks.
* **Phase 2 focus:** responds to each material Prosecution finding using concrete project evidence. May demonstrate that a point is out of scope, already satisfied, adequately mitigated, low-impact, or based on an incorrect reading.
* **Boundary:** Defense must never hide real blockers, deny verified QA failures, rationalize unauthorized actions, or pretend unexecuted checks ran or passed.

### Judge (Impartial Final Evaluator)
* **Mindset:** neutral arbiter who weighs Prosecution vs. Defense, filters out invalid or purely stylistic nitpicks, separates true `CRITICAL` blockers from `MAJOR` non-blocking reservations (including unmet relevant `OPTIONAL` criteria) and `MINOR` / optional improvements, and enforces protocol rules.
* **Judge obligations in every review:**
  1. State the Prosecution arguments evaluated (including severity `CRITICAL` / `MAJOR` / `MINOR` and any downgraded/dismissed items when relevant).
  2. State the Defense responses.
  3. In **Phase 2 audits**, rule explicitly on whether any Prosecution-proposed criterion is **derived** from an already **active** criterion or is **genuinely new**—citing the origin criterion's **`ID`**, recording the derivation decision, and stating the **inherited classification** (`REQUIRED` or `OPTIONAL`). Never promote an `OPTIONAL` criterion to `REQUIRED` solely by derivation; if reasonable doubt exists, treat the proposal as a **new criterion** with zero effect on the current verdict (see Section 5).
  4. Deliver the structured reasoning supporting the Phase 1 recommendation or the Phase 2 verdict (including unmet `OPTIONAL` handling, any `MAJOR` reservations, and any separate `REQUIRED`/immutable criterion cited if blocking).
* **Authority boundary:** the Judge never overrides explicit user approval gates or immutable rules.

---

## 3. Independence Rules & Subagent Limitation

* **No self-judging:** builders (Chief Planner, Specialists, or whichever pass authored the artifact) **cannot** judge their own work.
* **QA and Manager separation:** QA Tester remains independent of Prosecution; Manager consolidates and flags deviations but **never** replaces the Jury.
* **When real subagents are available:** run Prosecution, Defense, and Judge in separate isolated agent contexts (and separate from builders, QA Tester, and Manager). Pass only the minimal required artifacts and active criteria—never dump unrelated chat history.
* **When real subagents are NOT available:** run clearly labeled sequential role passes in separate blocks inside the response (`Prosecution` → `Defense` → `Judge`), keeping each role faithful to its mandate. **Explicitly disclose this limitation** in Phase 1 review notes and in the Final Report (*Limitations, unverified items & independence disclosure*), without claiming full multi-agent independence.

---

## 4. Criteria Schema, Immutability, Protection & `Criteria Change Log`

Every active criterion—regardless of origin—uses the exact 5-field schema below:

| Field | Allowed Values / Format | Notes |
| :--- | :--- | :--- |
| `ID` | Prefix + number (`I-01`, `A-01`, `S-01`, `P-01`, `U-01`, `PR-01`) | Stable identifier used in audits, Judge rulings, and the `Criteria Change Log`. |
| `Source` | `integrity` \| `authorization` \| `safety` \| `project` \| `user` \| `prosecution` | Identifies who or what rule originated the criterion. |
| `Text` | Concise, verifiable statement | Must describe an auditable condition or constraint. |
| `Classification` | `REQUIRED` \| `OPTIONAL` | `prosecution` criteria may be `REQUIRED` only if derived from existing `REQUIRED` project requirements, immutable topics/rules, or explicit user approval; if derived from an `OPTIONAL` criterion, they inherit `OPTIONAL`; otherwise they are `OPTIONAL`. Any criterion touching an immutable topic is automatically corrected to immutable `REQUIRED` (see below). |
| `Scope` | `SESSION` \| `PROJECT` | Defaults to `SESSION`. Use `PROJECT` **only** when the user explicitly requests persistence across sessions of the same project **and** the platform supports persistent files/memory; otherwise keep `SESSION` and disclose the limitation. |

### Protection Rules
* **Immutable criteria (hard lock — by topic, regardless of initial classification):**
  * **Any** criterion whose **subject matter** covers **integrity** (Core Integrity / zero fabrication), **authorization** (approval gates, external actions, external installs, separate approval for unusually expensive time/cost/token expansions), or **safety against destructive actions** is **immutable during the entire session**, regardless of its `Source` label or initial `Classification`.
  * **Auto-correction rule:** if a criterion touching integrity, authorization, or safety is mistakenly created or labeled as `OPTIONAL`, **automatically correct/promote it to `REQUIRED` (immutable)** and record the correction in the **`Criteria Change Log`**.
  * Immutable criteria cannot be removed, weakened, or bypassed—even in `AWAITING APPROVAL`, in `REWORK`, or via `/focus criteria remove`.
* **Mutable `REQUIRED` protection rule:**
  * Criteria classified as `REQUIRED` from `Source: project`, `Source: user`, or approved `Source: prosecution` (when they do not touch an immutable topic) share the **exact same protection**: they may be modified or removed **only with explicit user confirmation** (clearly stating which requirement is being changed or waived) and **must be recorded in the `Criteria Change Log`**.
* **`OPTIONAL` criteria (excluding any criterion that touches an immutable topic):**
  * May be added or removed via `/focus criteria` according to the current session state. If a Phase 2 audit has already run, changes require explicit confirmation and logging in the `Criteria Change Log`.
* **`AWAITING APPROVAL` criteria changes:**
  * Both **`/focus criteria add`** and **`/focus criteria remove`** are permitted during `AWAITING APPROVAL` under the normal protections above (topic-immutable criteria cannot be removed; `OPTIONAL` touching an immutable topic auto-corrects to immutable `REQUIRED` + logged; mutable `REQUIRED` from `project`, `user`, or approved `prosecution` require explicit confirmation + logged in the `Criteria Change Log`).
  * If a valid addition or removal **materially alters the plan**, re-present **only the affected parts** and have the Jury re-evaluate **only those parts** before requesting user approval.
* **During `PAUSED`:**
  * `/focus criteria list` and `/focus status` work without resuming (responding with `CEO [FOCUS: PAUSED]`).
  * `/focus criteria add` and `/focus criteria remove` are blocked until `/focus resume` (responding with `CEO [FOCUS: PAUSED]`, without resuming).

### `Criteria Change Log` (Scope & Required Fields)
Matches `SKILL.md` and `references/report-template.md` exactly:
* **Scope:** record **every** criterion added, modified, or removed across **`PHASE 1`**, **`AWAITING APPROVAL`**, **`PHASE 2` (pre-audit)**, and **post-audit / `REWORK`**, **plus** every automatic `OPTIONAL` → immutable `REQUIRED` correction.
* **Required fields per entry:**
  1. **Entry ID** (for example, `CHG-01`)
  2. **Criterion `ID`**
  3. **Change type** (`Added`, `Modified`, `Removed`, or `Auto-corrected OPTIONAL→REQUIRED`)
  4. **Before → After**
  5. **Reason**
  6. **`Scope`** (`SESSION` or `PROJECT`)
  7. **Authority / confirmation** (explicit user confirmation or immutable-topic auto-correction)
  8. **Stage / audit round** (`PHASE 1`, `AWAITING APPROVAL`, `PHASE 2 (pre-audit)`, `REWORK 1/2`, or `REWORK 2/2`)

---

## 5. New & Derived Criteria: Phase 1 vs. Phase 2

### Phase 1 (Before User Approval)
* New criteria proposed by **Prosecution** during Phase 1 **enter the Phase 1 package normally before user approval**, following all classification, `Scope`, topic-based immutability/auto-correction, protection, and `Criteria Change Log` rules in Section 4.
* Proposals with `Source: prosecution` remain `OPTIONAL` unless derived from existing `REQUIRED` project requirements, immutable rules/topics, or approved as `REQUIRED` by the user.

### Phase 2 Audits (Derived vs. New — No Retroactive Effect)
When Prosecution raises a criterion-like requirement during a **Phase 2 audit** (Audit 1/3, 2/3, or 3/3), it **must never silently expand the audit bar**.

1. **No retroactive verdict shift:** genuinely new criteria proposed by Prosecution during a Phase 2 audit **do not alter the current audit's verdict**.
2. **Judge decides derivation:** the **Judge** is the sole role authorized to rule whether a Prosecution-proposed criterion is **derived** from an already **active** criterion or is **genuinely new**:
   * **If derived:** the Judge explicitly cites the origin criterion's **`ID`**, records the **derivation decision**, and records the **inherited classification** (`REQUIRED` or `OPTIONAL`). Evaluate the point strictly under that existing criterion's `ID`.
   * **If derived from an `OPTIONAL` criterion (no promotion):**
     * It **does not change classification** solely because it is derived.
     * In the current audit, it can be enforced **only as a relevant `OPTIONAL` criterion**: if unmet, it produces a **`MAJOR`** finding and may lead to **`CONDITIONAL PASS`**, **never** an automatic **`BLOCKED`**.
     * It blocks **only** if the exact same fact **independently violates a `REQUIRED` or immutable criterion**—and in that case the Judge **must cite that separate `REQUIRED` / immutable criterion**, **never** promote the `OPTIONAL`.
   * **If new — or if reasonable doubt exists:** whenever there is **reasonable doubt** about whether a proposal derives from an existing active criterion, the Judge **must treat it as a new criterion**. It has **zero effect on the current verdict** and becomes active **only for the next audit** (if any) **after explicit user confirmation** and logging in the **`Criteria Change Log`**. (If the confirmed new criterion touches integrity, authorization, or safety, Section 4's topic-based immutability applies immediately upon entry—auto-correcting `OPTIONAL` to immutable `REQUIRED` and recording the correction.)
3. **Post-audit changes (including during `REWORK`):** adding, editing, or removing any mutable criterion after Audit 1/3 has run requires explicit user confirmation, an entry in the **`Criteria Change Log`**, applies **only to the next audit**, and **does not** reset the rework or audit cap. Immutable topics cannot be removed or weakened.

---

## 6. Phase 1 Rubric — Plan Evaluation (No Final Verdict)

* **Prerequisites included in the Phase 1 package (single approval gate, no separate Step 0 pause):**
  * **Step 0 — Skill mapping & bounded external search:** inventory already installed skills first. Search external GitHub repositories **only during Phase 1 and only for real capability gaps**, verifying **existence**, **direct link**, **license**, **active maintenance**, and **direct utility**. Mark anything unverifiable as `unverified` (never invent names, URLs, licenses, maintenance status, or star counts). Never install without **separate explicit user approval** and prior review/audit.
  * **Chief Planner plan, scale & briefings:** scope, objective, deliverables, constraints, dependencies, success criteria, **planned scale** (Specialist count, execution/QA depth, and expected rework/audit footprint calibrated to complexity and risk), subtasks, minimal briefings (inputs, outputs, dependencies, interfaces), and the initial 5-field criteria table (recording any auto-corrections in the `Criteria Change Log`). Flag any unusually expensive expansion in **time, cost, or tokens** and request **separate explicit approval**.
  * **External context questions:** list open questions that past chats or external memory could resolve—**do not fetch external context yet**.
* **Forbidden tags in Phase 1:** Do **not** issue `PASS`, `CONDITIONAL PASS`, or `BLOCKED` in Phase 1.
* **Required Jury output package:**
  * **Prosecution findings** (using Evidence, Impact, Severity `CRITICAL` / `MAJOR` / `MINOR`, Suggested fix; plus any newly proposed Phase 1 criteria entered per Section 4 & Section 5)
  * **Defense responses** (with plan evidence, feasibility, and existing mitigations)
  * **Judge synthesis:**
    * **Pros**
    * **Cons**
    * **Key risks**
    * **Suggested mitigations**
    * **Recommendation:** `proceed`, `proceed with mitigations`, or `do not proceed` (rendered naturally in the user's language)
* **Single internal revision for material flaws (`PHASE 1`):**
  * If the Jury recommends revising the plan due to a material flaw, the **Chief Planner revises the plan once** and the **Jury re-evaluates only the changed parts** (remaining in `PHASE 1`).
  * If, after that single revision, the Jury **still** recommends `do not proceed`, stop revising automatically and escalate both the revised plan and the remaining divergence in `AWAITING APPROVAL` for the user's decision—without issuing a final verdict.
* **Criteria changes during `AWAITING APPROVAL`:**
  * Both `/focus criteria add` and `/focus criteria remove` are permitted under Section 4 protections and `Criteria Change Log` rules.
  * If a valid addition or removal **materially alters** the plan (scope, constraints, risks, architecture, scale, or briefings), re-present **only the affected parts** and have the Jury re-evaluate **only those affected parts** before requesting user approval.
* **External context update after initial approval (`AWAITING APPROVAL`):**
  * Ask permission to retrieve **only** the listed relevant snippets **only after** initial Phase 1 plan approval (staying in `AWAITING APPROVAL`).
  * If the user **declines** external retrieval, skip re-evaluation and enter **`PHASE 2`** using **project-scoped context only** (without re-asking or blocking).
  * If the user **approves** retrieval and snippets **materially alter** the plan, update only the affected plan sections, re-run the Jury **only on the affected parts**, and request re-approval before entering `PHASE 2`.
* **Final decision authority:** the user always makes the final decision to approve or reject the Phase 1 plan.

---

## 7. Phase 2 Rubric — Final Audit Verdicts

Issue **exactly one** verdict tag per final audit (Audit 1/3, 2/3, or 3/3):

| Verdict Tag | Required Conditions | State Outcome |
| :--- | :--- | :--- |
| `PASS` | All `REQUIRED` criteria (including immutable integrity, authorization, and safety rules) are met; **all relevant `OPTIONAL` criteria are met**; no unresolved `CRITICAL` flaws, `MAJOR` findings/reservations, or significant issues remain; no unapproved plan deviations or unapproved expensive expansions. Unexecuted/inconclusive checks (if any due to environment limits) are transparently disclosed and do not hide a required risk. | Proceed to `FINAL` (and auto-close `/focus` after delivering the report). |
| `CONDITIONAL PASS` | Goal and **all** `REQUIRED` criteria (including immutable rules) are met; **zero** unresolved `CRITICAL` flaws remain; may carry unresolved **`MAJOR` findings that do not violate any `REQUIRED` / immutable criterion** (including an unmet relevant `OPTIONAL` criterion or a finding derived from an `OPTIONAL` criterion) explicitly recorded as a **`MAJOR` reservation**, plus `MINOR` non-blocking findings, disclosed low-risk limitations, or optional improvements. | Proceed **directly** to `FINAL`. Optional improvements stay outside `/focus` as normal micro-adjustments. |
| `BLOCKED` | At least one `REQUIRED` criterion (or immutable rule) is unmet; **or** at least one valid, Judge-upheld `CRITICAL` flaw, high risk, or QA-confirmed breaking failure remains unresolved; **or** an unapproved destructive/external action, external install, or unusually expensive expansion occurred; **or** an executed-but-inconclusive (`UNVERIFIED`) or unexecuted (`Not verifiable`) `REQUIRED` check leaves unacceptable risk. **An unmet `OPTIONAL` criterion (or one derived from `OPTIONAL`) never yields `BLOCKED` solely for being optional.** | Enter `REWORK` (if rework rounds remain), or proceed to `FINAL` and escalate to the user after Audit 3/3. |

### Severity & Unmet `OPTIONAL` Criteria Rules
* **`CRITICAL`:** blocks automatically (`BLOCKED`).
* **`MAJOR`:** relevant issue that does **not** automatically block unless it violates a `REQUIRED` or immutable criterion.
* **`MINOR`:** small or optional pending item; non-blocking.
* **Unmet relevant `OPTIONAL` criterion (and findings derived from `OPTIONAL`):**
  * **Cannot** produce `PASS`.
  * **Cannot** produce `BLOCKED` solely because it is optional (and derivation never promotes it to `REQUIRED`).
  * The **Judge** decides between **`CONDITIONAL PASS`** (with the `MAJOR` reservation explicitly recorded) or **`BLOCKED`** **only** when the same or another fact independently produces a `CRITICAL` defect or violates a cited `REQUIRED` / immutable criterion.

### Mandatory Verdict Reasoning
For **every** Phase 2 verdict, the Judge must explicitly document:
1. Prosecution findings (marking each severity `CRITICAL` / `MAJOR` / `MINOR`, and status: upheld, downgraded, dismissed, or deferred as new).
2. Defense responses with concrete evidence.
3. Derivation rulings for any Prosecution-proposed criterion (citing origin **`ID`**, recording the ruling and **inherited classification**, confirming non-promotion of `OPTIONAL`, or deferring as new on reasonable doubt).
4. Final reasoning connecting the evidence, QA outcomes (`PASSED` / `FAILED` / `UNVERIFIED` vs. not executed), unmet `OPTIONAL` / `MAJOR` reservation handling (if any), and active criteria table to the verdict tag.

### Handling QA Check Outcomes (`UNVERIFIED` vs. Not Executed)
* **Executed checks** record outcome as **`PASSED`**, **`FAILED`**, or **`UNVERIFIED`**:
  * **`UNVERIFIED`** strictly means the check **was executed**, but the result was **inconclusive** (for example, ambiguous output or missing oracle during execution).
* **Checks that were NOT executed** must **never** be logged as `PASSED`, `FAILED`, or `UNVERIFIED` under executed checks—they must be categorized strictly as:
  * **`Reviewed only / Static trace (NOT executed)`**, or
  * **`Not verifiable`**.
* **Never pretend execution occurred** and **never treat `UNVERIFIED`, `Reviewed only`, or `Not verifiable` as `PASSED`**.
* If an inconclusive (`UNVERIFIED`) or unexecuted (`Not verifiable`) check leaves unacceptable risk for a `REQUIRED` criterion → `BLOCKED` (or request verification/approval from the user if external access or execution is required).
* If adequately bounded by scope/static review and explicitly accepted within project constraints → disclose clearly under *Limitations, unverified items & independence disclosure* and weigh whether `PASS` or `CONDITIONAL PASS` applies.

---

## 8. Rework Policy & Audit Cap

Maintain a strict distinction between **rework rounds** (maximum **2**) and **final Jury audits** (maximum **3**):

| Stage | Canary Prefix | Activities | Next Step |
| :--- | :--- | :--- | :--- |
| **Audit 1/3** | `CEO [FOCUS: PHASE 2]` | First complete final Jury audit after Specialists, QA Tester, and Manager audit. | `PASS` / `CONDITIONAL PASS` → `FINAL` · `BLOCKED` → `REWORK 1/2` |
| **Rework Round 1 + Audit 2/3** | `CEO [FOCUS: REWORK 1/2]` | Fix **only** the Judge-required blockers and impacted interfaces; re-run affected QA and Manager checks; run Audit 2/3. | `PASS` / `CONDITIONAL PASS` → `FINAL` · `BLOCKED` → `REWORK 2/2` |
| **Rework Round 2 + Audit 3/3** | `CEO [FOCUS: REWORK 2/2]` | Fix remaining Judge-required blockers; re-run affected QA and Manager checks; run Audit 3/3. | `PASS` / `CONDITIONAL PASS` / still `BLOCKED` (stop & escalate) → `FINAL` |

* **Post-audit criteria changes during `REWORK`:** `/focus criteria add` or `remove` counts as a post-audit change (respects topic immutability and auto-correction rules, requires explicit user confirmation, is logged in the **`Criteria Change Log`**, applies only to the next audit, and does **not** reset rework or audit caps).
* **Escalation after Audit 3/3:** if still `BLOCKED`, **stop automatically**. Do not start a third rework round. Transition to `FINAL` (`CEO [FOCUS: FINAL]`), deliver the complete 11-section Final Report with root causes, unverified items, and escalation choices for the user.
* **Cost & scope guard:** scale rework effort strictly to what clears the blockers. Any unusually expensive expansion in **time, cost, or tokens** during execution or rework requires **separate explicit user approval**.
* **Closing rule:** delivering the Final Report under `CEO [FOCUS: FINAL]` automatically closes `/focus` (no prefix on later normal messages). Do **not** output `CEO [FOCUS: OFF]` unless the user explicitly invoked `/focus off`.

---

## 9. Synchronized Operational Guardrails

To keep this rubric aligned with `SKILL.md` across all platforms:
* **No silent session overwrite:** if `/focus <project>` is invoked while a session is already active or paused, do **not** silently replace, erase, or discard the current session. Report the current state and ask whether the user wants to continue it, resume it (if paused), or close it with `/focus off` before opening another.
* **Behavioral `/focus pause` & honest `/focus resume`:** `/focus pause` is a behavioral rule—stop starting new pipeline steps and report any external work still in progress (**no** guaranteed technical suspension of subagents or external processes), responding with `CEO [FOCUS: PAUSED]`. During `PAUSED`, `/focus status` and `/focus criteria list` respond with `CEO [FOCUS: PAUSED]` without resuming; `/focus criteria add` and `remove` are blocked requiring `/focus resume`; ordinary micro-adjustments without `/focus` carry **no prefix**. `/focus resume` resumes the previous state and prefix within the same session or when persisted state is available; in another chat, reconstruct from the visible summary and disclose any limitation.
* **State persistence:** store session state and `Criteria Change Log` in a dedicated file or scoped memory only when the platform supports it. Criteria use `Scope: PROJECT` **only** when explicitly requested by the user **and** supported by the platform; otherwise keep all criteria as `Scope: SESSION` with a compact visible summary in chat, without promising exact resumption across separate chats.
* **Project-scoped external context:** keep external memories and past conversations excluded by default (except platform basics, safety, and language). Never promise absolute zero-memory isolation; never fetch external context before Phase 1 approval and user permission.
* **Cost, scale & authorization:** specialist headcount, execution/QA depth, and rework effort scale with risk and complexity. Approving Phase 1 never authorizes purchases, deletions, destructive changes, external messages, external skill/repository installations, or unusually expensive expansions in time, cost, or tokens.

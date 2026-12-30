CEO [FOCUS: FINAL]

# Final Report — Focus Jury Orchestrator (v2.1)

> **Language rule:** render report headings and prose in the user's language (for example, Portuguese when the user writes in pt-BR). Keep protocol tokens in English: `CEO [FOCUS: FINAL]`, `PHASE 1`, `AWAITING APPROVAL`, `PHASE 2`, `REWORK 1/2`, `REWORK 2/2`, `PASS`, `CONDITIONAL PASS`, `BLOCKED`, `CRITICAL`, `MAJOR`, `MINOR`, `PASSED`, `FAILED`, `UNVERIFIED`, `REQUIRED`, `OPTIONAL`, `SESSION`, and `PROJECT`.
>
> **Verdict rule:** use **only** `PASS`, `CONDITIONAL PASS`, or `BLOCKED` as Jury verdicts.
>
> **QA outcome rule:** `PASSED`, `FAILED`, and `UNVERIFIED` apply **only** to checks actually executed by the QA Tester (`UNVERIFIED` means **executed, but inconclusive**). Do **not** conflate QA `PASSED` with the Phase 2 Jury verdict `PASS`. Checks not executed must be logged strictly as `Reviewed only / Static trace (NOT executed)` or `Not verifiable`.
>
> **Integrity rule:** never pretend an unexecuted check ran or passed, and never fabricate evidence, excerpts, citations, links, metrics, licenses, maintenance status, or repository facts.

---

## 1. Verdict, Final Audit & Rework Tracking

* **Project:** `<project name>`
* **Verdict:** `PASS` | `CONDITIONAL PASS` | `BLOCKED`
* **Final audit:** `<1/3 | 2/3 | 3/3>` *(maximum 3 final Jury audits)*
* **Rework rounds used:** `<0/2 | 1/2 | 2/2>` *(maximum 2 rework rounds after the first `BLOCKED` verdict)*
* **Stage prefix of this audit:** `CEO [FOCUS: PHASE 2]` | `CEO [FOCUS: REWORK 1/2]` | `CEO [FOCUS: REWORK 2/2]`
* **Closing state:** `FINAL` (`CEO [FOCUS: FINAL]`) — applies to `PASS`, `CONDITIONAL PASS`, and escalated `BLOCKED` after `REWORK 2/2`.
* **External context status:** `<Not needed | Approved & retrieved | Approved & materially altered plan (re-approved) | Declined by user (project-scoped context only)>`
* **Scale executed vs. approved:** `<e.g., X Specialists / QA depth / separately approved expensive expansion, if any>`

---

## 2. Project Summary & Delivered Artifacts

* **Objective & approved scope:** `<concise summary of what was approved in Phase 1>`
* **Delivered summary:** `<what was built, analyzed, or produced>`
* **Artifacts delivered:**

| Artifact / File | Type | Purpose | Notes / Status |
| :--- | :--- | :--- | :--- |
| `<path or deliverable name>` | `<code / doc / plan / config>` | `<role in project>` | `<delivered / updated in REWORK X/2>` |

* **Skills / external repositories used:** `<installed skills mapped; external repos approved & audited (marking any unverifiable attribute as unverified); or "None">`

---

## 3. Evaluated Criteria & Criteria Tracking

### 3.1 Active Criteria Table

*Allowed `Source` values: `integrity` | `authorization` | `safety` | `project` | `user` | `prosecution`.*
*Allowed `Classification` values: `REQUIRED` | `OPTIONAL` (any criterion touching integrity, authorization, or safety against destructive actions is immutable by topic and auto-corrected to immutable `REQUIRED` if mislabeled `OPTIONAL`, logged in Section 3.4).*
*Allowed `Scope` values: `SESSION` (default) | `PROJECT` (only when explicitly requested and platform-supported).*

| ID | Source | Text | Classification | Scope | Immutable? | Status | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `<I-01>` | `integrity` | `<zero fabrication / verified claims>` | `REQUIRED` | `SESSION` | `Yes (topic)` | `<MET / UNMET / UNVERIFIABLE>` | `<artifact, check, or log ref>` |
| `<A-01>` | `authorization` | `<approval & external-action gates>` | `REQUIRED` | `SESSION` | `Yes (topic)` | `<MET / UNMET / UNVERIFIABLE>` | `<evidence>` |
| `<S-01>` | `safety` | `<no destructive unapproved actions>` | `REQUIRED` | `SESSION` | `Yes (topic)` | `<MET / UNMET / UNVERIFIABLE>` | `<evidence>` |
| `<P-01>` | `project` | `<requirement>` | `REQUIRED` | `<SESSION / PROJECT>` | `No (confirm + log; Yes if immutable topic)` | `<MET / UNMET / UNVERIFIABLE>` | `<evidence>` |
| `<U-01>` | `user` | `<user criterion>` | `<REQUIRED / OPTIONAL>` | `<SESSION / PROJECT>` | `No (confirm + log if REQUIRED; Yes if immutable topic)` | `<MET / UNMET / UNVERIFIABLE>` | `<evidence>` |
| `<PR-01>` | `prosecution` | `<Phase 1 / approved criterion>` | `<REQUIRED / OPTIONAL>` | `<SESSION / PROJECT>` | `No (confirm + log if approved REQUIRED; Yes if immutable topic)` | `<MET / UNMET / UNVERIFIABLE>` | `<evidence>` |

### 3.2 Derived Criteria Rulings (Judge)

*The `Judge` decides whether a criterion-like point raised by Prosecution during a Phase 2 audit derives from an already active criterion or is genuinely new—citing the origin `ID`, recording the derivation ruling, and recording the **inherited classification** (`REQUIRED` or `OPTIONAL`). If reasonable doubt exists, treat it as a **new criterion** in Section 3.3 (zero effect on the current verdict).*

*A criterion derived from an `OPTIONAL` criterion is **never promoted** to `REQUIRED` solely by derivation: if unmet, it produces a `MAJOR` finding and may lead to `CONDITIONAL PASS`, **not** automatic `BLOCKED`. Blocking occurs **only** if the exact same fact independently violates a separate `REQUIRED` or immutable criterion—cited explicitly below.*

| Proposed Point | Derived? | Origin Criterion ID | Inherited Classification | Independent `REQUIRED` / Immutable ID (if blocking) | Judge's Ruling & Reasoning | Audit Round |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `<short description>` | `YES` \| `NO (treated as new — see 3.3)` | `<e.g., P-01, U-01, or N/A>` | `<REQUIRED / OPTIONAL / N/A>` | `<e.g., I-01 or N/A>` | `<why it follows directly from origin ID with inherited classification, or why reasonable doubt forced treating it as new>` | `<1/3 \| 2/3 \| 3/3>` |

### 3.3 New Criteria Proposed During Phase 2 Audit (No Retroactive Effect)

*These items have **zero effect** on the verdict of the audit in which they were proposed. They take effect only in a subsequent audit (if any) after explicit user confirmation and logging in Section 3.4 (`Criteria Change Log`). If a confirmed criterion touches integrity, authorization, or safety against destructive actions, topic-based immutability applies immediately upon entry (auto-correcting `OPTIONAL` to immutable `REQUIRED` and logging the correction in Section 3.4).*

| Temp / Assigned ID | Source | Text | Proposed Classification | Scope | Effect on Current Verdict | User Confirmation Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `<PR-NEW-01>` | `prosecution` | `<new criterion text>` | `<OPTIONAL / REQUIRED (only if project/immutable/approved)>` | `SESSION` | `NONE (deferred — non-retroactive)` | `<Pending / Confirmed for Audit Y/3 / Declined>` |

### 3.4 Criteria Change Log

*Record **every** criterion added, modified, or removed across `PHASE 1`, `AWAITING APPROVAL` (both `/focus criteria add` and `/focus criteria remove` under normal protections; noting if a material change triggered re-presentation and partial Jury re-evaluation), `PHASE 2 (pre-audit)`, and post-audit / `REWORK` (confirmation required, applies only to next audit, does not reset caps), **plus** every automatic promotion of a criterion touching integrity, authorization, or safety mistakenly labeled `OPTIONAL` → immutable `REQUIRED`.*

| Entry ID | Criterion ID | Change Type | Before → After | Reason | Scope | Authority / Confirmation | Stage / Audit Round |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `<CHG-01>` | `<ID>` | `<Added / Modified / Removed / Auto-corrected OPTIONAL→REQUIRED>` | `<old → new>` | `<reason + partial re-eval note if applicable>` | `<SESSION / PROJECT>` | `<Explicit user confirmation / Immutable-topic auto-correction>` | `<PHASE 1 / AWAITING APPROVAL / PHASE 2 (pre-audit) / REWORK 1/2 / REWORK 2/2>` |

*(If none occurred, state: `None recorded.`)*

---

## 4. Prosecution Findings

*Every valid finding must include Evidence, Impact, Severity (`CRITICAL`, `MAJOR`, or `MINOR`), and Suggested fix. Purely stylistic complaints without real impact cannot be marked `CRITICAL` or `MAJOR`.*

| Finding ID | Criterion ID | Summary | Evidence | Impact | Severity | Suggested Fix | Status (Judge) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `<F-01>` | `<e.g., P-01, U-01, or PR-01>` | `<concise defect/risk>` | `<exact excerpt, file, or QA log>` | `<what breaks, degrades, or becomes risky>` | `CRITICAL` \| `MAJOR` \| `MINOR` | `<actionable fix>` | `<Upheld / Downgraded / Dismissed / Deferred as new>` |

* **Unmet relevant `OPTIONAL` criteria (including findings derived from `OPTIONAL`) flagged as `MAJOR`:** `<list IDs or "None">` *(Note: never promotes to `REQUIRED`, prevents `PASS`, and never triggers `BLOCKED` solely for being optional; blocks only if the same fact independently violates a cited `REQUIRED`/immutable criterion.)*

---

## 5. Defense Arguments

* **Response to each material finding:**
  * **`<F-01>`:** `<counter-argument grounded in concrete project evidence: out of scope, already satisfied, mitigated, low impact, or misreading — or explicit acknowledgment if defect is real>`
* **What worked well / strengths (evidence-based):**
  * `<verified strength, sound design choice, or feasibility proof>`

---

## 6. Judge's Decision & Reasoning

* **Verdict issued:** `PASS` | `CONDITIONAL PASS` | `BLOCKED`
* **Summary of arguments weighed:**
  * **Prosecution:** `<key upheld, downgraded, dismissed, and deferred findings with severities>`
  * **Defense:** `<key evidence accepted or rejected>`
* **Derivation & non-retroactivity summary:** `<reference Sections 3.2 and 3.3 — cite origin IDs, inherited classifications, non-promotion of OPTIONAL, and any reasonable doubt deferred as new>`
* **Criteria Change Log impact:** `<reference Section 3.4 — confirm any post-audit change applied only to the intended audit and any auto-corrections>`
* **Unmet `OPTIONAL` criteria handling:** `<None | explain why an unmet relevant OPTIONAL criterion (or one derived from OPTIONAL) prevents PASS and resulted in CONDITIONAL PASS with MAJOR reservation, OR cite the independent REQUIRED/immutable criterion whose separate violation triggered BLOCKED>`
* **`MAJOR` reservations carried forward (if `CONDITIONAL PASS`):** `<list reservation IDs and impact, or "None">`
* **Detailed reasoning:** `<clear justification linking the active criteria table, QA outcomes (PASSED / FAILED / UNVERIFIED vs. not executed), Manager integration audit, and severity rules directly to the verdict tag>`

---

## 7. QA Tester Results (Executed vs. Not Executed)

*QA Tester is separate from Prosecution. Only actually executed checks appear in Section 7.1 (`UNVERIFIED` means **executed, but inconclusive**). Unexecuted checks must **never** be logged in 7.1 or claimed as passed.*

### 7.1 Tests Actually Executed

| Test ID | Scenario / Edge Case | Method / Environment | Observed Output | Result |
| :--- | :--- | :--- | :--- | :--- |
| `<QA-01>` | `<case tested>` | `<command, tool, or runtime used>` | `<actual observed output>` | `<PASSED / FAILED / UNVERIFIED>` |

*(Outcome definitions: **`PASSED`** = executed and met expected result — distinct from Jury verdict `PASS`; **`FAILED`** = executed and failed; **`UNVERIFIED`** = executed, but result was inconclusive. If no checks could be executed in this environment, state: `No runtime/automated tests were executed.`)*

### 7.2 Not Executed — Reviewed Only / Static Trace

| Check ID | Scenario / Area | Inspection Method | Finding / Observation | Status |
| :--- | :--- | :--- | :--- | :--- |
| `<QA-R1>` | `<edge case or logic path>` | `<manual trace / static read>` | `<observations>` | `Reviewed only / Static trace (NOT executed)` |

### 7.3 Not Executed — Not Verifiable

| Check ID | Scenario / Requirement | Why Not Verifiable | Associated Risk (`CRITICAL` / `MAJOR` / `MINOR`) |
| :--- | :--- | :--- | :--- |
| `<QA-U1>` | `<untested check>` | `<missing tool, access, external dependency, or approval>` | `<risk level & note>` |

---

## 8. Manager Integration Audit & Root Cause

* **Integration & coherence check:** `<do all Specialist deliverables fit together cleanly, matching defined inputs, outputs, and interfaces?>`
* **Completeness check:** `<are all approved Phase 1 deliverables and subtasks present?>`
* **Deviations from approved Phase 1 plan / scale / cost bounds:** `<list deviations and whether separately approved, or "None">`
* **Rework summary (if `REWORK 1/2` or `REWORK 2/2` ran):** `<what changed per round and which QA/Manager checks were re-run>`
* **Root cause of issues / blockers:**
  * **`<Blocker or Defect ID>`:** `<underlying root cause — e.g., missing requirement, ambiguous interface, unverified assumption, environment limit, or prompt gap — explaining what prevented PASS>`
  * *(If `PASS` with zero blockers or defects, state: `None — no blockers or unresolved defects.`)*

---

## 9. Limitations, Unverified Items & Independence Disclosure

* **Jury & role independence mode:**
  * `[ ]` **Isolated subagents used:** `<list which roles ran in separate agent contexts>`
  * `[ ]` **Sequential role passes (no real subagents available):** *Disclosure — Prosecution, Defense, Judge, QA Tester, and Manager were executed as clearly separated sequential passes within the same model context. Full multi-agent independence cannot be guaranteed.*
* **Platform / persistence / resumption limitations:** `<e.g., no persistent files/memory across separate chats; Scope: PROJECT unavailable and kept as Scope: SESSION; state reconstructed from visible summary if resumed in another chat>`
* **Unverified external items / repositories / claims:** `<list anything marked unverified from Step 0 or execution, or "None">`
* **Other technical or scope limitations:** `<constraints, missing inputs, declined external context gaps, inconclusive QA checks, or environment restrictions>`

---

## 10. Optional Improvements (Outside `/focus`)

*Non-blocking items and `MINOR` polish suggestions. These items do **not** keep `/focus` open and may be handled as ordinary micro-adjustments in normal chat.*

* **Optional deliverable improvements:** `<suggestions, if any>`
* **Prompt / specification improvements for future sessions:** `<concrete wording or missing constraints the user can add to future /focus prompts>`

---

## 11. Next Steps, Owners & Escalation

### 11.1 Action Plan

| Step | Action | Owner | Priority / Timing | Requires Separate Approval? |
| :--- | :--- | :--- | :--- | :--- |
| `1` | `<next concrete action>` | `<User / Assistant (normal chat) / External team>` | `<Immediate / Optional / Later>` | `<No / Yes (purchase, delete, install, external msg, or expensive expansion)>` |

*(Reminder: Phase 1 approval and this report do not authorize purchases, deletions, destructive changes, external messages, external skill/repository installs, or unusually expensive expansions in time, cost, or tokens.)*

### 11.2 Escalation to User (Required ONLY if Still `BLOCKED` After `REWORK 2/2` / Audit 3/3)

* **Status:** `<Not applicable — resolved in Audit Y/3 | ESCALATED — still BLOCKED after REWORK 2/2 (Audit 3/3)>`
* **Unresolved blockers preventing exit:** `<list Finding IDs, Criterion IDs, and root causes>`
* **Immutable rules notice:** *Integrity, authorization, and destructive-action safety criteria cannot be waived.*
* **Options for the user:**
  1. **Provide missing access/input/approval** needed to resolve or verify the blocker in a new `/focus <project>` session.
  2. **Refine scope or explicitly waive a mutable `REQUIRED` requirement** (with decision recorded in the new session's `Criteria Change Log`) and re-run in a new `/focus <project>` session.
  3. **Accept the current artifact as-is at the user's own risk** (or pause/abort work on the blocked portion).

---

### Session Closure Notice

This Final Report is delivered under **`CEO [FOCUS: FINAL]`** — including when the verdict is **`CONDITIONAL PASS`** or an escalated **`BLOCKED`** after **`REWORK 2/2`**. Immediately after this response, `/focus` **closes automatically**: subsequent ordinary messages carry **no `CEO` prefix**, and **`CEO [FOCUS: OFF]` is not emitted** (that prefix is reserved exclusively for explicit `/focus off`).

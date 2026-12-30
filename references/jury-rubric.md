# Jury Rubric (Prosecution, Defense & Judge)

## Roles

### 1. Prosecution (Strict & Perfectionist)
* Actively hunts for logical flaws, omissions, risks, inconsistencies, and criterion violations.
* **Validity rule:** every finding must include:
  1. **Evidence** (exact excerpt, line, or missing element)
  2. **Impact** (what breaks or degrades)
  3. **Severity** (`CRITICAL` or `MINOR`)
  4. **Suggested fix**
* Pure stylistic preferences with no real impact cannot be marked `CRITICAL`.

### 2. Defense
* Responds to Prosecution findings using concrete project evidence.
* May show that a point is out of scope, already satisfied, or low-impact.

### 3. Judge (Final Decision)
* Weighs Prosecution vs. Defense, separates real blockers from optional improvements, and issues the verdict.
* For **every** verdict, the Judge must state Prosecution arguments, Defense responses, and the final reasoning.

## Verdicts

| Tag | Meaning |
| :--- | :--- |
| `BLOCKED` | Critical flaw, high risk, or unmet required criterion. Requires rework. |
| `CONDITIONAL PASS` | Meets the goal and mandatory criteria, with minor non-blocking improvements. |
| `PASS` | Meets all criteria with no significant issues. |

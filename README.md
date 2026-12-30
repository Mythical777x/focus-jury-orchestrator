# focus-jury-orchestrator (v2.1)

[English](#english) | [Português](#português)

---

## English

A Markdown-based skill for running an explicit **`/focus`** two-phase project workflow with project-scoped context, installed-skill inventory before suggesting external repositories, controllable criteria, independent QA, a consolidating Manager, and a **three-role Jury** (`Prosecution`, `Defense`, and `Judge`).

Repository files are maintained in **English** for standardization across platforms. **Replies follow the user's language** (for example, Portuguese when the user writes in pt-BR), while protocol tokens remain in English: canary prefixes (`CEO [FOCUS: ...]`), session states, `/focus` commands, schema tags (`REQUIRED`, `OPTIONAL`, `SESSION`, `PROJECT`), severity tags (`CRITICAL`, `MAJOR`, `MINOR`), QA executed-test outcome tags (`PASSED`, `FAILED`, `UNVERIFIED` — distinct from Jury verdict `PASS`; `UNVERIFIED` means **executed, but inconclusive**), and Phase 2 verdict tags (`PASS`, `CONDITIONAL PASS`, `BLOCKED`).

### Key Features
* **Explicit activation (`/focus <project>`):** never activates automatically just because a request involves a complex project.
* **Two-phase pipeline with separated roles:** builders cannot judge their own work; `Chief Planner`, `Specialists`, `QA Tester`, `Manager`, and the three-role Jury stay distinct.
* **Project-scoped context:** excludes past conversations, global profile, and external memories by default (except platform basics, safety, and language). External context is requested **only after Phase 1 approval** and with explicit user permission.
* **Skill mapping before external search:** inventories installed skills first (Step 0 inside Phase 1) and searches external GitHub repositories only for real gaps, marking anything unverifiable as `unverified`.
* **Controllable, protected criteria:** 5-field schema (`ID`, `Source`, `Text`, `Classification`, `Scope`), protection for mutable `REQUIRED` criteria (`project`, `user`, and approved `prosecution`), topic-based immutability with auto-correction for integrity, authorization, and destructive-action safety, and a unified `Criteria Change Log`.
* **Core Integrity rule:** zero fabrication of facts, links, star counts, licenses, maintenance status, or test results—never pretend an unexecuted check ran or passed; `PASSED`, `FAILED`, and `UNVERIFIED` apply strictly to executed QA checks.
* **Explicit `CEO` state prefixes:** tracks all 7 session states, including `REWORK 1/2`, `REWORK 2/2`, `FINAL`, and `OFF` (only on explicit `/focus off`).

### Roles (Strict Separation)
* **Chief Planner:** defines scope, objective, deliverables, constraints, dependencies, success criteria, planned scale (calibrated to risk and complexity), subtasks, and minimal briefings. Defends the plan in Phase 1 and executes at most **one** internal plan revision if a material flaw triggers it.
* **Specialists:** one per needed domain; headcount and execution depth scale with complexity and risk. Receive only minimal task briefings with defined inputs, outputs, dependencies, and interfaces. Cannot judge their own work.
* **QA Tester:** separate from `Prosecution`. Tries to break the result (edge cases, errors, contradictions, missing requirements). Logs **`PASSED`**, **`FAILED`**, and **`UNVERIFIED`** strictly for **actually executed** checks (`UNVERIFIED` means **executed, but inconclusive**; `PASSED` is distinct from Jury verdict `PASS`), keeping **unexecuted** checks separate as **`Reviewed only / Static trace (NOT executed)`** or **`Not verifiable`**.
* **Manager:** tracks execution, consolidates `Specialists` and `QA Tester` outputs, and verifies integration, coherence, completeness, and deviations from the approved plan (including approved scale and cost bounds). Does **not** replace the Jury.
* **Jury (both phases):**
  * **Prosecution:** strict and perfectionist; every valid finding requires **evidence**, **impact**, **severity** (`CRITICAL`, `MAJOR`, or `MINOR`), and **suggested fix**. In Phase 1, new proposed criteria enter the package normally before approval; in Phase 2 audits, new proposals have no retroactive effect on the current verdict.
  * **Defense:** responds using concrete project evidence (strengths, feasibility, mitigations, out-of-scope or already satisfied claims).
  * **Judge:** weighs both sides impartially; in Phase 2, decides whether a Prosecution proposal derives from an already active criterion (citing the origin **`ID`**, recording the derivation decision, and recording the **inherited classification** without promoting `OPTIONAL`, treating reasonable doubt as a new criterion); and issues the Phase 1 recommendation or the Phase 2 verdict.

### Workflow
1. **Phase 1 — Planning (`CEO [FOCUS: PHASE 1]`):**
   * **Step 0 (inside Phase 1):** inventory installed skills first, then perform a bounded external GitHub search only for real gaps—verifying existence, direct link, license, active maintenance, and direct utility. Mark anything unverifiable as `unverified`; never invent details or install without separate approval and prior audit.
   * **Chief Planner plan:** scope, planned scale (flagging unusually expensive expansions in time, cost, or tokens for separate explicit approval), subtasks, minimal briefings, initial 5-field criteria table (logging any `OPTIONAL` → immutable `REQUIRED` auto-corrections in the `Criteria Change Log`), and open questions that external context could resolve (without fetching it yet).
   * **Phase 1 Jury review (no final verdict):** `Prosecution`, `Defense`, and `Judge` evaluate the plan (new Phase 1 `Prosecution` proposals enter the package normally before approval) and deliver **pros, cons, key risks, suggested mitigations, and a recommendation** (`proceed`, `proceed with mitigations`, or `do not proceed`). Never emits `PASS`, `CONDITIONAL PASS`, or `BLOCKED` in Phase 1. If a material flaw triggers revision, the `Chief Planner` revises **once** and the Jury re-evaluates only the changed parts; if still `do not proceed`, the revised plan and remaining divergence go to `AWAITING APPROVAL` for the user's decision.
2. **Approval Gate (`CEO [FOCUS: AWAITING APPROVAL]`):**
   * Waits for user approval (or decision on remaining divergence).
   * Accepts both **`/focus criteria add`** and **`/focus criteria remove`** under normal protections (logged in the `Criteria Change Log`). If a valid change materially alters the plan, **re-presents only the affected parts and runs partial Jury re-evaluation on those parts before approval**.
   * **Only after** initial plan approval, if external context questions exist, asks permission to consult **only** the listed relevant snippets.
   * If the user **declines**, proceeds directly to `PHASE 2` using **project-scoped context only** (without re-asking or blocking). If the user **approves** and retrieved snippets materially alter the plan, updates only the affected parts (re-presenting them for partial Jury re-evaluation) and requests re-approval.
3. **Phase 2 — Execution & Audit (`CEO [FOCUS: PHASE 2]`):**
   * Accepts pre-audit criteria adjustments → `Specialists` execute minimal briefings within approved scale/cost bounds → `QA Tester` tests/attempts to break the output (`PASSED`/`FAILED`/`UNVERIFIED` for executed checks vs. not executed) → `Manager` audits integration, completeness, and plan deviations → **Final Jury Audit (1/3)**.
4. **Rework (`CEO [FOCUS: REWORK 1/2]` / `CEO [FOCUS: REWORK 2/2]`):**
   * If `BLOCKED`, runs up to **2 rework rounds** (**maximum 3 final audits** total), scaling rework strictly to clear the blockers (separate approval for unusually expensive expansions). Post-audit criteria changes require explicit confirmation, are recorded in the `Criteria Change Log`, apply only to the next audit, and do not reset caps. If still `BLOCKED` after `REWORK 2/2` (Audit 3/3), stops automatically and escalates in the Final Report.
5. **Final Report & Auto-Closure (`CEO [FOCUS: FINAL]`):**
   * Delivers the complete **11-section Final Report** (using `references/report-template.md`) for `PASS`, `CONDITIONAL PASS`, or escalated `BLOCKED` after `REWORK 2/2`.
   * Closes `/focus` automatically right afterward (no prefix on later normal messages). `CEO [FOCUS: OFF]` is **not** emitted on automatic closure.

### Commands
* `/focus <project>` — Opens a new session in `PHASE 1` (quotes optional). If a session is already active or paused, **does not** silently replace, erase, or discard it; reports the current state and asks whether to continue, resume (if paused), or close with `/focus off` before opening another.
* `/focus status` — Shows current state, previous state (if paused), rework rounds (`X/2`), final audits (`Y/3`), planned/approved scale, external context status, and active criteria summary. Works while `PAUSED` without resuming (responds with `CEO [FOCUS: PAUSED]`).
* `/focus pause` — Behavioral rule: stops starting new pipeline steps, reports any external work still in progress (does **not** promise guaranteed technical suspension of subagents or external processes), and confirms with `CEO [FOCUS: PAUSED]`. Ordinary micro-adjustments without `/focus` carry no prefix.
* `/focus resume` — Exits `PAUSED` and resumes the previous state and prefix within the same session or when persisted state is available. In another chat, reconstructs from the visible summary and discloses limitations.
* `/focus off` — Emergency exit: aborts the active or paused session, clears state, and responds **once** with `CEO [FOCUS: OFF]`. No prefix appears afterward.
* `/focus criteria add <criterion>` — Adds a criterion in `PHASE 1`, `AWAITING APPROVAL`, or `PHASE 2` before Audit 1/3. During `AWAITING APPROVAL`, enters the gate package under normal protections (logged in the `Criteria Change Log`); if it materially alters the plan, **re-present and have the Jury re-evaluate only the affected parts before approval**. During `REWORK`, counts as a post-audit change (confirmation + `Criteria Change Log` + next audit only). While `PAUSED`, responds with `CEO [FOCUS: PAUSED]` requiring `/focus resume`, without resuming.
* `/focus criteria list` — Lists all active criteria (`ID`, `Source`, `Text`, `Classification`, `Scope`). Works while `PAUSED` without resuming (responds with `CEO [FOCUS: PAUSED]`).
* `/focus criteria remove <id or name>` — Removes a mutable criterion when allowed during `PHASE 1`, `AWAITING APPROVAL`, or `PHASE 2` before Audit 1/3. Topic-immutable criteria (**integrity**, **authorization**, **safety against destructive actions**) cannot be removed regardless of `Source` or initial classification; `OPTIONAL` criteria touching those topics auto-correct to immutable `REQUIRED` and are logged. Mutable `REQUIRED` criteria (`project`, `user`, or approved `prosecution`) require explicit confirmation and logging in the `Criteria Change Log`. During `AWAITING APPROVAL`, if a valid removal materially alters the plan, **re-present and have the Jury re-evaluate only the affected parts before approval**. During `REWORK`, counts as a post-audit change (confirmation + log + next audit only). While `PAUSED`, responds with `CEO [FOCUS: PAUSED]` requiring `/focus resume`, without resuming.

*Session-management commands (`status`, `pause`, `resume`, `off`, `criteria ...`) never create a new session and never require `<project>`. If no session exists, reply briefly with no active-phase `CEO` prefix.*

### States & `CEO` Canary Prefixes

| State | Prefix | Notes |
| :--- | :--- | :--- |
| `PHASE 1` | `CEO [FOCUS: PHASE 1]` | Skill mapping (`Step 0`), bounded external search, plan/scale/briefings, criteria, external questions, Phase 1 Jury review (and optional single revision). |
| `AWAITING APPROVAL` | `CEO [FOCUS: AWAITING APPROVAL]` | Plan approval (or remaining divergence decision), `criteria add`/`remove` under normal protections (partial re-evaluation if material), external context permission, and re-approval if retrieved context materially alters the plan. |
| `PHASE 2` | `CEO [FOCUS: PHASE 2]` | Pre-audit criteria tweaks, execution, QA (`PASSED`/`FAILED`/`UNVERIFIED` vs. not executed), Manager integration audit, and Final Jury Audit 1/3. |
| `REWORK` | `CEO [FOCUS: REWORK 1/2]` / `CEO [FOCUS: REWORK 2/2]` | Fix rounds, affected QA/Manager checks, and Audits 2/3 and 3/3 after `BLOCKED`. |
| `PAUSED` | `CEO [FOCUS: PAUSED]` | Printed on `/focus pause` confirmation and on `/focus` management commands during pause (`status`, `criteria list`, and notices blocking `criteria add`/`remove` until `/focus resume`). Behavioral pause only; ordinary micro-adjustments without `/focus` carry no prefix. |
| `FINAL` | `CEO [FOCUS: FINAL]` | Mandatory 11-section Final Report (including `CONDITIONAL PASS` and escalated `BLOCKED` after `REWORK 2/2`), then auto-closes. |
| `OFF` | `CEO [FOCUS: OFF]` | Printed **once** only in response to `/focus off`; disappears afterward. |

### Criteria, Severities & Audit Rules
* **Schema (5 fields):** `ID`, `Source` (`integrity`, `authorization`, `safety`, `project`, `user`, `prosecution`), `Text`, `Classification` (`REQUIRED` or `OPTIONAL`), and `Scope` (`SESSION` by default; `PROJECT` only when explicitly requested and supported by the platform).
* **Immutability by topic & auto-correction:** any criterion touching **integrity**, **authorization**, or **safety against destructive actions** is immutable for the entire session regardless of `Source` or initial classification—if mistakenly labeled `OPTIONAL`, it is automatically corrected to immutable `REQUIRED` and logged in the **`Criteria Change Log`**.
* **Mutable `REQUIRED` protection:** mutable `REQUIRED` criteria (`project`, `user`, or approved `prosecution`, when not touching an immutable topic) share the same protection: modification or removal requires **explicit user confirmation** and an entry in the **`Criteria Change Log`**.
* **`Criteria Change Log`:** records every addition, modification, removal, and `OPTIONAL` → immutable `REQUIRED` auto-correction across `PHASE 1`, `AWAITING APPROVAL`, `PHASE 2 (pre-audit)`, and post-audit / `REWORK` using 8 fields: `Entry ID`, `Criterion ID`, `Change Type`, `Before → After`, `Reason`, `Scope`, `Authority / Confirmation`, and `Stage / Audit Round`.
* **Derived vs. new criteria (Phase 1 vs. Phase 2):**
  * In **`PHASE 1`**, new `Prosecution` proposals enter the package normally before approval (subject to classification, protection, auto-correction, and `Criteria Change Log`).
  * In **`PHASE 2` audits**, new proposals have **no retroactive effect** on the current verdict. The **`Judge`** decides whether a point derives from an already **active** criterion—**citing the origin `ID`, recording the derivation decision, and recording the inherited classification** (`REQUIRED` or `OPTIONAL`).
  * **Derived from `OPTIONAL` (no promotion):** stays `OPTIONAL`. If unmet, it yields a `MAJOR` finding and may lead to `CONDITIONAL PASS`, **never** an automatic `BLOCKED`. It blocks **only** if the exact same fact independently violates a separate `REQUIRED` or immutable criterion—cited explicitly by the `Judge`.
  * **Reasonable doubt:** treated as a **new criterion** with zero effect on the current verdict; activates only for the next audit (if any) after explicit user confirmation and logging in the `Criteria Change Log`.
* **Severities & unmet relevant `OPTIONAL` criteria:** `CRITICAL` blocks automatically; `MAJOR` is relevant and does not automatically block unless it violates a `REQUIRED`/immutable criterion; `MINOR` is small/optional and non-blocking. An unmet relevant `OPTIONAL` criterion (including derived from `OPTIONAL`) cannot produce `PASS` and never produces `BLOCKED` solely for being optional—the `Judge` chooses `CONDITIONAL PASS` (with the `MAJOR` reservation recorded) or `BLOCKED` **only** if a separate `CRITICAL` flaw or `REQUIRED`/immutable violation exists.

### Phase 2 Verdicts & Rework Cap
* **`PASS`** — All `REQUIRED` (and immutable) criteria and relevant `OPTIONAL` criteria are met; no unresolved `CRITICAL` flaws or `MAJOR` reservations remain → `FINAL`.
* **`CONDITIONAL PASS`** — Goal and all `REQUIRED` (and immutable) criteria are met; zero `CRITICAL` flaws; may include non-blocking `MAJOR` reservations (including an unmet relevant `OPTIONAL` criterion or one derived from `OPTIONAL`) or `MINOR` items → closes directly in `FINAL` (optional improvements stay outside `/focus`).
* **`BLOCKED`** — Any unmet `REQUIRED`/immutable criterion, upheld `CRITICAL` flaw, QA-confirmed breaking failure, unauthorized action/install/expensive expansion, or an executed-but-inconclusive (`UNVERIFIED`) or unexecuted (`Not verifiable`) `REQUIRED` check leaving unacceptable risk → `REWORK 1/2` → `REWORK 2/2` (max **2** rework rounds after the first `BLOCKED`, **3** final audits total). If still `BLOCKED` after Audit 3/3, stops and escalates to the user in `FINAL`.

### Authorization Limits & Scale Guard
Specialist count, execution/QA depth, and rework effort scale strictly with **complexity and risk**. Approving Phase 1 does **not** authorize:
* purchases or financial commitments;
* deletions or destructive changes;
* external messages or third-party actions;
* installing external skills or repositories (requires separate explicit approval and prior audit);
* unusually expensive expansions in time, cost, or tokens (requires separate explicit approval).

### Installation by Surface
* **Claude & Gemini CLI (Open Agent Skills Format):** place a folder named **`focus-jury-orchestrator/`** containing `SKILL.md` (with its YAML frontmatter intact) and `references/` (`jury-rubric.md` and `report-template.md`) in the skills directory defined by your surface's official documentation. No unverified fixed directory path is assumed here—other surfaces may require an adapter or manual setup.
* **ChatGPT / Codex:** follow **`adapters/chatgpt/README.md`**. Environments compatible with Agent Skills/Codex can use the canonical `focus-jury-orchestrator/` folder per their official docs; ChatGPT surfaces without native skill-folder support use manual setup (instructions and/or attached reference files depending on surface, account, and plan). `/focus` is a text protocol trigger, **not** a guaranteed native ChatGPT command.
* **Muse:** follow **`adapters/muse/README.md`**. Install to **`~/workspace/custom-skills/focus_jury_orchestrator/`** containing:
  * `skill.yaml` (exact unmodified copy of `adapters/muse/skill.yaml` — no `version`, `entrypoint`, or extra fields);
  * `SKILL.md` (body of root `SKILL.md` **without** the top YAML frontmatter block);
  * `references/` (`jury-rubric.md` and `report-template.md`).

### Repository Structure
```text
focus-jury-orchestrator/
├── adapters/
│   ├── chatgpt/
│   │   └── README.md         # ChatGPT & Codex manual / compatible setup guide
│   └── muse/
│       ├── README.md         # Muse install guide (~/workspace/custom-skills/...)
│       └── skill.yaml        # Exact Muse metadata
├── references/
│   ├── jury-rubric.md        # Roles, severities, criteria & verdict rubric
│   └── report-template.md    # Mandatory 11-section final report template
├── LICENSE
├── README.md
└── SKILL.md                  # Canonical skill (YAML frontmatter + full protocol)
```

### Honest Limitations
* **Memory isolation is instruction-based:** the protocol directs the model to stay project-scoped, but it cannot override host-level memory or system context injected by the platform. There is **no guarantee of absolute zero-memory isolation**.
* **State persistence & cross-chat resumption:** `Scope: PROJECT` criteria and persistent session files (`Criteria Change Log` and state) apply only when explicitly requested and supported by the platform. Otherwise, state stays in a visible summary in chat—there is **no guarantee of exact resumption across separate chats**.
* **Tools, QA & verification:** past-chat search, web verification, and code execution depend on the active surface, account, plan, and tools. Unchecked external repositories are marked `unverified`; `UNVERIFIED` QA outcomes apply **only** to executed-but-inconclusive checks, while unexecuted checks stay separate as `Reviewed only / Static trace (NOT executed)` or `Not verifiable` and are never claimed as passed.
* **Subagents & Jury independence:** when a surface provides real isolated subagents, run roles separately. When it does not, run clearly separated sequential role passes and **disclose that limitation** in the Final Report without claiming full multi-agent independence.
* **Behavioral pause:** `/focus pause` prevents starting new pipeline steps and reports external work still running—it does **not** technically guarantee stopping external processes or subagents.
* **No inflated promises:** this repository does **not** promise identical behavior across every platform/surface or guaranteed token savings.

### License
MIT

---

## Português

Skill em Markdown para executar um fluxo explícito de projetos **`/focus`** em duas fases, com contexto restrito ao projeto, inventário de skills instaladas antes de sugerir repositórios externos, critérios controláveis, QA independente, `Manager` consolidador e um **Júri em três papéis** (`Prosecution`, `Defense` e `Judge`).

Os arquivos do repositório ficam em **inglês** para padronização entre plataformas. **As respostas seguem o idioma do usuário** (por exemplo, português quando você escreve em pt-BR), mantendo em inglês os tokens do protocolo: prefixos canários (`CEO [FOCUS: ...]`), estados da sessão, comandos `/focus`, tags de esquema (`REQUIRED`, `OPTIONAL`, `SESSION`, `PROJECT`), gravidades (`CRITICAL`, `MAJOR`, `MINOR`), resultados de testes executados do QA (`PASSED`, `FAILED`, `UNVERIFIED` — distintos do veredito `PASS` do Júri; `UNVERIFIED` significa **executado, porém inconclusivo**) e vereditos da Fase 2 (`PASS`, `CONDITIONAL PASS`, `BLOCKED`).

### Principais Recursos
* **Ativação explícita (`/focus <project>`):** nunca dispara automaticamente apenas porque a solicitação envolve um projeto complexo.
* **Pipeline em duas fases com papéis separados:** quem constrói não julga o próprio trabalho; `Chief Planner`, `Specialists`, `QA Tester`, `Manager` e o Júri permanecem distintos.
* **Contexto restrito ao projeto:** conversas anteriores, perfil global e memórias externas ficam fora por padrão (exceto funcionamento básico da plataforma, segurança e idioma). Contexto externo só é pedido **após a aprovação da Fase 1** e com permissão explícita.
* **Mapeamento de skills antes de busca externa:** inventaria primeiro as skills já instaladas (`Step 0` dentro da Fase 1) e pesquisa repositórios externos no GitHub apenas para lacunas reais, marcando o que não puder ser verificado como `unverified`.
* **Critérios controláveis e protegidos:** esquema de 5 campos (`ID`, `Source`, `Text`, `Classification`, `Scope`), proteção dos critérios `REQUIRED` mutáveis (`project`, `user` e `prosecution` aprovados), imutabilidade por tema com autocorreção para integridade, autorização e segurança contra ações destrutivas, e um `Criteria Change Log` unificado.
* **Regra de Integridade (`Core Integrity`):** zero fabricação de fatos, links, estrelas, licenças, status de manutenção ou resultados de testes — nunca finge que um check não executado rodou ou passou; `PASSED`, `FAILED` e `UNVERIFIED` valem somente para checks realmente executados pelo QA.
* **Prefixos `CEO` explícitos:** acompanha os 7 estados da sessão, incluindo `REWORK 1/2`, `REWORK 2/2`, `FINAL` e `OFF` (exclusivo da resposta única ao `/focus off`).

### Papéis (Separação Estrita)
* **Chief Planner:** define escopo, objetivo, entregáveis, restrições, dependências, critérios de sucesso, escala prevista (calibrada a risco e complexidade), subtarefas e briefings mínimos. Defende o plano na Fase 1 e executa no máximo **uma** revisão interna se houver falha material.
* **Specialists:** um por domínio necessário; quantidade e profundidade escalam com complexidade e risco. Recebem apenas o briefing mínimo de sua tarefa, com entradas, saídas, dependências e interfaces definidas. Não julgam o próprio trabalho.
* **QA Tester:** papel separado da `Prosecution`. Tenta quebrar o resultado (casos extremos, erros, contradições e requisitos ausentes). Registra **`PASSED`**, **`FAILED`** e **`UNVERIFIED`** exclusivamente para checks **realmente executados** (`UNVERIFIED` significa **executado, porém inconclusivo**; `PASSED` é distinto do veredito `PASS` do Júri), mantendo checks **não executados** separados em **`Reviewed only / Static trace (NOT executed)`** ou **`Not verifiable`**.
* **Manager:** acompanha a execução, consolida `Specialists` e `QA Tester` e verifica integração, coerência, completude e desvios do plano aprovado (incluindo limites aprovados de escala e custo). **Não** substitui o Júri.
* **Júri (nas duas fases):**
  * **Prosecution:** rigorosa e perfeccionista; cada achado válido exige **evidência**, **impacto**, **gravidade** (`CRITICAL`, `MAJOR` ou `MINOR`) e **correção sugerida**. Na Fase 1, critérios novos propostos entram normalmente antes da aprovação; nas auditorias da Fase 2, propostas novas não têm efeito retroativo no veredito atual.
  * **Defense:** responde com evidências concretas do projeto (pontos fortes, viabilidade, mitigações, itens fora de escopo ou já atendidos).
  * **Judge:** pondera ambos os lados com imparcialidade; na Fase 2, decide se uma proposta da `Prosecution` deriva de um critério já ativo (citando o **`ID` de origem**, registrando a decisão de derivação e a **classificação herdada**, sem promover `OPTIONAL`, tratando dúvida razoável como critério novo); e emite a recomendação da Fase 1 ou o veredito da Fase 2.

### Fluxo de Execução
1. **Fase 1 — Planejamento (`CEO [FOCUS: PHASE 1]`):**
   * **Step 0 (dentro da Fase 1):** inventaria primeiro as skills instaladas e só então faz busca externa limitada no GitHub para lacunas reais — verificando existência, link direto, licença, manutenção ativa e utilidade direta. Marca o que não puder ser verificado como `unverified`; nunca inventa detalhes nem instala sem aprovação separada e auditoria prévia.
   * **Plano do Chief Planner:** escopo, escala prevista (sinalizando expansões incomumente caras em tempo, custo ou tokens para aprovação separada), subtarefas, briefings mínimos, tabela inicial de critérios com 5 campos (registrando eventuais autocorreções `OPTIONAL` → `REQUIRED` imutável no `Criteria Change Log`) e dúvidas que contexto externo poderia resolver (sem buscar ainda).
   * **Avaliação do Júri na Fase 1 (sem veredito final):** `Prosecution`, `Defense` e `Judge` avaliam o plano (propostas novas da `Prosecution` na Fase 1 entram normalmente antes da aprovação) e entregam **prós, contras, riscos, mitigações e uma recomendação** (`proceed`, `proceed with mitigations` ou `do not proceed`). Nunca emite `PASS`, `CONDITIONAL PASS` ou `BLOCKED` na Fase 1. Se houver falha material, o `Chief Planner` revisa **uma única vez** e o Júri reavalia só as partes alteradas; se ainda recomendar `do not proceed`, o plano revisado e a divergência remanescente vão para `AWAITING APPROVAL` para decisão do usuário.
2. **Gate de Aprovação (`CEO [FOCUS: AWAITING APPROVAL]`):**
   * Aguarda aprovação do plano (ou decisão sobre divergência remanescente).
   * Aceita tanto **`/focus criteria add`** quanto **`/focus criteria remove`** sob as proteções normais (registrados no `Criteria Change Log`). Se uma alteração válida mudar materialmente o plano, **reapresenta somente as partes afetadas e faz o Júri reavaliar somente essas partes antes da aprovação**.
   * **Somente após** a aprovação inicial do plano, se houver dúvidas externas, pede permissão para buscar **apenas** os trechos relevantes listados.
   * Se você **recusar**, segue direto para a Fase 2 usando **apenas o contexto do projeto** (sem reperguntar nem bloquear). Se você **aprovar** e os trechos alterarem materialmente o plano, atualiza somente as partes afetadas (reapresentando-as para reavaliação parcial do Júri) e pede nova aprovação.
3. **Fase 2 — Execução e Auditoria (`CEO [FOCUS: PHASE 2]`):**
   * Aceita ajustes de critérios pré-auditoria → `Specialists` executam os briefings mínimos dentro da escala/custo aprovados → `QA Tester` tenta quebrar o resultado (`PASSED`/`FAILED`/`UNVERIFIED` para checks executados vs. não executados) → `Manager` audita integração, completude e desvios do plano → **Auditoria Final do Júri (1/3)**.
4. **Retrabalho (`CEO [FOCUS: REWORK 1/2]` / `CEO [FOCUS: REWORK 2/2]`):**
   * Em caso de `BLOCKED`, faz até **2 rodadas de correção** (**máximo de 3 auditorias finais**), dimensionando o esforço estritamente aos bloqueios (aprovação separada para expansões incomumente caras). Alterações pós-auditoria exigem confirmação explícita, entram no `Criteria Change Log`, valem apenas para a próxima auditoria e não zeram os limites. Se continuar `BLOCKED` após `REWORK 2/2` (Auditoria 3/3), para automaticamente e escala no relatório final.
5. **Relatório Final e Encerramento Automático (`CEO [FOCUS: FINAL]`):**
   * Entrega o **relatório completo de 11 seções** (usando `references/report-template.md`) para `PASS`, `CONDITIONAL PASS` ou `BLOCKED` escalado após `REWORK 2/2`.
   * Encerra o `/focus` automaticamente logo em seguida (mensagens normais seguintes ficam sem prefixo). `CEO [FOCUS: OFF]` **não** é emitido no encerramento automático.

### Comandos
* `/focus <project>` — Abre uma nova sessão em `PHASE 1` (aspas opcionais). Se já houver sessão ativa ou pausada, **não** a substitui, apaga ou descarta silenciosamente; informa o estado atual e pergunta se você quer continuar, retomar (se pausada) ou encerrar com `/focus off` antes de abrir outra.
* `/focus status` — Mostra estado atual, estado anterior (se pausado), rodadas de retrabalho (`X/2`), auditorias finais (`Y/3`), escala prevista/aprovada, status do contexto externo e resumo dos critérios ativos. Funciona em `PAUSED` sem retomar (responde com `CEO [FOCUS: PAUSED]`).
* `/focus pause` — Regra comportamental: para de iniciar novas etapas do pipeline, informa trabalho externo ainda em andamento (**não** promete suspensão técnica garantida de subagentes ou processos externos) e confirma com `CEO [FOCUS: PAUSED]`. Microajustes comuns sem `/focus` ficam sem prefixo.
* `/focus resume` — Sai de `PAUSED` e retoma o estado e prefixo anteriores dentro da mesma sessão ou quando houver estado persistido. Em outro chat, reconstrói a partir do resumo visível e declara as limitações.
* `/focus off` — Saída de emergência: aborta a sessão ativa ou pausada, limpa o estado e responde **uma única vez** com `CEO [FOCUS: OFF]`. Nenhum prefixo aparece depois.
* `/focus criteria add <critério>` — Adiciona critério em `PHASE 1`, `AWAITING APPROVAL` ou `PHASE 2` antes da Auditoria 1/3. Durante `AWAITING APPROVAL`, entra no pacote do gate sob as proteções normais (registrado no `Criteria Change Log`); se alterar materialmente o plano, **reapresente e faça o Júri reavaliar somente as partes afetadas antes da aprovação**. Em `REWORK`, conta como alteração pós-auditoria (confirmação + `Criteria Change Log` + próxima auditoria). Em `PAUSED`, responde com `CEO [FOCUS: PAUSED]` exigindo `/focus resume`, sem retomar.
* `/focus criteria list` — Lista todos os critérios ativos (`ID`, `Source`, `Text`, `Classification`, `Scope`). Funciona em `PAUSED` sem retomar (responde com `CEO [FOCUS: PAUSED]`).
* `/focus criteria remove <id ou nome>` — Remove critério mutável quando permitido em `PHASE 1`, `AWAITING APPROVAL` ou `PHASE 2` antes da Auditoria 1/3. Critérios imutáveis pelo tema (**integridade**, **autorização**, **segurança contra ações destrutivas**) não podem ser removidos independentemente de `Source` ou classificação inicial; critérios `OPTIONAL` nesses temas são corrigidos automaticamente para `REQUIRED` imutável e registrados. Critérios `REQUIRED` mutáveis (`project`, `user` ou `prosecution` aprovados) exigem confirmação explícita e registro no `Criteria Change Log`. Durante `AWAITING APPROVAL`, se uma remoção válida alterar materialmente o plano, **reapresente e faça o Júri reavaliar somente as partes afetadas antes da aprovação**. Em `REWORK`, conta como alteração pós-auditoria (confirmação + registro + próxima auditoria). Em `PAUSED`, responde com `CEO [FOCUS: PAUSED]` exigindo `/focus resume`, sem retomar.

*Comandos de sessão (`status`, `pause`, `resume`, `off`, `criteria ...`) nunca criam uma nova sessão e nunca exigem `<project>`. Se não houver sessão ativa, responda brevemente sem prefixo `CEO` de fase ativa.*

### Estados e Prefixos `CEO`

| Estado | Prefixo | Observações |
| :--- | :--- | :--- |
| `PHASE 1` | `CEO [FOCUS: PHASE 1]` | Mapeamento de skills (`Step 0`), busca externa limitada, plano/escala/briefings, critérios, dúvidas externas e avaliação do Júri (mais revisão única, se acionada). |
| `AWAITING APPROVAL` | `CEO [FOCUS: AWAITING APPROVAL]` | Aprovação do plano (ou decisão sobre divergência remanescente), `criteria add`/`remove` sob proteções normais (reavaliação parcial se material), permissão para contexto externo e reaprovação se houver alteração material. |
| `PHASE 2` | `CEO [FOCUS: PHASE 2]` | Ajustes de critérios pré-auditoria, execução, QA (`PASSED`/`FAILED`/`UNVERIFIED` vs. não executados), auditoria de integração do `Manager` e Auditoria Final 1/3. |
| `REWORK` | `CEO [FOCUS: REWORK 1/2]` / `CEO [FOCUS: REWORK 2/2]` | Rodadas de correção, checagens afetadas de QA/`Manager` e Auditorias 2/3 e 3/3 após `BLOCKED`. |
| `PAUSED` | `CEO [FOCUS: PAUSED]` | Exibido na confirmação de `/focus pause` e em comandos de gestão durante a pausa (`status`, `criteria list` e avisos bloqueando `criteria add`/`remove` até `/focus resume`). Pausa apenas comportamental; microajustes comuns sem `/focus` ficam sem prefixo. |
| `FINAL` | `CEO [FOCUS: FINAL]` | Relatório final obrigatório de 11 seções (incluindo `CONDITIONAL PASS` e `BLOCKED` escalado após `REWORK 2/2`), seguido de encerramento automático. |
| `OFF` | `CEO [FOCUS: OFF]` | Exibido **uma única vez** somente na resposta a `/focus off`; desaparece em seguida. |

### Regras de Critérios, Gravidades e Auditoria
* **Esquema (5 campos):** `ID`, origem (`Source`: `integrity`, `authorization`, `safety`, `project`, `user`, `prosecution`), texto (`Text`), classificação (`Classification`: `REQUIRED` ou `OPTIONAL`) e escopo (`Scope`: `SESSION` por padrão; `PROJECT` somente quando pedido explicitamente e suportado pela plataforma).
* **Imutabilidade por tema e autocorreção:** qualquer critério de **integridade**, **autorização** ou **segurança contra ações destrutivas** é imutável durante toda a sessão independentemente de `Source` ou classificação inicial — se nascer como `OPTIONAL` por erro, é corrigido automaticamente para `REQUIRED` imutável e registrado no **`Criteria Change Log`**.
* **Proteção de `REQUIRED` mutáveis:** critérios `REQUIRED` mutáveis (`project`, `user` e `prosecution` aprovados, quando não tocam tema imutável) têm a mesma proteção: só mudam ou saem com **confirmação explícita** e registro no **`Criteria Change Log`**.
* **`Criteria Change Log`:** registra toda adição, modificação, remoção e autocorreção `OPTIONAL` → `REQUIRED` imutável em `PHASE 1`, `AWAITING APPROVAL`, `PHASE 2 (pre-audit)` e pós-auditoria / `REWORK` com 8 campos: `Entry ID`, `Criterion ID`, `Change Type`, `Before → After`, `Reason`, `Scope`, `Authority / Confirmation` e `Stage / Audit Round`.
* **Critérios derivados vs. novos (Fase 1 vs. Fase 2):**
  * Na **`PHASE 1`**, propostas novas da `Prosecution` entram normalmente no pacote antes da aprovação (sujeitas a classificação, proteção, autocorreção e `Criteria Change Log`).
  * Nas **auditorias da `PHASE 2`**, propostas novas **não têm efeito retroativo** no veredito atual. O **`Judge`** decide se o ponto deriva de um critério já **ativo** — **citando o `ID` de origem, registrando a decisão de derivação e registrando a classificação herdada** (`REQUIRED` ou `OPTIONAL`).
  * **Derivado de `OPTIONAL` (sem promoção):** permanece `OPTIONAL`. Se não cumprido, gera achado `MAJOR` e pode levar a `CONDITIONAL PASS`, **nunca** `BLOCKED` automático. Só bloqueia se o mesmo fato violar independentemente um critério `REQUIRED` ou imutável separado — citado explicitamente pelo `Judge`.
  * **Dúvida razoável:** tratado como **critério novo**, sem efeito no veredito atual; só passa a valer na próxima auditoria (se houver) após confirmação explícita e registro no `Criteria Change Log`.
* **Gravidades e `OPTIONAL` relevante:** `CRITICAL` bloqueia automaticamente; `MAJOR` é relevante, mas não bloqueia automaticamente se não violar critério obrigatório/imutável; `MINOR` é pendência pequena ou opcional e não bloqueia. Critério `OPTIONAL` relevante não cumprido (incluindo derivado de `OPTIONAL`) impede `PASS` e nunca gera `BLOCKED` apenas por ser opcional — o `Judge` escolhe `CONDITIONAL PASS` (com a ressalva `MAJOR` registrada) ou `BLOCKED` **apenas** se houver defeito `CRITICAL` ou violação de critério `REQUIRED`/imutável separado.

### Vereditos da Fase 2 e Limite de Retrabalho
* **`PASS`** — Todos os critérios `REQUIRED` (e imutáveis) e os `OPTIONAL` relevantes foram cumpridos; sem falhas `CRITICAL` nem ressalvas `MAJOR` pendentes → `FINAL`.
* **`CONDITIONAL PASS`** — Objetivo e todos os critérios `REQUIRED` (e imutáveis) cumpridos; zero falhas `CRITICAL`; pode conter ressalvas `MAJOR` não bloqueantes (incluindo `OPTIONAL` relevante não cumprido ou derivado de `OPTIONAL`) ou itens `MINOR` → encerra direto em `FINAL` (melhorias opcionais ficam fora do `/focus`).
* **`BLOCKED`** — Critério `REQUIRED`/imutável não cumprido, falha `CRITICAL` mantida pelo `Judge`, quebra confirmada pelo QA, ação/instalação/expansão cara não autorizada, ou check `REQUIRED` executado e inconclusivo (`UNVERIFIED`) ou não executável (`Not verifiable`) com risco inaceitável → `REWORK 1/2` → `REWORK 2/2` (máximo de **2** rodadas de correção após o primeiro `BLOCKED` e **3** auditorias finais). Se seguir `BLOCKED` após a Auditoria 3/3, para e escala ao usuário em `FINAL`.

### Limites de Autorização e Escala
Quantidade de especialistas, profundidade de execução/QA e esforço de retrabalho escalam estritamente com **complexidade e risco**. Aprovar a Fase 1 **não** autoriza:
* compras ou compromissos financeiros;
* exclusões ou alterações destrutivas;
* mensagens externas ou ações em terceiros;
* instalação de skills ou repositórios externos (exige aprovação separada e auditoria prévia);
* expansões incomumente caras em tempo, custo ou tokens (exige aprovação separada).

### Instalação por Superfície
* **Claude e Gemini CLI (padrão aberto Agent Skills):** coloque uma pasta chamada **`focus-jury-orchestrator/`** contendo `SKILL.md` (com o frontmatter YAML intacto) e `references/` (`jury-rubric.md` e `report-template.md`) no diretório de skills indicado pela documentação oficial da sua superfície. Nenhum caminho fixo não verificado é presumido aqui — outras superfícies podem exigir adaptador ou instalação manual.
* **ChatGPT / Codex:** siga **`adapters/chatgpt/README.md`**. Ambientes compatíveis com Agent Skills/Codex podem usar a pasta canônica `focus-jury-orchestrator/` conforme a documentação oficial; superfícies do ChatGPT sem suporte nativo à pasta usam configuração manual (instruções e/ou arquivos de referência conforme superfície, conta e plano). `/focus` é um comando textual do protocolo, **não** um comando nativo garantido do ChatGPT.
* **Muse:** siga **`adapters/muse/README.md`**. Instale em **`~/workspace/custom-skills/focus_jury_orchestrator/`** contendo:
  * `skill.yaml` (cópia exata, sem alterações, de `adapters/muse/skill.yaml` — sem `version`, `entrypoint` ou campos extras);
  * `SKILL.md` (corpo do `SKILL.md` da raiz **sem** o bloco de frontmatter YAML do topo);
  * `references/` (`jury-rubric.md` e `report-template.md`).

### Estrutura do Repositório
```text
focus-jury-orchestrator/
├── adapters/
│   ├── chatgpt/
│   │   └── README.md         # Guia manual e de superfícies compatíveis (ChatGPT/Codex)
│   └── muse/
│       ├── README.md         # Guia de instalação no Muse (~/workspace/custom-skills/...)
│       └── skill.yaml        # Metadados exatos do Muse
├── references/
│   ├── jury-rubric.md        # Rubrica de papéis, gravidades, critérios e vereditos
│   └── report-template.md    # Template obrigatório do relatório final (11 seções)
├── LICENSE
├── README.md
└── SKILL.md                  # Skill canônica (frontmatter YAML + protocolo completo)
```

### Limitações Honestas
* **Isolamento de memória baseado em instruções:** o protocolo orienta o modelo a ficar restrito ao projeto, mas não substitui memória ou contexto de sistema injetado pela plataforma. **Não há promessa de zero memória absoluta.**
* **Persistência e retomada:** critérios `Scope: PROJECT` e arquivos de estado (`Criteria Change Log` e estado) dependem de pedido explícito e suporte da plataforma. Sem persistência, o estado fica em resumo visível no chat — **não há promessa de retomada exata entre chats distintos.**
* **Ferramentas, QA e verificação:** busca em conversas anteriores, verificação na web e execução de código dependem da superfície, conta, plano e ferramentas ativas. Repositórios não verificados são marcados como `unverified`; resultados `UNVERIFIED` do QA valem **apenas** para checks executados e inconclusivos, enquanto checks não executados ficam separados como `Reviewed only / Static trace (NOT executed)` ou `Not verifiable` e nunca são apresentados como aprovados.
* **Subagentes e independência do Júri:** quando houver subagentes isolados reais, execute os papéis separadamente. Quando não houver, execute passagens sequenciais claramente separadas e **declare essa limitação** no relatório final, sem alegar independência total.
* **Pausa comportamental:** `/focus pause` impede o início de novas etapas e exige informar trabalho externo ainda em andamento — **não** garante tecnicamente parar processos externos ou subagentes.
* **Sem promessas exageradas:** este repositório **não** promete compatibilidade idêntica em toda superfície nem economia garantida de tokens.

### Licença
MIT

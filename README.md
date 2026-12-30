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

## Installation
* **Claude / Gemini:** copy or import the root `SKILL.md` and the `references/` folder into your skills directory (or upload/paste `SKILL.md` directly in your project/custom instructions).
* **Muse:**
  1. Create a `focus_jury_orchestrator/` directory.
  2. Copy `adapters/muse/skill.yaml` into it.
  3. Copy the root `SKILL.md` **removing the top YAML frontmatter block** (`--- ... ---`).
  4. Copy the `references/` folder into `focus_jury_orchestrator/`.
* **ChatGPT:** paste the body of `SKILL.md` (along with the rules from `references/jury-rubric.md` if needed) into Custom Instructions or a Custom GPT.

## Repository Structure
```text
focus-jury-orchestrator/
├── adapters/
│   └── muse/
│       ├── README.md         # Muse install instructions
│       └── skill.yaml        # Muse metadata
├── references/
│   ├── jury-rubric.md        # Jury roles, rules & verdicts
│   └── report-template.md    # Mandatory final report template
├── LICENSE
├── README.md
└── SKILL.md                  # Canonical universal skill (Claude & Gemini)
```

## License
MIT

---

# focus-jury-orchestrator (v2) — Português

Skill universal em Markdown para orquestrar projetos com IA com foco rígido, contexto restrito ao projeto, mapeamento automático de skills e auditoria independente por um **Júri em três papéis** (Promotoria, Defesa e Juiz).

## Principais Recursos
* **Ativação explícita (`/focus`):** controla o estado do projeto com o prefixo canário `CEO [FOCUS: PHASE X]`.
* **Contexto restrito ao projeto:** mantém memórias externas fora por padrão; só pede permissão para buscar trechos relevantes de conversas anteriores após a aprovação da Fase 1.
* **Mapeamento inteligente de skills:** verifica primeiro as skills já instaladas e só sugere repositórios externos no GitHub se houver uma lacuna real.
* **Júri independente:** Promotoria rigorosa (evidência, impacto, gravidade e correção sugerida), Defesa baseada em fatos e Juiz emitindo vereditos claros (`BLOCKED`, `CONDITIONAL PASS`, `PASS`).
* **Controle total de critérios:** adicione, liste (incluindo critérios da Promotoria) e remova regras via `/focus criteria`.

## Comandos
* `/focus "<projeto>"` — Inicia a Fase 1 (Planejamento).
* `/focus criteria add <critério>` — Adiciona um critério personalizado para o Júri na Fase 2.
* `/focus criteria list` — Lista todos os critérios ativos (usuário + Promotoria).
* `/focus criteria remove <id ou nome>` — Remove qualquer critério ativo.
* `/focus status` — Exibe a fase atual, rodadas de retrabalho usadas e critérios ativos.
* `/focus pause` / `/focus resume` — Congela e retoma a sessão para microajustes com baixo consumo de tokens.
* `/focus off` — Saída de emergência: aborta a sessão e limpa o estado.

## Compatibilidade
* **Claude / Gemini:** use o `SKILL.md` da raiz diretamente (padrão aberto Agent Skills com frontmatter YAML).
* **Muse:** siga as instruções de instalação em `adapters/muse/README.md`.
* **ChatGPT:** compatível via instruções manuais; um adaptador dedicado pode ser adicionado se necessário.

## Instalação
* **Claude / Gemini:** copie ou importe o `SKILL.md` da raiz e a pasta `references/` para o seu diretório de skills (ou envie/cole o `SKILL.md` diretamente nas instruções do projeto).
* **Muse:**
  1. Crie uma pasta `focus_jury_orchestrator/`.
  2. Copie `adapters/muse/skill.yaml` para dentro dela.
  3. Copie o `SKILL.md` da raiz **removendo o bloco YAML do topo** (`--- ... ---`).
  4. Copie a pasta `references/` para dentro de `focus_jury_orchestrator/`.
* **ChatGPT:** cole o conteúdo do `SKILL.md` (junto com as regras de `references/jury-rubric.md`, se precisar) nas Instruções Personalizadas ou em um GPT personalizado.

## Estrutura do Repositório
```text
focus-jury-orchestrator/
├── adapters/
│   └── muse/
│       ├── README.md         # Instruções de instalação no Muse
│       └── skill.yaml        # Metadados do Muse
├── references/
│   ├── jury-rubric.md        # Papéis, regras e vereditos do Júri
│   └── report-template.md    # Template obrigatório do relatório final
├── LICENSE
├── README.md
└── SKILL.md                  # Skill universal canônica (Claude & Gemini)
```

## Licença
MIT

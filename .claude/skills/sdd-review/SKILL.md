---
name: sdd-review
description: Coordena a revisão completa de uma feature — aciona quality-assurance (funcionamento + arquitetura + paridade de resultados) e reviewer (rastreabilidade + escopo). Feature só fecha com ambos aprovados. Use quando o usuário pedir "revise a feature X" ou após a implementação concluir.
---

# Skill: sdd-review

Coordena a revisão completa de uma feature implementada. A revisão tem **dois agentes**
com responsabilidades distintas — ambos precisam aprovar para a feature fechar.

| Agente | Foco |
|--------|------|
| `quality-assurance` | Build/lint/test + design + arquitetura + **paridade** (mesmos resultados que antes, salvo delta documentado na spec) |
| `reviewer` | Rastreabilidade FNNN-R\<n\> ↔ task ↔ teste + escopo + código morto |

## Quando usar

- "Revise a feature \<id\>"
- Após `sdd-implement` concluir todas as tasks.
- Quando o humano informar que **QA validou** — confirme que o relatório foi
  persistido; se não existir, reexecute o fluxo automático abaixo.

## Persistência automática de relatórios (obrigatória)

Cada agente de revisão **deve**, na mesma execução em que emite o veredito:

1. **Write** → `specs/features/<id>/reviews/<tipo>-<YYYYMMDD-HHMMSS>.md`
2. **Bash** → registrar no harness (atualiza `status.json`):

```bash
python3 .sdd/sdd.py review record <id> \
  --kind qa|traceability \
  --verdict approved|changes_requested \
  --report reviews/<arquivo>.md
```

3. **Bash** → `python3 .sdd/sdd.py validate <id>`

> **Nunca** peça ao humano ou ao `leader` para criar o arquivo em `reviews/` manualmente.
> **Nunca** edite `status.json` à mão — use somente `review record`.

Transições aplicadas por `review record`:

| `--kind` | `--verdict` | `status.json` → |
|----------|-------------|-----------------|
| `qa` | `approved` | `in_progress`/`approved` → `in_review` |
| `qa` | `changes_requested` | `changes_requested` |
| `traceability` | `approved` (com QA ✅) | `in_review` → `verified` |
| `traceability` | `changes_requested` | `changes_requested` |

## Passos

1. **Leia** só o necessário para o brief: `tasks.md` e a lista de arquivos de
   `progress/impl_<id>.md`. Não leia o código nem a spec inteira — `quality-assurance` e
   `reviewer` (sonnet) leem o que precisam pelos paths.

2. **Acione o agente `quality-assurance`** (fluxo automático acima):

   Brief mínimo para o Task call:
   ```
   Feature: <id> — <título>
   progress: progress/impl_<id>.md
   design: specs/features/<id>/design.md
   requirements: specs/features/<id>/requirements.md
   assessment: docs/architecture/assessment.md
   config (build/lint/test): .sdd/config.json
   Arquivos tocados: <lista de progress/impl_<id>.md>
   ```

   - Roda build, lint, testes de `.sdd/config.json`; reporta saída real.
   - Verifica paridade de resultados (pré-existentes, baselines, delta documentado).
   - Verifica conformidade com `design.md` e `assessment.md`.
   - **Write** relatório + **`review record --kind qa`**.

3. **Acione o agente `reviewer`** (fluxo automático acima):

   Brief mínimo para o Task call:
   ```
   Feature: <id> — <título>
   requirements: specs/features/<id>/requirements.md
   tasks: specs/features/<id>/tasks.md
   progress: progress/impl_<id>.md
   design: specs/features/<id>/design.md
   Relatório QA: specs/features/<id>/reviews/qa-<timestamp>.md
   ```

   - Monta matriz de rastreabilidade FNNN-R\<n\> ↔ Task ↔ Teste ↔ Código.
   - Verifica escopo e código morto.
   - **Write** relatório + **`review record --kind traceability`**.

4. **Consolide** — confira que `status.json` aponta para os dois relatórios;
   rode `validate` novamente e emita o veredito final.

5. Se **QA ✅ + Reviewer ✅** → instrua o `leader` a marcar `done`, atualizar
   `BACKLOG.md` e registrar aprendizados.

6. Se o relatório de **QA** indicar **impacto na documentação** (ou o `design.md`
   alterou contratos/APIs/comandos visíveis) → instrua o `leader` a acionar
   **`tech_writer`** após `done` (não bloqueia o fechamento da feature).

## Matriz de rastreabilidade (obrigatória)

```markdown
| Requisito | Task(s) | Teste(s)   | Código  | OK? |
|-----------|---------|------------|---------|-----|
| F001-R1   | F001-T1 | tests/...  | src/...       | ✅  |
| F001-R2   | F001-T2 | (FALTANDO) | src/...       | ❌  |
```

## Veredito final

A feature só recebe **APROVADO** se **ambos** os agentes aprovarem **e** os relatórios
estiverem em `reviews/` com `review record` executado.

- ✅ **APROVADO** (QA ✅ + Reviewer ✅) → `leader` marca `done`, atualiza
  `BACKLOG.md` e `.claude/knowledge/learned-lessons.md`; se QA sinalizou impacto
  documental → `leader` delega **`tech_writer`**.
- ❌ **REPROVADO** → consolide falhas; `leader` retorna a `in_progress` ou
  `awaiting_approval` se a spec mudar.

## Regras

- Não edite código de produção.
- Relatórios e `status.json` (via CLI) são responsabilidade dos agentes QA/reviewer —
  não do humano.
- Evidências concretas (arquivo:linha) em cada item reprovado.
- Se QA ou reviewer falhar/travar sem emitir veredito, **não registre como aprovado**
  por omissão — marque pendente e reacione o agente; silêncio nunca equivale a ✅.

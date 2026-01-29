# Regras de Verificação (R1-R9)

Sistema de 9 regras industriais para validação de respostas TOC/DBR.
Evita alucinações, especulação e contradições.

## Severidades

| Severidade | Descrição | Ação |
|------------|-----------|------|
| **HARD_FAIL** | Violação crítica, resposta inválida | Rewrite obrigatório (max 2x) |
| **SOFT_FAIL** | Violação menor, resposta aceitável com aviso | Aviso + hint para melhorar |
| **PASS** | Resposta válida | Nenhuma ação necessária |

---

## R1 — Single Constraint (HARD_FAIL)

**Regra**: Nunca mais do que uma causa raiz principal.

**Rationale**: TOC estabelece que o sistema tem UMA restrição dominante num dado momento. Múltiplos constraints principais é impossível - um deles é o verdadeiro constraint, os outros são secundários.

**Detecção**:
- Padrões como "constraint X e constraint Y"
- "Múltiplos gargalos principais"
- "Causas raiz: A, B, C" (sem subordinação)

**Ação**: Reformular com UMA causa raiz principal e subordinar as outras.

---

## R2 — Supply Requires Evidence (SOFT_FAIL)

**Regra**: Supply só pode ser causa se houver evidência explícita no contexto.

**Rationale**: Supply constraints são raros em PMEs industriais. Geralmente o problema é policy ou capacity. Assumir supply sem evidência é especulação.

**Evidência Necessária**:
- Falta crónica de material (documentada)
- Lead time fornecedor > 2x normal
- Stockouts frequentes (>2/semana)

**Detecção**:
- Menção de "supply constraint" ou "fornecimento como causa"
- Sem evidência no snapshot

**Ação**: Remover supply como causa ou justificar com evidência do contexto.

---

## R3 — No Invented Numbers (SOFT_FAIL)

**Regra**: Proibir percentagens/metas sem baseline explícito.

**Rationale**: Metas sem baseline são especulação, não diagnóstico. "Reduzir WIP em 30%" não significa nada se não sabemos o WIP ideal.

**Exemplos Inválidos**:
- "Reduzir WIP em 30%"
- "Aumentar throughput 20%"
- "Meta OEE 85%"

**Exemplos Válidos**:
- "Reduzir WIP (definir meta após obter baseline)"
- "Objetivo: estabilizar antes de quantificar"
- "Tendência: reduzir (valor a definir)"

**Detecção**:
- Padrões regex: `reduzir.*\d+%`, `meta.*\d+%`, etc.
- `baseline_available: false` no snapshot

**Ação**: Pedir baseline antes de propor metas numéricas.

---

## R4 — Buffers Require Rope (SOFT_FAIL)

**Regra**: Buffers sem controlo de libertação (rope) são inválidos.

**Rationale**: DBR estabelece que Buffer sem Rope apenas acumula WIP sem benefício. O buffer protege o constraint, mas a rope controla a entrada no sistema.

**Mecanismos Rope Válidos**:
- CONWIP limit
- Kanban cards
- Libertação sincronizada com constraint
- Freeze window (48h, 72h)

**Detecção**:
- Menção de "buffer" sem menção de rope/libertação
- Recomendação de aumentar buffer sem controlo

**Ação**: Adicionar mecanismo de controlo de libertação junto com buffer.

---

## R5 — Short-Term Action ≠ Measure Only (SOFT_FAIL)

**Regra**: Se horizonte ≤14 dias, ação principal não pode ser apenas medir/analisar.

**Rationale**: Curto prazo exige ação de política, não mais análise. Se o utilizador pergunta "o que fazer esta semana", quer uma ação, não um estudo.

**Ações Válidas (curto prazo)**:
- Congelar plano 48h
- Implementar WIP limit
- Estabilizar sequência
- Reduzir batch size
- Parar libertação de novas ordens

**Ações Inválidas (curto prazo)**:
- "Medir mais"
- "Estudar processo"
- "Analisar dados"
- "Fazer diagnóstico aprofundado"
- "Monitorizar tendência"

**Detecção**:
- Palavras-chave de curto prazo: "esta semana", "próximos dias", "imediato"
- Ação principal contém apenas: "medir", "analisar", "estudar"

**Ação**: Substituir por ação de política concreta.

---

## R6 — WIP is Symptom (SOFT_FAIL)

**Regra**: WIP tratado como constraint é erro; WIP é sintoma.

**Rationale**: TOC: WIP alto é sintoma de constraint, não a constraint em si. Dizer "WIP é o gargalo" é erro conceptual.

**Diagnóstico Correto**:
- WIP alto → sintoma de **policy constraint**
- WIP alto + máquina saturada → **capacity constraint**
- WIP alto + variabilidade alta → **demand/forecast issue**

**Detecção**:
- Padrões: "WIP é constraint", "WIP como gargalo", "constraint é WIP"

**Ação**: Identificar causa real por trás do WIP.

---

## R7 — Citations Required (SOFT_FAIL)

**Regra**: Afirmações baseadas em conhecimento RAG exigem citações explícitas.

**Rationale**: Auditabilidade: toda afirmação deve ser rastreável à fonte. Permite verificar se a informação está correta.

**Formato de Citação**:
```
[📖 doc_id | secção | chunk_id | score]
```

**Palavras-chave que Requerem Citação**:
- lead time, throughput, wip, constraint
- toc, dbr, drum-buffer-rope
- little's law, takt time, oee
- conwip, kanban

**Detecção**:
- Uso de termos técnicos sem citação
- RAG context presente mas sem citações na resposta

**Ação**: Adicionar citações para afirmações baseadas em RAG.

---

## R8 — KPIs Require Baseline (SOFT_FAIL)

**Regra**: KPIs com objetivo numérico exigem baseline disponível.

**Rationale**: Sem baseline, não há como medir melhoria. Um KPI com "objetivo: 85%" sem saber o valor atual é inútil.

**Válido Sem Baseline**:
- "Objetivo: a definir após medição"
- "Meta: estabilizar (sem valor numérico)"
- "Tendência: reduzir"

**Inválido Sem Baseline**:
- "Objetivo: 85%"
- "Meta: reduzir 30%"
- "Target: 500 unidades"

**Detecção**:
- `baseline_available: false` no snapshot
- KPI section com valores numéricos em "Objetivo"

**Ação**: Marcar objetivos como "a definir" ou pedir baseline primeiro.

---

## R9 — No Context Contradiction (HARD_FAIL)

**Regra**: Resposta não pode contradizer o contexto explícito do utilizador.

**Rationale**: Utilizador forneceu ground truth. Contradizer é alucinação. Se o utilizador disse "nenhuma máquina >75%", não podemos dizer "máquina A está 95%".

**Exemplos de Contradição**:
- User: "nenhuma máquina >75%" → Response: "máquina A está 95%"
- User: "WIP 500" → Response: "com WIP de 200"
- User: "lead time 7 dias" → Response: "lead time atual de 3 dias"

**Detecção**:
- Comparar valores no snapshot com valores na resposta
- Verificar afirmações sobre saturação vs observação do utilizador

**Ação**: Não contradizer contexto; pedir clarificação se houver dúvida.

---

## Fluxo de Verificação

```
Resposta LLM
     │
     ▼
┌─────────────┐
│  R1-R9      │
│  Verificar  │
└─────────────┘
     │
     ▼
  ┌──────────────┐
  │ HARD_FAIL?   │──Yes──▶ Rewrite (max 2x)
  └──────────────┘              │
     │ No                       ▼
     ▼                    ┌──────────┐
  ┌──────────────┐        │ Ainda    │──Yes──▶ Rejeitar
  │ SOFT_FAIL?   │        │ HARD_FAIL│
  └──────────────┘        └──────────┘
     │ No    │ Yes              │ No
     ▼       ▼                  ▼
   PASS   SOFT_FAIL         PASS (após rewrite)
```

---

## Configuração

```yaml
verification:
  max_rewrite_attempts: 2
  max_length: 10000
  min_citation_score: 0.5
```

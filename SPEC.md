# Nikufra Copilot - Especificação Técnica

## Contexto e Objectivo

Nikufra Copilot é um assistente industrial de diagnóstico em **Modo A (Consultor)**:

- **On-premises**, sem Internet
- **Português de Portugal (PT-PT)**
- **LLM local**: Ollama + Llama 3.1 8B
- **RAG**: PDFs (playbooks) + Excel (dados operacionais)
- **Verifier lógico**: 9 regras (R1-R9) para evitar alucinações
- **Resposta estruturada**: Protocolo fixo de 6 partes, auditabilidade completa

**Público-alvo**: Engenheiros de Produção, Lean Managers, Diretores de Operações em PMEs industriais em Portugal.

---

## Princípios Inegociáveis

### 1. Sem Especulação, Sem Números Inventados
- Se faltar baseline (ex.: OEE histórico), o sistema **NÃO inventa valores**
- Pede dados específicos antes de propor metas numéricas

### 2. Constraint ≠ Sintoma (WIP não é constraint)
- WIP alto é **sintoma** de policy/demand constraint
- Supply constraint só com evidência explícita no contexto
- Policy constraint por defeito quando: WIP alto + planeamento instável + nenhuma máquina saturada

### 3. Contexto > Especulação
- Sistema usa apenas snapshot + RAG
- Não inventa contexto

### 4. Cadeia Causal 1:1 (MECE)
- Uma causa raiz principal por resposta
- Múltiplos constraints principais = HARD_FAIL

### 5. Ação Imediata (Esta Semana) ≠ Medir
- Horizonte ≤14 dias exige ação de política, não estudo
- Válido: Congelar plano 48h, WIP limit, estabilizar sequência
- Inválido: "Medir mais", "estudar", "analisar"

### 6. Auditabilidade Total
- Citações: `[📖 doc_id | secção | chunk_id | score]`
- trace_id único por resposta
- Metadata completa (latência, modelo, chunks, rewrites)

---

## Regras de Verificação (R1-R9)

| ID | Regra | Severidade |
|----|-------|------------|
| R1 | Single constraint (nunca múltiplos principais) | HARD_FAIL |
| R2 | Supply requer evidência explícita | SOFT_FAIL |
| R3 | Números inventados proibidos (sem baseline) | SOFT_FAIL |
| R4 | Buffers sem rope são inválidos | SOFT_FAIL |
| R5 | Curto prazo (≤14d) ≠ apenas medir | SOFT_FAIL |
| R6 | WIP é sintoma, não constraint | SOFT_FAIL |
| R7 | Citações obrigatórias com RAG | SOFT_FAIL |
| R8 | KPIs com objetivo numérico requerem baseline | SOFT_FAIL |
| R9 | Não contradizer contexto do utilizador | HARD_FAIL |

---

## Protocolo de Resposta (6 Partes)

### 1️⃣ Diagnóstico Rápido
- Máximo 20 palavras

### 2️⃣ Causa Raiz Provável
- **Principal**: UMA causa raiz
- **Subordinadas**: Até 2 causas secundárias
- **Testes simples**: Lista de validação

### 3️⃣ Ação Imediata (7–14 dias)
- **Principal**: Ação de política concreta
- **Secundárias**: Até 2 ações complementares

### 4️⃣ KPIs Críticos
| Métrica | Tipo | Objetivo | Como Medir |
|---------|------|----------|------------|
| Ex: WIP | PRIMARY | a definir | Contagem diária |

Tipos: PRIMARY, SECONDARY, LAGGING

### 5️⃣ Citações
```
[📖 doc_id | secção | chunk_id | score]
```

### 6️⃣ Próximo Passo Explícito
- 1–3 dados "assassinos" a pedir

---

## Knowledge Base

### Documentos Núcleo (4 Obrigatórios)

1. **data-dictionary.pdf** - Especificação estrutura Excel
2. **playbook-toc-dbr.pdf** - Framework diagnóstico TOC
3. **playbook-wip.pdf** - Tácticas WIP
4. **playbook-capacity.pdf** - Métricas gargalo

### Documento Opcional

5. **playbook-demand.pdf** - Contexto forecast

### Dados Operacionais

- **Folha_IA.xlsx** - Dados reais (OrdensFabrico, Fases, WIP, etc.)
- **Folha_IA_extra.xlsx** - Dados adicionais (Moldes, Horas previstas, etc.)

---

## API

### POST /v1/copilot/chat

**Request:**
```json
{
  "session_id": "uuid",
  "message": "Temos WIP 500, lead time 7 dias. O que fazer esta semana?",
  "snapshot": {
    "wip_current": 500,
    "lead_time_days": 7,
    "planning_changes_per_day": 3,
    "bottleneck_observation": "Nenhuma máquina > 75%",
    "baseline_available": false
  },
  "client_pack": "nikufra_playbooks",
  "use_rag": true,
  "verify": true,
  "mode": "consultor"
}
```

**Response:**
```json
{
  "trace_id": "trace_9a1c4e2d",
  "response_text": "<6-part formatted response>",
  "citations": [
    {"doc_id": "playbook-toc-dbr", "section": "Secção 3.2", "chunk_id": "chunk_42", "score": 0.89}
  ],
  "verification_status": "PASS",
  "mode": "consultor",
  "metadata": {
    "latency_ms": 2345,
    "model": "llama3.1:8b",
    "provider": "ollama",
    "rag_chunks_used": 5,
    "verifier_rewrites": 0
  }
}
```

---

## Fluxo RAG

1. **Query Normalization**: Expande termos com sinónimos
2. **Dense Search**: ChromaDB busca Top-20
3. **Reranking**: Doc type boost + keyword match
4. **Context Injection**: Top-5 chunks formatados
5. **LLM Generation**: Resposta 6 partes
6. **Verification**: R1-R9 rules
7. **Rewrite** (se HARD_FAIL, max 2x)

---

## Heurísticas (Thresholds)

| Métrica | Threshold | Nota |
|---------|-----------|------|
| capacity_util_high | 0.95 | HEURÍSTICA |
| oee_low | 0.60 | HEURÍSTICA |
| wip_vs_throughput_ratio | 2.0 | HEURÍSTICA |
| setup_ratio_high | 0.30 | HEURÍSTICA |

**Aviso**: Thresholds são heurísticas, não valores absolutos. Adaptar ao contexto.

---

## Tecnologias

- **LLM**: Ollama + Llama 3.1 8B
- **Vector DB**: ChromaDB
- **API**: FastAPI
- **Session Store**: Redis
- **Container**: Docker Compose

**Status**: ✅ Ready for Implementation

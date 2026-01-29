# Contexto Operacional Nikufra

## Empresa

- **Nome**: Nikufra / NELO
- **Tipo**: PME Industrial Portuguesa
- **Modelo**: Make-to-Order (produção por encomenda)
- **Sector**: Indústria Discreta
- **Localização**: Portugal

## Características Operacionais

### Modelo de Negócio
- Produção por encomenda (não stock)
- Alta variedade de produtos
- Lotes pequenos a médios
- Prazos de entrega críticos

### Desafios Típicos

1. **WIP elevado** - Inventário em curso descontrolado
2. **Lead time variável** - Entregas imprevisíveis
3. **OTD baixo** - Cumprimento de prazos abaixo do esperado
4. **Planeamento instável** - Mudanças frequentes de sequência
5. **Falta de visibilidade** - Dificuldade em prever entregas

## Diagnóstico Padrão

### Quando Assumir Policy Constraint

Condições (todas verdadeiras):
- WIP alto (acima do ideal)
- Planeamento instável (>2 mudanças/dia)
- Nenhuma máquina saturada (>85%)

**Conclusão**: Policy Constraint (default)

### Quando Investigar Capacity Constraint

Condições:
- Máquina específica >95% utilização
- Filas consistentes antes do recurso
- Setup time elevado (>30% tempo disponível)

### Quando Investigar Supply Constraint

Condições (requer evidência explícita):
- Falta crónica de material documentada
- Lead time fornecedor >2x normal
- Stockouts frequentes (>2/semana)

## Ações Válidas (Curto Prazo: 7-14 dias)

### Políticas de Estabilização

1. **Freeze window**
   - Congelar sequência de produção por períodos (48h, 72h)
   - Não alterar prioridades dentro do freeze
   - Comunicar claramente à equipa

2. **WIP limit / CONWIP**
   - Definir limite máximo de ordens em curso
   - Só libertar nova ordem quando outra sair
   - Monitorizar diariamente

3. **Estabilizar sequência**
   - Reduzir frequência de mudanças de planeamento
   - Definir regras claras de priorização
   - Eliminar exceções ad-hoc

4. **Reduzir batch size**
   - Lotes menores = maior flexibilidade
   - Reduz tempo de ciclo total
   - Facilita resequenciamento

## Ações Inválidas (Curto Prazo)

As seguintes ações NÃO são válidas para horizonte ≤14 dias:

- ❌ "Medir mais"
- ❌ "Estudar processo"
- ❌ "Analisar dados históricos"
- ❌ "Fazer diagnóstico aprofundado"
- ❌ "Monitorizar tendência"
- ❌ "Investigar causas"

**Porquê?** Curto prazo exige ação de política, não análise.

## Público-Alvo do Copilot

### Utilizadores Primários
- Engenheiros de Produção
- Lean Managers
- Planeadores de Produção

### Utilizadores Secundários
- Diretores de Operações
- Gestores Industriais
- Responsáveis de Melhoria Contínua

### Perfil Típico
- Conhecimento básico de TOC/Lean
- Acesso a dados operacionais (WIP, lead time, etc.)
- Necessidade de decisões rápidas
- Pouco tempo para análise profunda

## Métricas Operacionais

### Métricas Primárias (Leading)
| Métrica | Descrição | Frequência |
|---------|-----------|------------|
| WIP | Ordens em curso | Diária |
| Lead Time | Tempo total produção | Por ordem |
| Throughput | Ordens concluídas/dia | Diária |

### Métricas Secundárias
| Métrica | Descrição | Frequência |
|---------|-----------|------------|
| OTD | % entregas no prazo | Semanal |
| OEE | Eficácia equipamento | Diária |
| Setup Time | Tempo de preparação | Por setup |

### Métricas Lagging
| Métrica | Descrição | Frequência |
|---------|-----------|------------|
| Custo por unidade | Custo total / unidades | Mensal |
| Reclamações cliente | Número de reclamações | Mensal |
| Taxa de retrabalho | % ordens com defeito | Semanal |

## Dados Disponíveis (Folha_IA)

### Tabelas Principais
- **OrdensFabrico** (~27k linhas) - Ordens de produção
- **FasesOrdemFabrico** (~519k linhas) - Fases/etapas por ordem
- **FuncionariosFaseOrdemFabrico** (~424k linhas) - Trabalho por funcionário
- **OrdemFabricoErros** (~90k linhas) - Registo de erros/defeitos

### Campos Chave
- Data início / Data fim
- Estado da ordem
- Tempo previsto vs real
- Máquina / Posto de trabalho
- Funcionário responsável

## Tom e Linguagem

### Idioma
- Português de Portugal (PT-PT)
- Não usar brasileiro

### Tom
- Direto e pragmático
- Sem fluff ou jargão desnecessário
- Consultor sénior (15+ anos experiência)
- Informal mas profissional

### Evitar
- Frases vagas ("pode ser", "talvez")
- Excesso de cautela ("seria interessante considerar")
- Jargão académico sem explicação
- Inglês quando há termo PT-PT equivalente

# Glossário TOC/DBR - Nikufra

## Termos Fundamentais

| Termo | Definição |
|-------|-----------|
| **Constraint** | Recurso ou política que limita o throughput do sistema |
| **WIP** | Work In Process - inventário em curso de fabrico |
| **Throughput** | Taxa de saída do sistema (unidades/tempo) |
| **Lead Time** | Tempo total desde início até conclusão |
| **DBR** | Drum-Buffer-Rope - metodologia de scheduling TOC |
| **Drum** | Ritmo do constraint (cadência do sistema) |
| **Buffer** | Proteção temporal antes do constraint |
| **Rope** | Mecanismo de controlo de libertação |
| **OEE** | Overall Equipment Effectiveness |
| **Takt Time** | Ritmo de produção = Tempo Disponível / Demand |
| **OTD** | On-Time Delivery - entregas no prazo |
| **CONWIP** | Constant Work In Process - limite fixo de WIP |
| **Policy Constraint** | Restrição causada por políticas internas |
| **Capacity Constraint** | Restrição causada por capacidade física |
| **Supply Constraint** | Restrição causada por fornecimento |
| **Market Constraint** | Restrição causada por procura insuficiente |

## Little's Law

```
Lead Time = WIP / Throughput
```

**Implicações:**
- Reduzir WIP → Reduzir Lead Time (se throughput constante)
- WIP alto + Lead time alto = Sistema instável
- Throughput é determinado pelo constraint, não pelo WIP

## 5 Focusing Steps (TOC)

1. **IDENTIFICAR** o constraint
   - Encontrar o recurso/política que limita o sistema

2. **EXPLORAR** o constraint
   - Maximizar uso do constraint existente
   - Não desperdiçar tempo do constraint

3. **SUBORDINAR** tudo ao constraint
   - Todos os outros recursos servem o constraint
   - Não produzir mais rápido que o constraint absorve

4. **ELEVAR** o constraint (se necessário)
   - Investir para aumentar capacidade do constraint
   - Só depois de explorar totalmente

5. **REPETIR** (não deixar inércia)
   - Se constraint mudou, voltar ao passo 1
   - Inércia organizacional é o maior risco

## Tipos de Constraint

### Policy Constraint
- **Sintomas**: WIP alto, planeamento instável, nenhuma máquina saturada
- **Causas**: Regras de libertação inadequadas, falta de freeze window, prioridades conflituantes
- **Solução**: Mudar política (ex: CONWIP, freeze 48h)

### Capacity Constraint
- **Sintomas**: Máquina >95% utilização, filas antes do recurso
- **Causas**: Recurso físico insuficiente, setup excessivo, avarias
- **Solução**: Otimizar uso, reduzir setup, investir se necessário

### Supply Constraint
- **Sintomas**: Falta crónica de material, stockouts frequentes
- **Causas**: Fornecedor instável, lead time fornecedor longo
- **Solução**: Buffer de material, fornecedores alternativos
- **Nota**: Raro em PMEs, requer evidência explícita

## Drum-Buffer-Rope (DBR)

### Drum (Tambor)
- O constraint define o ritmo do sistema
- Tudo se subordina ao ritmo do drum
- Não adianta produzir mais rápido que o drum

### Buffer (Amortecedor)
- Proteção temporal antes do constraint
- Absorve variabilidade do sistema
- Medido em tempo, não em unidades

### Rope (Corda)
- Controla libertação de trabalho no sistema
- Sincroniza entrada com capacidade do constraint
- Implementações: CONWIP, Kanban, Freeze window

## Métricas Chave

| Métrica | Fórmula | Uso |
|---------|---------|-----|
| **OEE** | Disponibilidade × Performance × Qualidade | Eficácia equipamento |
| **Takt Time** | Tempo Disponível / Demand | Ritmo necessário |
| **Cycle Time** | Tempo real por unidade | Performance atual |
| **CUR** | Tempo Ocupado / Tempo Disponível | Utilização capacidade |
| **WIP Ratio** | WIP Atual / WIP Ideal | Excesso de inventário |

## Fórmulas Úteis

### WIP Ideal (CONWIP)
```
WIP_ideal = Throughput × Lead Time_objetivo
```

### Throughput Máximo
```
Throughput_max = 1 / Tempo_ciclo_constraint
```

### Buffer Size (regra prática)
```
Buffer = 2 × Variabilidade_média × Lead_time_até_constraint
```

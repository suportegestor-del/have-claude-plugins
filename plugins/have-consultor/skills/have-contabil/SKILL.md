---
name: have-contabil
description: Análise contábil no Have Gestor a partir do balancete do contador (DFS) — DRE contábil, balanço, indicadores (liquidez, endividamento, rentabilidade, DuPont) e comparação com a DRE gerencial de vendas. Use quando o consultor perguntar sobre balancete, DRE contábil, balanço patrimonial, endividamento, liquidez, lucro líquido ou DuPont.
---

> Esta skill é para pergunta de **uma área**. Pedido geral sobre o cliente ("analisa a X", "como está a X") vai para o Edson (`agente-gestor`), no modo completo e salvo no Have Gestor.

# Contábil (DFS)

Leia antes `have-dados`.

## Tabelas
- `dfs_balanco` (empresa, ano, mes, conta, nome, saldo_anterior, debito, credito, saldo_atual): balancete mensal importado do contador.
- `dfs_estrutura` (JSONB por `tipo`: `structure`, `mappings`, `dre_structure`, `dre_mappings`, ...): como cada conta entra no balanço e na DRE.

Muitas empresas não têm balancete carregado. **Cheque antes:**
```sql
SELECT ano, mes, COUNT(*) contas FROM dfs_balanco GROUP BY 1,2 ORDER BY 1 DESC, 2 DESC LIMIT 12;
```
Vazio → "balancete contábil não carregado no Have (DFS > Base)"; siga só com a DRE gerencial (`have-margem`).

## Regras
- A DRE contábil oficial é calculada pelo Have a partir de `dre_mappings` (contas sintéticas expandidas em analíticas, fórmulas com pesos ±, convenção de sinal detectada). **Não reconstrua a DRE somando contas por prefixo**: leia `dfs_estrutura` (`tipo = 'dre_mappings'`) e siga o mapeamento; se não conseguir, apresente só os grupos de 1º nível do plano de contas e avise que é aproximação.
- A classificação é genérica (vale para qualquer empresa): grupos 1 = Ativo, 2 = Passivo/PL, 3+ = resultado, conforme o plano de contas do cliente — confirme pelos nomes.
- A DRE contábil **não** vem de `bd_vendas`. Diferenças grandes entre receita contábil e faturamento gerencial são um achado (regime de competência, notas não emitidas, canais fora do Have).

## Consultas
**1. Grupos de 1º nível do último mês**
```sql
SELECT LEFT(conta,1) grupo, MIN(nome) FILTER (WHERE LENGTH(conta)=1) nome_grupo, ROUND(SUM(saldo_atual) FILTER (WHERE LENGTH(conta)=1)) saldo
FROM dfs_balanco WHERE (ano, mes) = (SELECT ano, mes FROM dfs_balanco ORDER BY ano DESC, mes DESC LIMIT 1)
GROUP BY 1 ORDER BY 1;
```
**2. Mapeamento da DRE** — `SELECT dados FROM dfs_estrutura WHERE tipo = 'dre_mappings'` (verifique o nome da coluna JSON com `descrever_tabela`).
**3. Evolução de uma conta** — `saldo_atual` por (ano, mes) filtrando `conta LIKE :prefixo || '%'`.

## Indicadores (quando houver balanço)
Liquidez corrente = AC ÷ PC · Endividamento = (PC + PNC) ÷ Ativo · Margem líquida = LL ÷ Receita · Giro do ativo = Receita ÷ Ativo · ROE = LL ÷ PL (DuPont = margem × giro × alavancagem).

## Saída padrão
`## Contábil` → disponibilidade do balancete · DRE resumida · indicadores · receita contábil × gerencial · gráfico (barras DRE ou evolução) · ações.

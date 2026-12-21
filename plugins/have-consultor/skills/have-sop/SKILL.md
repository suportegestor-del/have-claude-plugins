---
name: have-sop
description: Análise de S&OP no Have Gestor — previsão de vendas (forecast) × realizado, acurácia da previsão, meta do mês, desvios por SKU e canal, estoque de segurança e plano de reposição. Use quando o consultor perguntar sobre previsão, forecast, meta, acurácia, S&OP, planejamento de demanda ou "vamos bater a meta?".
---

> Esta skill é para pergunta de **uma área**. Pedido geral sobre o cliente ("analisa a X", "como está a X") vai para o Edson (`agente-gestor`), no modo completo e salvo no Have Gestor.

# S&OP (previsão × realizado)

Leia antes `have-dados`.

## Tabelas
- `forecast_meta_mes` (empresa, ano_mes 'YYYY-MM', sku, canal, qtd_prevista, snapshot_em): **meta do mês** congelada (previsão em quantidade). Meta em R$ = qtd × preço médio do SKU.
- `forecast_12m` (`"Sku"`, `"Canal"`, `"Data"`, `Previsao_*`): previsão dos próximos 12 meses.
- `forecast_diario`, `estoque_seguranca`, `ppr_sku` (qtd para 7/14/21 dias, 1 e 3 meses), `sopc_config`.

## Regra de comparação
Compare **só os SKUs que estão na previsão** (a previsão não cobre todos os SKUs). Comparar a previsão com o total vendido da empresa dá desvios falsos.

## Consultas
**1. Previsto × realizado por mês (mesmos SKUs) e acurácia**
```sql
WITH f AS (SELECT ano_mes, TRIM(sku) sku, SUM(qtd_prevista) prev FROM forecast_meta_mes
           WHERE ano_mes BETWEEN :mes_ini AND :mes_fim GROUP BY 1,2),
r AS (SELECT to_char("Data",'YYYY-MM') ano_mes, TRIM("Sku") sku, SUM("Quantidade Vendida") real FROM bd_vendas
      WHERE "Status" !~* '(cancel|devol|n[aã]o.?pago)' AND "Data" >= :inicio AND "Data" < :fim GROUP BY 1,2)
SELECT f.ano_mes, COUNT(*) skus, ROUND(SUM(prev)) previsto, ROUND(SUM(COALESCE(real,0))) realizado,
       ROUND(100*(SUM(COALESCE(real,0))-SUM(prev))/NULLIF(SUM(prev),0),1) AS vies_pct,
       ROUND(100*(1 - SUM(ABS(COALESCE(real,0)-prev))/NULLIF(SUM(prev),0)),1) AS acuracia_pct
FROM f LEFT JOIN r USING (ano_mes, sku) GROUP BY 1 ORDER BY 1;
```
(acurácia = 1 − WMAPE; pode ficar negativa quando o erro passa de 100%.)
**2. Maiores desvios do mês** — mesma base por SKU, `ORDER BY ABS(real - prev) DESC LIMIT 20`, com `curva_abc.abc_cruzada`.
**3. Meta do mês corrente em andamento** — realizado até hoje ÷ meta × (dias do mês ÷ dias decorridos) = projeção de atingimento.
**4. Por canal** — agrupe `forecast_meta_mes.canal` × canal canônico de `bd_vendas`.

## Como interpretar
- Viés positivo grande e persistente (vendeu muito mais que o previsto) = previsão subestimada → risco de ruptura; viés negativo = excesso de estoque.
- Acurácia < 50% em curva A é problema sério de planejamento; recomende revisar parâmetros (`sopc_config`) ou eventos promocionais não modelados (ex.: Black Friday em novembro).
- SKUs vendidos fora da previsão (vendas sem forecast) = previsão incompleta: conte quantos e quanto faturam.

## Saída padrão
`## S&OP` → previsto × realizado (tabela mensal) · acurácia/viés · top desvios · projeção da meta do mês · gráfico (linhas previsto × realizado) · ações.

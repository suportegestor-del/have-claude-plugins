---
name: have-vendas
description: Análise de vendas no Have Gestor — faturamento, pedidos, ticket médio, crescimento, mix por canal, categoria e SKU, curva ABC e sazonalidade. Use quando o consultor perguntar sobre vendas, faturamento, canais, marketplaces, produtos que mais vendem ou tendência de vendas de uma empresa conectada pelo MCP have-gestor.
---

> Esta skill é para pergunta de **uma área**. Pedido geral sobre o cliente ("analisa a X", "como está a X") vai para o Edson (`agente-gestor`), no modo completo e salvo no Have Gestor.

# Vendas

Leia antes a skill `have-dados` (colunas, venda válida, canal canônico). Troque `:inicio` / `:fim` por datas (`date '2026-11-01'`), sempre com `"Data" >= :inicio AND "Data" < :fim`.

## KPIs
| KPI | Definição |
|---|---|
| Faturamento bruto | `SUM(COALESCE("Receita Bruta","Total Venda"))`, vendas válidas |
| Pedidos | `COUNT(DISTINCT "Order ID")` |
| Ticket médio | faturamento ÷ pedidos |
| Itens | `SUM("Quantidade Vendida")` |
| Crescimento | mês × mês anterior e × mesmo mês do ano anterior (se houver histórico) |
| Taxa de cancelamento | faturamento de status `cancel|devol` ÷ faturamento total |

## Consultas
**1. Série mensal (12 meses)**
```sql
SELECT date_trunc('month',"Data")::date AS mes,
       ROUND(SUM(COALESCE("Receita Bruta","Total Venda"))) AS faturamento,
       COUNT(DISTINCT "Order ID") AS pedidos,
       ROUND(SUM(COALESCE("Receita Bruta","Total Venda"))/NULLIF(COUNT(DISTINCT "Order ID"),0),2) AS ticket
FROM bd_vendas
WHERE "Status" !~* '(cancel|devol|n[aã]o.?pago)' AND "Data" >= :inicio AND "Data" < :fim
GROUP BY 1 ORDER BY 1;
```
**2. Por canal** — troque o agrupamento por `COALESCE(NULLIF(TRIM("Canal Apelido"),''), TRIM("Canal de venda"))`.
**3. Por categoria** — agrupe por `"Categoria"`; limite às 20 maiores.
**4. Top SKUs** — agrupe por `"Sku"`, `"Nome Produto"`; `ORDER BY faturamento DESC LIMIT 30`.
**5. Curva ABC oficial**
```sql
SELECT a.abc_cruzada, COUNT(*) AS skus,
       ROUND(SUM(v.fat)) AS faturamento_90d
FROM curva_abc a
LEFT JOIN (SELECT TRIM("Sku") sku, SUM(COALESCE("Receita Bruta","Total Venda")) fat
           FROM bd_vendas WHERE "Status" !~* '(cancel|devol|n[aã]o.?pago)'
             AND "Data" >= CURRENT_DATE - 90 GROUP BY 1) v ON v.sku = TRIM(a.sku)
GROUP BY 1 ORDER BY 1;
```
**6. Dia da semana / sazonalidade** — `EXTRACT(dow FROM "Data")` ou a view `vendas_por_dia`.
**7. Cancelamentos** — mesmo agrupamento por mês, com `"Status" ~* '(cancel|devol)'`.

## Como interpretar
- Mês corrente está incompleto: compare **média diária** ou o mesmo número de dias do mês anterior.
- Crescimento puxado por 1 canal ou poucos SKUs = concentração (risco). Aponte a participação do maior canal e dos 10 maiores SKUs.
- Ticket caindo com pedidos subindo = mix mais barato ou promoção; cruze com margem (`have-margem`).
- Cancelamento > 5% do faturamento merece alerta.

## Saída padrão (para o orquestrador)
Entregue no laudo padrão do `agente-vendas` (`### Laudo · Vendas · <alerta> · confiança <nível>`), com a tabela de canais e SKUs que mais explicam a variação · 1 gráfico sugerido (linha mensal ou barras por canal).

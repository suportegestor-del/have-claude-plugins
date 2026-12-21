---
name: have-compras
description: Análise de compras no Have Gestor — o que comprar agora (ponto de pedido, ruptura iminente, sugestão de quantidade por fornecedor/marca), pedidos de compra em aberto, valor estimado das compras e impacto no caixa. Use quando o consultor perguntar o que comprar, sugestão de compra, ponto de pedido, fornecedores, pedidos em aberto ou risco de ruptura.
---

> Esta skill é para pergunta de **uma área**. Pedido geral sobre o cliente ("analisa a X", "como está a X") vai para a skill `have-analise-cliente`, completa e salva no Have Gestor.

# Compras

Leia antes `have-dados`. A sugestão oficial vem do motor de S&OP e está em `ponto_pedido` (recalculada todo dia: veja `MAX(data_calculo)`).

## Regras do motor (iguais à tela Pedido / Ponto de pedido)
- Ponto de pedido (PP) = demanda diária × lead time + estoque de segurança (ES).
- Quantidade sugerida = demanda diária × (lead time + ciclo de 30 dias) + ES − estoque livre − pedidos em aberto.
- Lead time vem de `fornecedores_config` por marca (padrão 30 dias). Estoque real = livre + pedidos em aberto.
- Alertas: `RUPTURA IMINENTE` (estoque real ≤ ES) · `PEDIR AGORA` (≤ PP) · `OK` · `EXCESSO` · `SEM MOVIMENTO` · `SEM DADOS` · `KIT`.
- Antes de dar os dias até zerar da curva A, separe o que pode ser saldo-padrão (regra da `have-estoque`) e mostre o prazo com e sem ele.
- Sugestões da tela = SKUs com `RUPTURA IMINENTE` ou `PEDIR AGORA`, agrupados por marca; marcas com ruptura primeiro.
- Custo unitário: `COALESCE(cadastros_sku.custo_estoque_atual, cadastros_sku."Custo Un")`.
- `confianca = 'SEM FORECAST'` = demanda pela média móvel de 90 dias (menos confiável).

## Consultas
**1. Resumo de alertas**
```sql
SELECT alerta, COUNT(*) skus, SUM(qty_sugerida) qtd_sugerida, MAX(data_calculo) calculado_em
FROM ponto_pedido GROUP BY 1 ORDER BY 2 DESC;
```
**2. Sugestão por marca com valor**
```sql
WITH pp AS (SELECT sku, alerta, qty_sugerida FROM ponto_pedido WHERE alerta IN ('RUPTURA IMINENTE','PEDIR AGORA'))
SELECT COALESCE(NULLIF(TRIM(c."Marca"),''),'(sem marca)') AS marca, COUNT(*) skus,
       SUM(CASE WHEN pp.alerta='RUPTURA IMINENTE' THEN 1 ELSE 0 END) AS em_ruptura,
       SUM(pp.qty_sugerida) AS qtd,
       ROUND(SUM(pp.qty_sugerida * COALESCE(c.custo_estoque_atual, c."Custo Un"))) AS valor_estimado
FROM pp LEFT JOIN cadastros_sku c ON TRIM(c."Sku") = TRIM(pp.sku)
GROUP BY 1 ORDER BY em_ruptura DESC, valor_estimado DESC NULLS LAST LIMIT 30;
```
**3. SKUs curva A em ruptura** — junte `ponto_pedido` com `curva_abc` (`abc_cruzada LIKE 'A%'`) e `bd_vendas` (faturamento 30d) para mostrar **venda em risco por dia** = demanda diária × preço médio.
**4. Pedidos em aberto (`po`)**
```sql
SELECT origem, COUNT(DISTINCT "SKU") skus, SUM("Quantidade") qtd,
       MIN("Previsao_Entrega") primeira_entrega, MAX("Previsao_Entrega") ultima_entrega
FROM po GROUP BY 1;
```
Atrasados: `"Previsao_Entrega" < CURRENT_DATE`.
**5. Compras financeiras por fornecedor** — `pedidos_compra` agrupado por `fornecedor` (últimos 6 meses, `data_emissao`) e prazo (`vencimento - data_emissao`).

## Como interpretar
- Priorize: (1) curva A em ruptura, (2) PEDIR AGORA curva A/B, (3) o resto. Itens sem marca/sem custo: avise que o valor está subestimado.
- Some o valor estimado das sugestões e **compare com o caixa** (`have-fluxo-caixa`): se não cabe, proponha a ordem de compra pela venda em risco.
- `EXCESSO` em muitos SKUs + compras grandes = capital parado; cruze com `have-estoque`.
- Quantidade sugerida gigante para poucos SKUs (ex.: milhares de unidades): verifique demanda e lead time antes de recomendar.

## Saída padrão
`## Compras` → alertas (tabela) · top marcas a comprar com R$ · curva A em ruptura · pedidos atrasados · gráfico (barras por marca: valor e nº em ruptura) · ações.

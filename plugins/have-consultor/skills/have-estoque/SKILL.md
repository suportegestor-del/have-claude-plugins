---
name: have-estoque
description: Análise de estoque no Have Gestor — valor do estoque, cobertura em dias, ruptura, excesso, produtos parados (sem venda), estoque por curva ABC, por unidade e histórico mensal. Use quando o consultor perguntar sobre estoque, capital parado, cobertura, giro, ruptura, excesso ou produtos encalhados.
---

> Esta skill é para pergunta de **uma área**. Pedido geral sobre o cliente ("analisa a X", "como está a X") vai para a skill `have-analise-cliente`, completa e salva no Have Gestor.

# Estoque

Leia antes `have-dados`.

## Regras do app (DASH S&OP)
- **Valor do estoque (igual ao card do DASH S&OP)** = `SUM(estoque_consolidado."Estoque Base" × custo)`, somando todas as origens e apelidos; custo = `cadastros_sku.custo_estoque_atual` → `"Custo Un"` (por depósito quando a empresa tiver custo por depósito).
- **Por unidade:** filtre pelos apelidos/origens da unidade (`subempresa_origens`).
- Cobertura (dias) = estoque ÷ demanda diária. Estoque e demanda vêm do motor em `ponto_pedido` (1 linha por SKU). Use sempre essa demanda para excesso e parado, em todas as rodadas (régua da `have-ficha-edson`); não troque pela média do snapshot. Faixas: 0-30, 31-60, 61-90, 91-180, 181-360, >360.
- Ruptura = alerta em (`RUPTURA IMINENTE`, `PEDIR AGORA`). Excesso = alerta `EXCESSO`.

## Cuidado: estoque espelhado
- `estoque_consolidado` e `estoque_snapshot_diario` têm uma linha por **SKU × origem × apelido**. Quando a empresa configura espelhamento, o motor já deduplica; mas se os totais por apelido saírem **quase idênticos**, mencione a possibilidade de o mesmo estoque físico aparecer em mais de uma unidade e peça ao consultor para confirmar antes de chamar tudo de "capital parado".
- `ponto_pedido.estoque_atual` (estoque usado pelo motor de compras) pode ser menor que o consolidado: diga qual base usou.
- **Kits sem cadastro:** se `sku_kits` está vazio e há SKUs do mesmo produto com quantidades proporcionais (avulso 24.385, "kit 2" 12.192), o mesmo estoque físico está contado em cada kit. Conte o físico uma vez (o item avulso), mostre o valor inflado à parte e recomende cadastrar os kits.
- **Saldo-padrão:** quantidade redonda e repetida (100, 500, 1.000, 9.999) em muitos SKUs do mesmo depósito costuma ser cadastro, não contagem. Vale para excesso **e para ruptura**: um item com 520 un, das quais 480 vieram de um saldo que começou em 500, pode ter só 40 un reais. Confira no `estoque_snapshot_diario` dos últimos 30 dias, por origem: o saldo começou num número redondo? A baixa acompanha a venda? Na dúvida, mostre os dias até zerar **com e sem** esse saldo, use o menor para o prazo da reposição e peça a contagem física.
- Origens como Descarte, Manutenção, Troca de Caixa não são estoque vendável: mostre à parte.

## Consultas
**0. Valor total e por unidade (bate com o DASH S&OP)**
```sql
SELECT ec.apelido, ROUND(SUM(ec."Estoque Base")) qtd,
       ROUND(SUM(ec."Estoque Base" * COALESCE(c.custo_estoque_atual, c."Custo Un"))) valor
FROM estoque_consolidado ec
LEFT JOIN (SELECT TRIM("Sku") sku, MAX(custo_estoque_atual) custo_estoque_atual, MAX("Custo Un") "Custo Un"
           FROM cadastros_sku GROUP BY 1) c ON c.sku = TRIM(ec."SKU")
GROUP BY ROLLUP (1);
```
(Algumas empresas têm colunas em minúsculas — `sku`, `estoque_base`: confira com `descrever_tabela`.)

**1. Cobertura pela base do motor (ponto_pedido)**
```sql
WITH pp AS (
  SELECT TRIM(sku) sku, MAX(estoque_atual) est,
         MAX(CASE WHEN BTRIM(demanda_diaria) ~ '^[0-9]+([.,][0-9]+)?$' THEN REPLACE(BTRIM(demanda_diaria),',','.')::numeric END) dem,
         MAX(alerta) alerta
  FROM ponto_pedido GROUP BY 1)
SELECT CASE WHEN dem IS NULL OR dem = 0 THEN 'sem demanda'
            WHEN est/dem <= 30 THEN '0-30' WHEN est/dem <= 60 THEN '31-60' WHEN est/dem <= 90 THEN '61-90'
            WHEN est/dem <= 180 THEN '91-180' WHEN est/dem <= 360 THEN '181-360' ELSE '>360' END AS faixa,
       COUNT(*) skus, ROUND(SUM(est)) qtd,
       ROUND(SUM(est * COALESCE(c.custo_estoque_atual, c."Custo Un"))) AS valor
FROM pp LEFT JOIN cadastros_sku c ON TRIM(c."Sku") = pp.sku
WHERE est > 0 GROUP BY 1 ORDER BY 1;
```
**2. Por unidade (snapshot mais recente)**
```sql
SELECT apelido, origem, COUNT(DISTINCT sku) skus, ROUND(SUM(quantidade)) qtd, ROUND(SUM(valor_estoque)) valor
FROM estoque_snapshot_diario
WHERE data_snapshot = (SELECT MAX(data_snapshot) FROM estoque_snapshot_diario)
GROUP BY 1,2 ORDER BY valor DESC NULLS LAST;
```
**3. Parados (sem venda em 90 dias)** — no snapshot mais recente, `quantidade > 0 AND COALESCE(vendas_90d_qtd,0) = 0`, `MAX(valor_estoque)` por SKU (evita espelho), top 30 por valor.
**4. Por curva ABC** — junte com `curva_abc.abc_cruzada`: valor parado em C com cobertura > 180 dias é o primeiro alvo de liquidação.
**5. Histórico mensal** — `estoque_fechamento_mensal` (valor, cobertura mediana, excesso, sem venda, rupturas por mês).

## Como interpretar
- Capital parado = valor com cobertura > 180 dias + valor sem venda em 90 dias (sem contar duas vezes). Traduza em R$ e em meses de faturamento.
- Curva A com cobertura < 15 dias = risco de perder venda (ligar com `have-compras`).
- Estoque crescendo mais rápido que vendas por 3 meses = compra acima da demanda.

## Saída padrão
`## Estoque` → valor total (com a regra usada) · faixas de cobertura · parados top 10 · curva A em risco · gráfico (barras por faixa de cobertura) · ações (liquidar, transferir, parar de comprar).

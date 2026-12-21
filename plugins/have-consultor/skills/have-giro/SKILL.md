---
name: have-giro
description: Análise de baixo giro no Have Gestor — giro do estoque (vezes por ano e dias) por fornecedor e curva, SKUs a caminho de virar excesso (cobertura 91 a 180 dias), SKUs desacelerando e grade desbalanceada (tamanho, cor ou modelo comprado fora da proporção da venda). Use quando o consultor perguntar sobre giro, baixo giro, produto que gira pouco, grade, mix de tamanhos, "o que está ficando parado" ou como parte da rotina diária.
---

> Esta skill é para pergunta de **uma área**. Pedido geral sobre o cliente ("analisa a X", "como está a X") vai para o Edson (`agente-gestor`), no modo completo e salvo no Have Gestor.

# Baixo giro

Leia antes `have-dados` e `have-estoque`.

## O que é diferente do especialista de estoque
- **Estoque** tira a foto do capital preso: **sem venda em 90 dias** e **excesso** (cobertura acima de 180 dias).
- **Baixo giro** mostra o filme e a causa: quem gira devagar, quem está **a caminho** de virar excesso e **por que** (grade errada, fornecedor, venda desacelerando). Não repita a soma do "parado": cite o número do Estoque se precisar.

## Regras
- Base: `estoque_snapshot_diario` do dia mais recente, **uma linha por SKU** com `MAX()` (evita contar espelho duas vezes). Tire os SKUs que a saúde dos dados apontou como cópia de kit.
- **Giro (vezes por ano)** = custo vendido em 90 dias × 4 ÷ valor do estoque. **Dias de estoque** = 365 ÷ giro. Referência: giro de 4 vezes por ano = 90 dias.
- **Ritmo** = venda 30 dias ÷ (venda 90 dias ÷ 3). Abaixo de 80% = desacelerando; acima de 120% = acelerando (cobertura do motor pode estar velha).
- **A caminho do excesso:** cobertura pelo ritmo de 90 dias entre 91 e 180 dias, ou desacelerando com cobertura de 30 dias acima de 90.
- SKU em ruptura (cobertura abaixo de 15 dias) não entra no ranking de giro: giro alto ali é falta de estoque, não mérito.
- **Grade desbalanceada:** dentro da mesma família (mesmo começo de nome de produto, 3 ou mais SKUs), compare a % do estoque com a % da venda de 90 dias. Diferença acima de 15 pontos = grade comprada errada.

## Consultas
**1. Giro por fornecedor (e total)**
```sql
WITH s AS (
  SELECT sku, COALESCE(MAX(fornecedor),'(sem fornecedor)') forn, MAX(valor_estoque) valor, MAX(custo_unitario) custo,
         MAX(quantidade) qtd, MAX(COALESCE(vendas_90d_qtd,0)) v90
  FROM estoque_snapshot_diario
  WHERE data_snapshot = (SELECT MAX(data_snapshot) FROM estoque_snapshot_diario) AND quantidade > 0
  GROUP BY sku)
SELECT CASE WHEN GROUPING(forn)=1 THEN 'TOTAL' ELSE forn END forn, COUNT(*) skus, ROUND(SUM(valor)) estoque,
       ROUND(SUM(v90*custo)*4/NULLIF(SUM(valor),0),1) giro_ano,
       ROUND(365*SUM(valor)/NULLIF(SUM(v90*custo)*4,0)) dias
FROM s WHERE v90 > 0 AND qtd/(v90/90.0) >= 15
GROUP BY ROLLUP(forn) ORDER BY estoque DESC;
```
**2. Faixas (quanto está a caminho)**
```sql
WITH s AS (
  SELECT sku, MAX(quantidade) qtd, MAX(valor_estoque) valor,
         MAX(COALESCE(vendas_30d_qtd,0)) v30, MAX(COALESCE(vendas_90d_qtd,0)) v90
  FROM estoque_snapshot_diario
  WHERE data_snapshot = (SELECT MAX(data_snapshot) FROM estoque_snapshot_diario) AND quantidade > 0
  GROUP BY sku)
SELECT CASE WHEN v90 = 0 THEN '0 sem venda 90d (do Estoque)'
            WHEN qtd/(v90/90.0) > 180 THEN '1 excesso (do Estoque)'
            WHEN qtd/(v90/90.0) > 90 THEN '2 a caminho: 91-180 dias'
            WHEN v30 < 0.8*(v90/3.0) AND v30 > 0 AND qtd/(v30/30.0) > 90 THEN '3 desacelerando'
            ELSE '4 giro ok' END faixa,
       COUNT(*) skus, ROUND(SUM(valor)) valor
FROM s GROUP BY 1 ORDER BY 1;
```
**3. SKUs (detalhe)** — mesma base, com `produto`, `fornecedor`, `curva_abc`, cobertura 90 e 30 dias, giro e ritmo; filtre cobertura 90 dias acima de 90 **ou** ritmo abaixo de 80%; ordene por valor.
**4. Grade**
```sql
WITH s AS (
  SELECT sku, LEFT(MAX(produto),30) familia, MAX(quantidade) qtd, MAX(valor_estoque) valor, MAX(COALESCE(vendas_90d_qtd,0)) v90
  FROM estoque_snapshot_diario
  WHERE data_snapshot = (SELECT MAX(data_snapshot) FROM estoque_snapshot_diario) AND quantidade > 0
  GROUP BY sku),
f AS (SELECT familia FROM s GROUP BY familia HAVING COUNT(*) >= 3)
SELECT s.familia, s.sku, ROUND(s.qtd) qtd, ROUND(s.valor) valor, ROUND(s.v90) v90,
       ROUND(100.0*s.qtd/SUM(s.qtd) OVER (PARTITION BY s.familia)) pct_estoque,
       ROUND(100.0*s.v90/NULLIF(SUM(s.v90) OVER (PARTITION BY s.familia),0)) pct_venda
FROM s JOIN f USING (familia) ORDER BY 1, 4 DESC;
```
Para saber se o desbalanço é tamanho, cor ou modelo, olhe o fim do código (P/M/G, cor) e diga isso em palavras.

## Como interpretar
- Curva A com giro abaixo de 2 vezes por ano: compraram muito acima da venda, mesmo o produto sendo bom. A conversa é a próxima compra, não liquidação.
- Grade desbalanceada: a próxima compra vai só nos tamanhos que vendem; propor troca de grade com o fornecedor antes de liquidar.
- Desacelerando com cobertura subindo: agir agora (promoção, mudar de canal, kit) custa menos que liquidar daqui a 3 meses.
- Ritmo acima de 120%: avisar que a demanda do motor está velha (cobertura parece maior do que é).

## Saída padrão
`## Baixo giro` → giro total e por fornecedor · a caminho do excesso (R$) · grade desbalanceada · top SKUs · ação (próxima compra, troca de grade, promoção, canal).

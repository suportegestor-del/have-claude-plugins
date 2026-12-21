---
name: have-margem
description: Análise de margem no Have Gestor — DRE gerencial de vendas, cascata receita → margem bruta → margem de contribuição, MC% por canal, categoria e SKU, e vazamentos de margem (comissão, frete, imposto, custo). Use quando o consultor perguntar sobre margem, lucro por canal, rentabilidade de produtos, DRE gerencial, cascata ou "onde estou perdendo dinheiro".
---

> Esta skill é para pergunta de **uma área**. Pedido geral sobre o cliente ("analisa a X", "como está a X") vai para o Edson (`agente-gestor`), no modo completo e salvo no Have Gestor.

# Margem (DRE gerencial de vendas)

Leia antes `have-dados`. Os números devem bater com as telas **Margens > DRE** e **Cascata** do Have.

## Regras (iguais ao app)
- A DRE **só soma colunas gravadas**, nunca recalcula.
- Receita Líquida (ROL) = `SUM("Receita Liquida")`.
- Margem Bruta (MB) = `SUM("Margem Bruta")` (= ROL + CMV; CMV é negativo).
- Margem de Contribuição (MC) = `SUM("Margem Contribuicao Calc")` (= MB + Comissões + Frete). **Não some rebate de frete de novo**: já está em `"Frete"`.
- **MC % = MC ÷ ROL.** MB % = MB ÷ ROL.
- Conferência: se |MB + Comissões + Frete − MC| > R$ 1 no período, avise "MC divergente".
- Faixas de margem (ranking de SKU): boa ≥ 30%, ruim < 10%, negativa < 0%.
- Em empresas com custo vindo do sistema do cliente, o custo já vem sobrescrito no CMV: não ajuste.

## Consultas
**1. Cascata do período**
```sql
SELECT ROUND(SUM(COALESCE("Receita Bruta","Total Venda"))) AS receita_bruta,
       ROUND(SUM(COALESCE("Receita Bruta","Total Venda")) - SUM("Receita Liquida")) AS impostos,
       ROUND(SUM("Receita Liquida")) AS receita_liquida,
       ROUND(SUM("CMV")) AS cmv,
       ROUND(SUM("Margem Bruta")) AS margem_bruta,
       ROUND(SUM("Comissoes")) AS comissoes,
       ROUND(SUM("Frete")) AS frete,
       ROUND(SUM("Margem Contribuicao Calc")) AS mc,
       ROUND(100*SUM("Margem Contribuicao Calc")/NULLIF(SUM("Receita Liquida"),0),1) AS mc_pct
FROM bd_vendas
WHERE "Status" !~* '(cancel|devol|n[aã]o.?pago)' AND "Data" >= :inicio AND "Data" < :fim;
```
**2. Mensal** — mesma consulta com `date_trunc('month',"Data")` no SELECT/GROUP BY (6–12 meses).
**3. Por canal** — agrupe pelo canal canônico; inclua `100*SUM("Comissoes")/SUM("Receita Liquida")` e `100*SUM("Frete")/SUM("Receita Liquida")` para ver o que come a margem.
**4. SKUs que destroem margem**
```sql
SELECT "Sku", MAX("Nome Produto") AS produto,
       ROUND(SUM("Receita Liquida")) AS rol, ROUND(SUM("Margem Contribuicao Calc")) AS mc,
       ROUND(100*SUM("Margem Contribuicao Calc")/NULLIF(SUM("Receita Liquida"),0),1) AS mc_pct
FROM bd_vendas
WHERE "Status" !~* '(cancel|devol|n[aã]o.?pago)' AND "Data" >= :inicio AND "Data" < :fim
GROUP BY 1 HAVING SUM("Receita Liquida") > 0
ORDER BY mc ASC LIMIT 30;
```
**5. Por categoria** — agrupe por `"Categoria"`, ordene por MC.
**6. PMV (preço × volume × mix)** entre dois meses: volume = Δqtd × preço unitário anterior; preço = qtd atual × Δpreço unitário; mix = resto. Calcule por SKU e some.

## Como interpretar
- Comece pelo **MC % por canal**: o canal que mais fatura nem sempre é o que mais deixa margem.
- Frete > 15% da ROL num canal = forte candidato a renegociar logística, rever frete grátis ou preço mínimo.
- Comissão alta + frete alto + MC < 5% = canal que "paga para vender".
- SKUs com MC negativa e volume alto: subir preço, rever custo ou tirar do canal.
- Quantifique sempre: "subir a MC do canal X de 7,3% para 9% = + R$ N/mês" (ROL do canal × Δ pontos).

## Saída padrão
`## Margem` → cascata do período (tabela) · MC % por canal · 5 piores SKUs · 1 gráfico (cascata/waterfall ou barras MC% por canal) · ações com R$ de impacto.

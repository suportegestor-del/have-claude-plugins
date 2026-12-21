---
name: have-fluxo-caixa
description: Análise de fluxo de caixa no Have Gestor — saldo e movimentação diária da planilha de fluxo de caixa do cliente, contas a pagar por vencimento, parcelas de compras a vencer e recebimentos projetados das vendas. Use quando o consultor perguntar sobre caixa, saldo, capital de giro, contas a pagar, vencimentos, recebíveis ou "vai faltar dinheiro?".
---

> Esta skill é para pergunta de **uma área**. Pedido geral sobre o cliente ("analisa a X", "como está a X") vai para a skill `have-analise-cliente`, completa e salva no Have Gestor.

# Fluxo de caixa

Leia antes `have-dados`. O módulo antigo de extrato bancário (`caixa_*`) foi **desativado**: não use essas tabelas. Hoje o caixa vem de 4 fontes; **cheque quais têm dado** antes de concluir:

```sql
SELECT 'fc_lancamentos' fonte, COUNT(*) linhas, MIN(data)::text ini, MAX(data)::text fim FROM fc_lancamentos
UNION ALL SELECT 'contas_pagar', COUNT(*), MIN(data_vencimento)::text, MAX(data_vencimento)::text FROM contas_pagar
UNION ALL SELECT 'pedidos_compra', COUNT(*), MIN(COALESCE(vencimento_ajustado,vencimento))::text, MAX(COALESCE(vencimento_ajustado,vencimento))::text FROM pedidos_compra
UNION ALL SELECT 'repasse_vendas_90d', COUNT(*) FILTER (WHERE "Repasse Financeiro" IS NOT NULL AND "Repasse Financeiro"<>0), NULL, NULL FROM bd_vendas WHERE "Data" >= CURRENT_DATE-90;
```
Se nenhuma fonte tiver dado: diga "fluxo de caixa não integrado no Have para esta empresa" e recomende conectar a planilha (Fluxo de Caixa > Planilha). **Nunca invente saldo.**

## 1. Planilha de fluxo de caixa (`fc_*`)
- `fc_abas.papel`: use só abas `unidade` (ignore `consolidado`, `ignorar`, `pendente`). `fc_linhas.atividade` = operacional / não operacional / saldo; `tipo` = entrada / saída / saldo. `fc_lancamentos` tem valores **diários**.
- Regras do app: o Have refaz mês/ano/consolidado a partir dos diários (não confie nos totais da planilha); saldo inicial = primeira linha `SALDO INICIAL DO CAIXA` da aba + variações; transferências entre matriz e filial se anulam no consolidado.
```sql
WITH linhas AS (
  SELECT id AS linha_id, aba_id, rotulo, atividade, tipo FROM fc_linhas WHERE ativa AND tipo IN ('entrada','saida')),
abas AS (SELECT id AS aba_id, titulo FROM fc_abas WHERE papel = 'unidade')
SELECT date_trunc('month', data)::date AS mes, atividade, tipo, ROUND(SUM(valor)) AS valor
FROM fc_lancamentos JOIN linhas USING (linha_id) JOIN abas USING (aba_id)
GROUP BY 1,2,3 ORDER BY 1,2,3;
```
Maiores saídas: agrupe por `rotulo` e ordene pelo valor.

### Dinheiro entre empresas do grupo (obrigatório com 2 ou mais unidades)
Toda entrada que uma unidade recebe de outra precisa da **saída igual** na outra, no mesmo mês. Sem o par, o dinheiro está contado duas vezes. Ache as linhas pelo nome da outra unidade no `rotulo` (use os nomes das abas e de `subempresas`) e compare mês a mês, 3 meses realizados e a projeção:
```sql
WITH linhas AS (
  SELECT id AS linha_id, aba_id, rotulo, atividade, tipo FROM fc_linhas WHERE ativa AND tipo IN ('entrada','saida')),
abas AS (SELECT id AS aba_id, titulo FROM fc_abas WHERE papel = 'unidade')
SELECT titulo AS unidade, rotulo, tipo, date_trunc('month', data)::date AS mes, ROUND(SUM(valor)) AS valor
FROM fc_lancamentos JOIN linhas USING (linha_id) JOIN abas USING (aba_id)
WHERE (rotulo ILIKE '%transfer%' OR rotulo ILIKE '%nome da outra unidade%')
  AND data >= date_trunc('month', CURRENT_DATE) - INTERVAL '3 months' AND data < CURRENT_DATE + 90
GROUP BY 1,2,3,4 ORDER BY 1,2,4;
```
- **Pares batem no realizado e somem na projeção:** a entrada projetada não tem origem. Tire-a do saldo do grupo, mostre o saldo com e sem ela e ponha a correção da planilha no plano da semana. É inferência: escreva "provavelmente" e confirme com o cliente.
- Nenhuma opção de caixa pode usar o saldo de uma unidade formado por entrada sem origem.
- Se uma análise anterior recomendou usar esse dinheiro, diga na primeira linha do cartão que aquela recomendação não vale mais.

## 2. Contas a pagar
- Em aberto: `situacao <> 'baixado'`, valor = `saldo`. `empresa` = nome da unidade.
- Parcelas de `pedidos_compra` cujo `nf` = `contas_pagar.numero_doc` são a mesma dívida: **conte uma vez só**.
```sql
SELECT date_trunc('week', data_vencimento)::date AS semana, COUNT(*) titulos, ROUND(SUM(saldo)) AS a_pagar,
       ROUND(SUM(saldo) FILTER (WHERE data_vencimento < CURRENT_DATE)) AS vencido
FROM contas_pagar WHERE situacao <> 'baixado' AND data_vencimento < CURRENT_DATE + 90
GROUP BY 1 ORDER BY 1;
```
Concentração: top 10 `fornecedor` por `saldo` em aberto.

## 3. Parcelas de compras a vencer
```sql
SELECT date_trunc('month', COALESCE(vencimento_ajustado, vencimento))::date AS mes,
       ROUND(SUM(valor)) AS valor, COUNT(DISTINCT fornecedor) AS fornecedores
FROM pedidos_compra WHERE COALESCE(vencimento_ajustado, vencimento) >= CURRENT_DATE
GROUP BY 1 ORDER BY 1;
```

## 4. Recebimentos projetados (projeção, não título real)
Repasse médio por unidade (`"Repasse Financeiro"`/qtd, 12 meses, por SKU e canal) × previsão diária (`forecast_diario`), deslocado pelo prazo do canal (`vendas_canais_config.lead_time_dias`, padrão 3). Se não houver repasse: "recebíveis indisponíveis", nunca R$ 0. Para uma estimativa simples, use a ROL média diária dos últimos 30 dias por canal deslocada pelo prazo do canal.

## Como interpretar
- Compare entradas previstas × saídas comprometidas (contas a pagar + parcelas de compras) semana a semana nas próximas 8–12 semanas; aponte a primeira semana com saldo negativo.
- Compras sugeridas (`have-compras`) **somam** às saídas: cruze antes de recomendar comprar.
- Prazo médio de recebimento > prazo médio de pagamento = necessidade de capital de giro; estime em R$.

## Saída padrão
`## Fluxo de caixa` → fontes disponíveis · próximas 8 semanas (entradas × saídas) · vencidos · concentração por fornecedor · gráfico (barras empilhadas semanais + linha de saldo) · ações.

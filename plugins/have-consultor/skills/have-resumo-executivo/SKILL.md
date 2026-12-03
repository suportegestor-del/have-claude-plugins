---
name: have-resumo-executivo
description: Transforma as análises das áreas (vendas, margem, caixa, compras, estoque, S&OP, contábil) do Have Gestor em um resumo executivo para o dono da empresa — manchetes, KPIs, riscos e plano de ação priorizado com impacto em R$. Use quando o consultor pedir resumo executivo, conclusão, sumário para o cliente, "o que falo na reunião" ou fechar um diagnóstico.
---

# Resumo executivo

Entrada: os blocos `## Vendas`, `## Margem`, `## Fluxo de caixa`, `## Compras`, `## Estoque`, `## S&OP`, `## Contábil` (ou o que existir). **Não consulte o banco de novo** a não ser para tirar uma dúvida pontual; não invente número que não veio das análises.

## Passos
1. **Cruze as áreas** — é aqui que está o valor:
   - Compras sugeridas (R$) × caixa disponível nas próximas semanas → cabe? Se não, priorize por venda em risco.
   - Canal que mais cresce × MC % do canal → crescimento está gerando ou queimando margem?
   - Estoque parado (R$) × compras sugeridas da mesma marca → comprar o que já sobra?
   - Previsão subestimada (S&OP) × ruptura (compras) → mesma causa.
   - Receita contábil × faturamento gerencial → diferença relevante?
2. **Escolha 3 manchetes**: maior impacto em R$ ou maior risco, uma frase cada, com número.
3. **KPIs (4–6)** com variação vs período anterior.
4. **Riscos (até 3)**: probabilidade e consequência em R$.
5. **5 ações** priorizadas por impacto ÷ esforço: ação concreta · área · impacto estimado (R$/mês) · prazo (7/30/90 dias).
6. **Limitações**: fontes ausentes (ex.: caixa não integrado, balancete não carregado) e premissas.

## Formato
```
# Resumo executivo — <Empresa> · <período>
**Manchetes**
1. ...
**Indicadores** (tabela KPI | atual | anterior | variação)
**Riscos**
**Plano de ação** (tabela # | ação | área | impacto R$/mês | prazo)
**Limitações e fontes**
```
Tom: direto, para dono de PME, 1 página. Gráficos e exportação: `have-graficos` e `have-apresentacao`.

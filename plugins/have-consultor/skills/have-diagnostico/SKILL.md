---
name: have-diagnostico
description: Diagnóstico mensal de fechamento de uma empresa no Have Gestor — a análise completa do cliente com o último mês fechado contra o anterior e a média de 3 meses, mais resumo executivo de 1 página. Use quando pedirem "diagnóstico", "check-up", "fechamento do mês" ou "reunião mensal". Para "analisa a <cliente>" ou "como está a <cliente>", use have-analise-cliente.
---

# Diagnóstico mensal

É a análise completa da skill `have-analise-cliente` com outro período. **Siga a lista de execução dela inteira** (laudos de todas as áreas, comitê, conferência e gravação), com estas diferenças:

1. **Período:** último mês fechado, comparado ao mês anterior e à média dos 3 meses anteriores. Mês corrente só como "parcial". Se o consultor disser outro período, vale o dele.
2. **S&OP e Contábil** entram sempre que houver dado.
3. **Resumo executivo:** depois do comitê, monte com `have-resumo-executivo` (cruzamento entre áreas, manchetes e ações com R$) e ponha logo após o cartão.
4. **Salvar** com `salvar_analise`, sem perguntar, com o título "Diagnóstico <mês/ano>".
5. **No fim,** ofereça o relatório ou a apresentação (`have-apresentacao`) com gráficos (`have-graficos`).

Se o consultor pediu um foco (ex.: "diagnóstico de margem e compras"), faça só os laudos do foco, mais Saúde dos dados, e diga no cartão que é parcial.

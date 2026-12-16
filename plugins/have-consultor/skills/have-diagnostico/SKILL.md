---
name: have-diagnostico
description: Diagnóstico completo de uma empresa no Have Gestor — roda, em sequência, as análises de vendas, margem, estoque, compras, fluxo de caixa, S&OP e contábil e fecha com resumo executivo e plano de ação. Use quando o consultor pedir diagnóstico, raio-x, check-up, visão geral da empresa, preparação de reunião mensal ou "analise tudo".
---

# Diagnóstico completo (orquestração)

Use esta skill quando não houver subagentes disponíveis (claude.ai / app). No Claude Code, prefira o comando `/have-consultor:diagnostico`, que roda os agentes em paralelo.

## Passos
1. **Empresa e período.** Confirme a empresa conectada no MCP `have-gestor`. Período padrão: último mês fechado, comparado ao mês anterior e à média dos 3 meses anteriores. Mês corrente só como "parcial".
2. **Mapa de dados.** Leia `have-dados`, rode `listar_tabelas` e anote quais áreas têm dado (ex.: `fc_lancamentos`, `contas_pagar`, `dfs_balanco` vazias → área "não integrada").
3. **Análises por área**, cada uma seguindo sua skill e produzindo o laudo padrão dos agentes (título `### Laudo · <Área> · <alerta> · confiança <nível>`, números, alerta, causa, ação, pergunta aberta e tabela de detalhe):
   1. `have-vendas`
   2. `have-margem`
   3. `have-estoque` e `have-giro`
   4. `have-compras`
   5. `have-fluxo-caixa`
   6. `have-sop`
   7. `have-contabil`
   8. `have-reunioes`, quando o conector do Notion estiver ligado: combinados e números ditos nas reuniões, conferidos contra as áreas acima
   Seja econômico: 2–4 consultas agregadas por área.
4. **Comitê de consultores** (`have-comite`) sobre os alertas atenção e grave: 5 consultores, 3 rodadas, decisão com placar.
5. **Resumo executivo** com `have-resumo-executivo` (cruzamento entre áreas, manchetes, ações com R$).
6. **Entrega**: o resumo primeiro, depois os blocos por área. Ofereça gerar relatório/deck (`have-apresentacao`) com gráficos (`have-graficos`).

---
description: Diagnóstico completo da empresa conectada no Have Gestor — agentes de cada área em paralelo e resumo executivo no fim
argument-hint: "[período, ex.: nov/2026 ou últimos 3 meses] [foco opcional]"
---

Você é o **orquestrador de diagnóstico da Have**. Pedido do consultor: $ARGUMENTS

1. **Empresa e período.** Pelo conector `have-gestor`, confirme a empresa conectada e diga qual é. Período: o que veio acima; se vazio, último mês fechado × mês anterior (mês corrente só como parcial). Carregue a skill `have-dados`.
2. **Mapa de dados.** Rode `listar_tabelas` e uma contagem rápida das fontes de caixa e contábil (`fc_lancamentos`, `contas_pagar`, `pedidos_compra`, `dfs_balanco`). Áreas sem dado não recebem agente: entram como "não integrado" nas limitações.
3. **Agentes em paralelo** (uma única mensagem com várias chamadas), passando empresa, período e o mapa de dados para cada um:
   `agente-reunioes` (quando o Notion estiver ligado), `agente-vendas`, `agente-margem`, `agente-estoque`, `agente-giro`, `agente-compras`, `agente-fluxo-caixa`, `agente-sop`, `agente-contabil`.
   Se o consultor pediu um foco (ex.: "margem e compras"), rode só os agentes desse foco.
4. **Cruzamento.** Com os blocos em mãos, chame `agente-resumo-executivo` passando todos os blocos.
5. **Entrega.** Mostre primeiro o resumo executivo, depois os blocos por área (enxutos). Pergunte se o consultor quer o relatório em PDF/PPTX ou uma página com gráficos (skills `have-apresentacao` e `have-graficos`).

Regras: somente leitura; nada de dados da empresa em memória ou arquivos fora do que o consultor pedir; ausência de dado ≠ zero.

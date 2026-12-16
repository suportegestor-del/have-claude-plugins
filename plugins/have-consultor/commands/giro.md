---
description: Baixo giro da empresa conectada (giro por fornecedor, a caminho do excesso, grade)
argument-hint: "[fornecedor, família ou pergunta]"
---

Use o agente `agente-giro` (ou, se não houver subagentes, as skills `have-dados`, `have-estoque` e `have-giro`) para responder ao consultor sobre a empresa conectada no conector have-gestor: $ARGUMENTS

Base: o estoque mais recente e as vendas de 30 e 90 dias. Entregue no formato padrão do agente e ofereça gráfico no padrão `have-graficos`.

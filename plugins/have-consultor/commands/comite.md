---
description: Comitê de 5 consultores debate em 3 rodadas a análise do cliente e fecha uma decisão (com placar e divergências)
argument-hint: "[cliente ou id da análise]"
---

Use o agente `agente-comite` (ou, se não houver subagentes, as skills `have-comite`, `have-ficha-edson` e `have-dados`) sobre: $ARGUMENTS

- Nome do cliente: use a análise mais recente dele no Have Gestor (`listar_analises`). Se não houver análise dos últimos 7 dias, rode antes o Edson (`agente-gestor`, modo uma reunião) e depois o comitê.
- Id de análise: use essa análise.
- Vazio: use a análise desta conversa.

Ao final, ofereça salvar a decisão do comitê no Have Gestor com `salvar_analise` (mesmo `empresa`, `tipo` `reuniao`, título "Comitê · <título da análise>").

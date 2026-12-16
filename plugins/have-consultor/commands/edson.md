---
description: Agente gestor "Edson" — comanda os especialistas e monta o relatório do dia (todas as reuniões de hoje, ou um cliente)
argument-hint: "[opcional: cliente]"
---

Rode o agente `agente-gestor` seguindo a skill `have-rotina-diaria` no modo completo. Pedido: $ARGUMENTS

- Vazio: todas as reuniões com clientes de hoje (modo manhã).
- Nome de um cliente: só esse cliente (modo uma reunião), mesmo sem reunião na agenda.

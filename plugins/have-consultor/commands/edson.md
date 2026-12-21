---
description: Agente gestor "Edson" — comanda os especialistas e monta o relatório do dia (todas as reuniões de hoje, ou um cliente)
argument-hint: "[opcional: cliente]"
---

Pedido: $ARGUMENTS

- Nome de um cliente: siga a skill `have-analise-cliente` do começo ao fim, mesmo sem reunião na agenda.
- Vazio: siga a skill `have-rotina-diaria` no modo manhã, com todas as reuniões com clientes de hoje.

O `agente-gestor` e os especialistas podem ser usados se estiverem disponíveis. Se não carregarem, faça tudo em sequência com as skills.

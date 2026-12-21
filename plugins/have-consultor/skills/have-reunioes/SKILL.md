---
name: have-reunioes
description: Contexto das reuniões do cliente no Notion da Have — acha as reuniões (transcrições, resumos e notas) de um cliente na Central de transcrições, tira os combinados (quem, o quê, prazo), os números que o cliente falou e o que ficou pendente, e confere no Have Gestor o que dá para conferir. Use antes de preparar uma reunião, na rotina diária, no diagnóstico ou quando perguntarem "o que combinamos com o cliente", "o que ficou pendente", "o que falamos na última reunião".
---

# Reuniões do cliente no Notion

Precisa do conector do **Notion** ligado com a conta da Have (workspace da Have). Sem ele, diga em uma linha "Notion não conectado: sem contexto das reuniões" e siga sem esta parte. Nunca invente reunião, combinado ou fala do cliente.

## Onde ficam
- **Clientes** (banco): uma página por cliente (ex.: "Empresa X Comércio"), com Status, Contato Principal, Consultor e Data de Início. Dentro dela há a lista das transcrições e a dos documentos daquele cliente.
- **Central de transcrições** (banco): uma página por reunião. Campos úteis: `Assunto` (título, já traz a data), `Clientes` (relação com o banco Clientes), `Date`, `Criado em`, `Resumo`, `Summary`, `Produto / Objetivo`. O corpo tem as notas da reunião (pontos, decisões, próximos passos, caixas `[ ]` de tarefa) e a transcrição.
- **Reuniões HAVE CFO** (banco de reuniões internas, ex.: HAVE WEEKLY): às vezes falam do cliente. Use só se o cliente não tiver reunião própria nos últimos 30 dias.

## Passo a passo (só leitura)
1. **Achar o cliente:** busque o nome do cliente no Notion (`search`). Fique com a página cujo caminho é "Clientes". O nome no Notion pode ter erro de digitação ou ser a razão social: compare ignorando acento, caixa e palavras como "Comércio", "Ltda".
2. **Achar o banco de reuniões:** o resultado da busca de uma reunião traz o `parent_data_source_url` da Central de transcrições (o endereço do banco no Notion). Se não aparecer, busque "Central de transcrições" e abra (`fetch`) para pegar o endereço.
3. **Listar as reuniões** com `query-data-sources` em modo `rows`, ordenando por `Criado em` decrescente, `limit` 10, e filtro **OU**:
   - `Clientes` contém a página do cliente (`relation_contains`);
   - `Assunto` contém o nome curto do cliente (`string_contains`, ex.: "empresa x").
   Muitas reuniões não estão ligadas ao cliente pela relação: o filtro pelo título é obrigatório, não é plano B.
4. **Escolher:** as reuniões dos últimos **60 dias**, no máximo **5**, da mais nova para a mais velha. Sem reunião em 60 dias: pegue só a mais recente e diga há quantos dias foi.
5. **Ler cada uma** (`fetch` da página), nesta ordem:
   - **o corpo da página primeiro**: a seção de resumo da IA (`meeting-notes-section-summary`) traz *Action Items*, *Decisions*, *Open Questions* e *Summary*, e é a melhor fonte; depois as notas escritas pela equipe (`[ ]` de tarefa);
   - os campos `Resumo`/`Summary` do banco **não são confiáveis**: às vezes só descrevem os cumprimentos ou o clima, mesmo quando o corpo está completo;
   - se o corpo não tiver seção de resumo (só o modelo "Pontos principais / Decisões / Próximos passos" vazio), abra de novo com `include_transcript: true` e tire você os combinados e os números. Só na reunião mais recente e na anterior: a transcrição é longa, tem erros de reconhecimento de voz e os falantes vêm como letras (A, B, C). Use só o que estiver claro; número dito de forma confusa vai como "citado, a confirmar".
6. **Conferir no Have Gestor** (quando o conector have-gestor estiver ligado): até **3 consultas**, só para combinados com número ou prazo que o banco mostra (ex.: "liquidar a cadeira P500 até dezembro" → estoque dela hoje; "o mês fecha em R$ 300 mil" → faturamento do mês em `bd_vendas`). Regras das áreas em `have-dados` e na skill da área.

## O que tirar
- **Combinados:** quem, o quê, prazo. Muitos itens vêm "owner not stated": escreva "sem dono" e cobre o dono na pergunta. Dono "Have" ou nome do consultor = ação interna; dono do cliente = ação do cliente.
- **Números ditos na reunião** (faturamento, caixa, meta, estoque, prazo de fornecedor), com a data em que foram ditos.
- **Pendências e dúvidas** que ficaram abertas.
- **Mudanças** de rumo (meta nova, fornecedor trocado, canal novo, sócio novo).

## Situação de cada combinado
- **feito**: o dado ou uma reunião seguinte mostra que aconteceu;
- **pendente**: o prazo passou e nada mostra que aconteceu;
- **no prazo**: o prazo ainda não chegou;
- **não confere**: o que foi dito não bate com o dado (diga os dois números);
- **sem como conferir**: não há dado no Have Gestor (ex.: "contatar o banco").

## Saída (laudo)
```
### Laudo · Reuniões · <grave | atenção | nenhum> · confiança <alta | média | baixa>
**Reuniões lidas:** <n> · última em <dd/mm> (<há N dias>) · <assunto>
**Números:** 3, cada um: o que foi dito · quando · o que o Have Gestor mostra hoje
**Alerta:** combinado vencido ou número que não confere, com R$ (ou "nenhum")
**Confiança:** por quê (resumo fraco, reunião sem relação com o cliente, sem transcrição)

| Data | Quem | Combinado | Prazo | Situação | Conferência |
|---|---|---|---|---|---|

**Ditos x dado:** <número dito> · <número do Have Gestor> · <diferença>
**Mudanças:** <o que mudou desde a reunião anterior, ou "nada">
**Perguntar:** <1 pergunta que cobra um combinado com número>
```
- Atenção: combinado do cliente vencido, ou número dito que difere do dado em mais de 10%.
- Grave: combinado vencido ligado a caixa ou margem, ou 3 ou mais combinados vencidos.
- **Sem reunião nos últimos 60 dias:** o laudo é curto, em 3 linhas e **sem a tabela de combinados das reuniões** (combinados antigos sem retorno viram uma linha só: "Antigos sem retorno: <assunto> (<data>), …"): (1) data e assunto da última reunião com combinados de negócio, há quantos dias; (2) só os combinados vencidos que pesam em caixa, margem ou estoque (no máximo 3, com a conferência); (3) a pergunta ao cliente. Combinados "sem como conferir" ficam de fora. Se houver análise anterior da Have com plano da semana, acrescente uma tabela curta **"Plano da Have anterior"** (ação · prazo · aparece no dado? · conferência), só com as ações desse plano: é o acompanhamento que importa quando não há reunião. Alerta no máximo "atenção", a não ser que um combinado vencido de caixa confira como problema no dado.
- Escreva com suas palavras. Não copie trechos longos da transcrição: no máximo uma frase curta entre aspas quando a fala exata importar.

## Regras
- No Notion, **só leitura**: não crie, não edite e não comente páginas.
- Não guarde transcrição, nomes ou números de cliente em memória ou arquivos. O laudo só vai para a resposta e para `salvar_analise`.
- Reunião de outro cliente que cita este de passagem não conta como reunião dele.

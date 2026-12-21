---
name: have-rotina-diaria
description: Rotina diária automática da Have — lê a agenda do dia, acha as reuniões com clientes do Have Gestor, prepara cada reunião (3 números, 1 alerta, 2 perguntas), guarda cada análise no Have Gestor e monta um painel que se lê em 10 segundos; ao longo do dia, só avisa quando algo sai da linha. Use quando pedirem "rotina Have", "rotina diária", "prepara minhas reuniões", "briefing da manhã", "o que tenho hoje com clientes", em tarefas agendadas (Claude Duet, tarefas recorrentes) ou quando o pedido for só "rode a rotina". Para um cliente só ("analisa a <cliente>"), use have-analise-cliente.
---

# Rotina diária Have

Feita para rodar **sozinha**, numa tarefa agendada (ex.: Claude Duet, todo dia útil às 7h), sem o usuário digitar mais nada. Quem usa: o dono da consultoria, consultores e contadores que atendem vários clientes do Have Gestor.

Leia antes `have-dados` e `have-ficha-edson`. Regras de cada área: `have-estoque`, `have-giro`, `have-margem`, `have-vendas`, `have-sop`, `have-compras`. Reuniões do cliente no Notion: `have-reunioes`.

**Quem comanda é o agente gestor "Edson"** (`agente-gestor`): ele escolhe os especialistas de cada cliente, confere os laudos e manda cavar mais quando algo não fecha. Onde houver subagentes, rode o `agente-gestor` e deixe que ele chame os especialistas. Onde não houver ou eles não carregarem (app na web, Duet sem subagentes), siga a lista de execução da `have-analise-cliente` para cada cliente: faça você o papel do Edson, seguindo o arquivo do `agente-gestor` passo a passo e fazendo cada especialista em sequência com a skill da área.

## Modo
- **Manhã** (antes da primeira reunião ou quando pedirem o briefing): passos 1 a 7, entrega completa, com o Edson comandando a equipe no passo 4.
- **Acompanhamento** (rodadas ao longo do dia): só os passos 4 e 5 para os clientes do dia, no modo enxuto (sem especialistas), e o 7 quando houver alerta. Se nada passou dos limites, **não mande mensagem**. Se algo passou, mande só o alerta.
- **Uma reunião** ("prepara a reunião com a Empresa X"): passos 3 a 7 para esse cliente.

**Manhã com subagentes (um Edson por cliente):** quem roda a rotina é o dono do painel. Passe a cada `agente-gestor` o modo **manhã**, o cliente, a hora da reunião e a lista do dia; o cartão dele não escreve "Hoje: 1 reunião" nem "modo uma reunião". Quando todos voltarem, monte o painel do dia com uma linha por reunião e salve cada cartão (passo 7) com o painel no topo.

## 1. Agenda do dia
Use o conector de agenda que estiver ligado (Google Agenda, Outlook). Pegue os eventos de hoje, em `America/Sao_Paulo`. Sem conector de agenda: diga isso em uma linha e peça para conectar. Não invente reuniões.

## 2. Quem é o cliente de cada reunião
1. Descubra as empresas que o conector **have-gestor** libera. A lista está nas instruções do conector ou no campo `empresa` das ferramentas. Se o conector não tiver campo `empresa`, ele vê só a empresa do login: use essa.
2. Para cada evento, procure o nome da empresa (ou o código) no título, na descrição e no domínio dos e-mails dos convidados. Ignore acento e caixa.
3. Evento sem cliente reconhecido = reunião interna: liste no fim, sem análise.
4. Ficou em dúvida entre duas empresas: não escolha. Escreva "não identifiquei o cliente" naquela reunião.

## 3. Memória do cliente
Antes dos números, rode `listar_analises` (empresa do cliente, `limite` 5). Ignore as análises com "teste" no título: não foram reuniões. Se houver análise dos últimos 14 dias, abra a mais recente com `id` e use para:
- comparar os números de hoje com os da última vez ("parado caiu de R$ 1,2 mi para R$ 1,0 mi");
- não repetir pergunta já feita, ou cobrar a resposta dela.
Sem `listar_analises` no conector (versão antiga), siga sem memória.

**Reuniões no Notion:** se o conector do Notion estiver ligado, rode também o `agente-reunioes` (ou a skill `have-reunioes`) para o cliente: reuniões dos últimos 60 dias, combinados com prazo, números ditos e o que ficou pendente. Combinado do cliente vencido entra em "Pendente da última vez" com a data da reunião; número dito que não bate com o dado vira pergunta. No modo acompanhamento, pule esta parte.

## 4. Números de cada cliente
Passe `empresa` em toda chamada e **nunca some empresas diferentes**.

**Modo completo (manhã e uma reunião):** o Edson roda o ciclo dele (saúde dos dados primeiro, depois os especialistas escolhidos, conferência e até 2 rodadas de cavar mais, com no máximo 15 consultas por cliente) e, quando houver alerta, leva a resposta ao **comitê de consultores** (`have-comite`: 5 consultores, 3 rodadas, até 5 consultas a mais). No modo acompanhamento não há comitê. Os itens abaixo são o mínimo que o cartão precisa trazer.

**Modo enxuto (acompanhamento):** no máximo 6 consultas por cliente, só os itens abaixo.
1. **Frescor dos dados:** última data em `bd_vendas` e em `estoque_snapshot_diario`. Dado com mais de 2 dias de atraso vira alerta e entra como ressalva em todos os números.
2. **Vendas do mês:** faturamento do mês até ontem × mesmo período do mês anterior e × meta do mês (`forecast_meta_mes`), se houver. Se o mês anterior teve evento sazonal (ex.: Black Friday), compare também com o mesmo período do ano anterior e diga qual base vale (regra da ficha).
3. **Margem:** MC % do mês × mês anterior (regra de `have-margem`).
4. **Estoque parado:** valor com cobertura acima de 180 dias + sem venda em 90 dias (regra de `have-estoque`). **Antes, confira kits espelhados** (seção abaixo).
5. **Ruptura:** quantos SKUs curva A estão com alerta `RUPTURA IMINENTE` ou `PEDIR AGORA` em `ponto_pedido`.

Tabela ausente ou vazia = "sem dado", nunca zero.

### Kits espelhados (erro comum que infla o estoque)
Use a consulta de estoque espelhado do `agente-saude-dados`: SKUs com o mesmo começo de código e quase o mesmo valor de estoque são o mesmo estoque físico (ex.: muleta avulsa 22.629 un e "kit 2" 11.314 un, ambos ~R$ 435 mil). Use o estoque sem cópias como base, diga isso no cartão e ponha "kits sem cadastro" como alerta quando as cópias passarem de 10% do estoque.

## 5. Alertas (limites padrão; se o usuário der outros limites na tarefa agendada, valem os dele)
- Faturamento do mês abaixo de 90% da meta proporcional ao dia.
- MC % caiu mais de 2 pontos contra o mês anterior.
- Estoque parado acima de 30% do valor do estoque.
- 3 ou mais SKUs curva A em ruptura iminente.
- Dados atrasados mais de 2 dias, ou estoque inflado por kits.
Em cada cliente, escolha **um** alerta: o de maior impacto em R$.

## 6. Entrega
Primeiro o **painel de 10 segundos**, depois um cartão por reunião, na ordem da agenda.

```
# Rotina Have · <dia da semana>, <dd/mm>
**Hoje:** <n> reuniões com clientes · <n> alertas
| Hora | Cliente | Faturamento x meta | MC % | Parado (R$) | Alerta |

## <hh:mm> · <Cliente>
> <de quando são os dados e o período comparado, em 1 linha>

**Manchete:** <o problema e a resposta numa frase, em linguagem de dono (sem nome de sistema, tabela ou campo). Ex.: "O caixa fica R$ 120 mil negativo no dia 18: adiar marketing e um fornecedor e liquidar R$ 60 mil de excesso fecha o mês positivo.">

**Resposta da Have** (alerta do dia)
| Opção | O que fazer | Efeito em R$ | Contra |
|---|---|---|---|
| A | <ação concreta, com valores e datas> | <exemplo — pior saldo vai de −R$ 120 mil para +R$ 35 mil · folga R$ 30 mil> | <exemplo — o buraco volta no dia 28> |
| B | ... | ... | ... |
**Recomendação:** <opção (ou combinação) e por quê, em 1-2 linhas; já com o que o comitê decidiu>
**Comitê:** <placar (ex.: 4 a 1) · o insight novo mais forte · a divergência, se houver; sem repetir a decisão, que já está na Recomendação>

**Plano da semana**
| # | Ação | Quanto | Quem | Até | Efeito em R$ |
|---|---|---|---|---|---|
| 1 | <exemplo — liquidar os 3 SKUs de maior excesso com 15% de desconto no marketplace> | 450 un · R$ 80 mil em estoque | comercial | 22/12 | entra ~R$ 60 mil em 15 dias |

**Números de apoio:** <3 linhas, cada uma com período e comparação>
**Confirmar com o cliente:** <até 2 perguntas, só o que o dado não responde>
**Pendente da última vez:** <até 2 itens (análises anteriores e combinados das reuniões, com a data), ou "nada">

## Laudos dos especialistas
<o laudo de cada especialista chamado, inteiro, com o título `### Laudo · <Área> · <alerta> · confiança <nível>` e a tabela de detalhe>

### Laudo · Comitê · <decisão curta · placar> · confiança <nível>
<as 3 rodadas, os insights novos, a posição final de cada consultor e a divergência (formato da `have-comite`)>

### Laudo · Edson · <alerta do dia> · confiança <nível>
**O que mudou contra a rodada anterior:** <só se houver outra análise do mesmo cliente no mesmo dia>
**Plano do excesso (mês seguinte):** <quanto liberar, como, até quando>
**Somas conferidas:** <1-2 linhas>
**Cruzamentos:** <exemplo — caixa negativo → compra só da curva A em ruptura (R$ 18 mil); excesso de R$ 700 mil → fonte de caixa>
**Cavar mais:** <cada rodada: o que não fechava → o que se descobriu>
**Não chamados:** <especialista e motivo>
**Para a Have:** <ações internas: integrações, cadastros, correções de dado; não vão para o cliente>
```
- **Resposta antes de pergunta.** O que dá para calcular, o Edson calcula e recomenda; não devolve ao cliente como pergunta. Errado: "qual pagamento dá para adiar?". Certo: "adiar o marketing (R$ 70 mil) e o fornecedor X (R$ 30 mil) leva o pior saldo de −R$ 120 mil para −R$ 20 mil; o resto vem da liquidação do excesso".
- Toda ação tem número: quantidade, preço, data e efeito em R$. "Liquidar", "pedir", "idem" e "dono a confirmar" sozinhos não valem.
- Suposição (desconto, prazo de repasse, data de um pagamento) aparece escrita como suposição.
- Valores em R$ mil, percentuais com 1 casa, sempre com o período.
- A parte de cima (até "Pendente da última vez") cabe em uma tela: é o que se lê antes da reunião. Problema de dado não entra nela, salvo se mudar a decisão. A profundidade fica nos laudos, com as tabelas de SKUs completas, sem resumir em uma linha.
- Estoque: separe sempre **sem venda em 90 dias** de **excesso** (cobertura acima de 180 dias). "Parado" é só o primeiro.
- O laudo de Reuniões vem primeiro entre os laudos: é o contexto do que foi combinado.
- Baixo giro vem logo depois do Estoque, sempre: giro por fornecedor, grade desbalanceada e SKUs a caminho do excesso. Não some com o parado.
- Mande na resposta o painel e a parte de cima de cada cartão; diga que os laudos completos estão em Have > Análises da IA.

## 7. Salvar no Have Gestor
No modo manhã e no modo uma reunião, salve **um cartão por cliente** com `salvar_analise`:
- `empresa`: o cliente; `tipo`: `rotina_diaria` no modo manhã e no acompanhamento (mesmo com um Edson por cliente); `reuniao` só no modo uma reunião, quando alguém pediu um cliente avulso;
- `data`: **sempre o dia da reunião** no formato AAAA-MM-DD, mesmo que a rotina rode na véspera (sem `data`, o Have Gestor grava o dia em que rodou);
- `titulo`: "Rotina <dd/mm> · reunião das <hh:mm>"; `conteudo`: no modo manhã, primeiro o painel do dia inteiro (todas as reuniões, "Hoje: <n> reuniões"), depois o cartão deste cliente, com os números, o alerta e as perguntas.
**Nova rodada no mesmo dia:** antes de salvar, veja em `listar_analises` se já existe análise do mesmo cliente com a mesma `data`. Se existir, o título ganha "· substitui a nº <id>" e a primeira linha do conteúdo diz "Esta análise substitui a nº <id>: use esta." Os números que mudaram vão no laudo do Edson ("O que mudou contra a rodada anterior"), não no cartão.
No modo acompanhamento, salve só quando houver alerta novo (`tipo` `rotina_diaria`, título "Alerta <hh:mm>"). Se a gravação falhar, avise em uma linha e siga.

## Regras
- Nos dados da empresa e no Notion, só leitura. A única gravação é `salvar_analise`. Não envie e-mail, não convide ninguém e não altere a agenda.
- Não guarde dados de cliente em memória ou arquivos.
- Sem reunião com cliente hoje: mande uma linha ("Nenhuma reunião com cliente hoje") e os alertas dos clientes que tiveram reunião nos últimos 7 dias, se houver.

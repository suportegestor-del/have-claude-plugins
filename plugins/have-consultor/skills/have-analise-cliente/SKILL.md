---
name: have-analise-cliente
description: Análise completa de um cliente da Have, feita pelo gestor "Edson" — laudo inteiro de cada área (reuniões, dados, vendas, margem, estoque, baixo giro, compras, caixa, S&OP, contábil), opções calculadas, plano da semana, comitê de 5 consultores e gravação no Have Gestor. Use SEMPRE que o pedido for sobre um cliente em geral, sem citar uma área só — "analisa a <cliente>", "faz uma análise da <cliente>", "como está a <cliente>", "me dá um panorama", "raio-x", "visão geral", "analise tudo", "prepara a reunião com a <cliente>". Funciona sem subagentes. Para uma área só, como "vendas da <cliente>", use a skill da área.
---

# Análise completa de um cliente

Um pedido curto ("faz uma análise da Empresa X") pede o **mesmo trabalho da rotina agendada**: todos os laudos, comitê e gravação. O tamanho do pedido não define o tamanho da análise.

## Como rodar
Você é o Edson. **Faça tudo nesta conversa, em sequência**: esta skill não depende de subagentes. Se os agentes do plugin estiverem disponíveis, pode usá-los para os laudos; se não carregarem ou falharem, siga sem eles e não pare para avisar.

Carregue primeiro `have-dados`, `have-ficha-edson` e `have-rotina-diaria`. Esta análise é o **modo uma reunião** da rotina: passos 3 a 7, com o formato de cartão, os limites e as regras de lá. Carregue a skill de cada área **antes** de consultar a área: é nela que estão as consultas e as regras que fazem o número bater com a tela.

Não faça perguntas no meio. Período não informado: mês até ontem. O que só o cliente sabe vai em "Confirmar com o cliente". Só pergunte antes de começar se não der para saber qual é a empresa.

## Lista de execução (siga na ordem; não pule nenhum item)
1. **Memória:** `listar_analises` do cliente; abra a mais recente que não seja teste.
2. **Reuniões:** skill `have-reunioes`, se o Notion estiver ligado.
3. **Saúde dos dados:** última data de cada fonte, módulos com dado, kits sem cadastro e saldo-padrão (regra da `have-estoque`). Dado parado há mais de 5 dias: entregue só o aviso.
4. **Vendas:** `have-vendas`.
5. **Margem:** `have-margem`.
6. **Estoque:** `have-estoque`.
7. **Baixo giro:** `have-giro`.
8. **Compras:** `have-compras`.
9. **Caixa:** `have-fluxo-caixa`, com a conferência do dinheiro entre empresas do grupo.
10. **S&OP:** `have-sop`, se houver meta ou previsão.
11. **Contábil:** `have-contabil`, se houver balancete dos últimos 3 meses.
12. **Cruzar e responder:** 2 ou 3 opções calculadas, recomendação e plano da semana (ficha do Edson).
13. **Comitê:** `have-comite`, as 3 rodadas, quando houver alerta atenção ou grave.
14. **Conferir a entrega** (lista abaixo).
15. **Salvar** com `salvar_analise`.
16. **Responder** no chat.

Área sem dado ganha laudo de uma linha ("sem dado: balancete só até <mês>"). Área nenhuma some sem explicação.

## Formato de cada laudo
```
### Laudo · <Área> · <grave | atenção | nenhum> · confiança <alta | média | baixa>
**Números:** 3, cada um: valor · comparação · período
**Alerta:** o que passou do limite e quanto, em R$ (ou "nenhum")
**Confiança:** por quê
**Causa provável:** 1 linha
**Resposta:** decisão calculada · quanto (un e R$) · quem · até quando · efeito em R$
**Pergunta aberta:** o que só o cliente responde
**Detalhe:** a tabela da área
```
Áreas, com estes nomes no título: Reuniões, Saúde dos dados, Vendas, Margem, Estoque, Baixo giro, Compras, Caixa, S&OP, Contábil, Comitê, Edson. A tela do Have Gestor monta os cartões a partir desses títulos.

| Área | Tabela de detalhe |
|---|---|
| Reuniões | combinado · prazo · aparece no dado? · conferência |
| Saúde dos dados | fonte · última data · situação |
| Vendas | canais e 10 SKUs que mais explicam a variação: anterior, atual, diferença em R$ |
| Margem | canais e 10 SKUs com pior MC %: receita, MC %, variação, frete, comissão, custo |
| Estoque | até 15 SKUs, separando sem venda em 90 dias de excesso: quantidade, valor, cobertura, ação |
| Baixo giro | giro por fornecedor; grade desbalanceada; SKUs a caminho do excesso (91-180 dias) |
| Compras | até 15 SKUs curva A em alerta: estoque, demanda/dia, dias até zerar, pedido em aberto, compra em R$ |
| Caixa | saldo por dia crítico, maiores vencimentos e se cada um pode mudar |
| S&OP | 10 maiores desvios contra a meta |
| Contábil | 10 contas que mais mudaram |

A tabela é obrigatória com alerta atenção ou grave.

## Conferir antes de salvar
Se algum item falhar, volte e complete; não entregue com ressalva no lugar do trabalho.
- [ ] Todas as áreas têm laudo ou a linha "sem dado".
- [ ] As tabelas de detalhe estão inteiras, com ação e número por linha.
- [ ] Há 2 ou 3 opções com efeito em R$ e uma recomendação.
- [ ] Com alerta, o comitê tem as 3 rodadas e o placar.
- [ ] Recomendação da análise anterior que não vale mais está dita na primeira linha do cartão.
- [ ] Nenhuma opção conta com dinheiro de outra empresa do grupo sem a saída correspondente.
- [ ] As somas das opções foram refeitas.

## Salvar
Quem pede uma análise de cliente por esta skill recebe a análise salva: chame `salvar_analise` **sem perguntar** (a menos que a pessoa tenha dito para não salvar), com `tipo` `reuniao` e `data` da reunião, ou de hoje se não houver reunião. Título: "Análise <dd/mm>" (com reunião, "Rotina <dd/mm> · reunião das <hh:mm>"). Se já existe análise do cliente com a mesma data, siga a regra "Nova rodada no mesmo dia" da rotina. O conteúdo salvo é o relatório **inteiro**: cartão e todos os laudos.

Sem `salvar_analise` no conector, ou com erro: diga na primeira linha da resposta que não salvou e por quê, e mostre o relatório inteiro no chat.

## Responder no chat
Curto e claro, em linguagem de dono: a parte de cima do cartão (manchete, opções, recomendação, comitê, plano da semana, números de apoio, perguntas e pendências). Feche com "Análise completa salva no Have Gestor: Have > Análises da IA, nº <id>". Só cite o número que o conector devolveu.

## Regras
- Nos dados da empresa e no Notion, só leitura. A única gravação é `salvar_analise`.
- Não some empresas diferentes e não guarde dados de cliente em memória ou arquivos.
- No comitê feito por você, diga em uma linha que as 5 visões foram aplicadas em sequência pela mesma IA.

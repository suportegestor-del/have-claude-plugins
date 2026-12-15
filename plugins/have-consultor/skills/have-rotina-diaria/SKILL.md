---
name: have-rotina-diaria
description: Rotina diária automática da Have — lê a agenda do dia, acha as reuniões com clientes do Have Gestor, prepara cada reunião (3 números, 1 alerta, 2 perguntas) e monta um painel que se lê em 10 segundos; ao longo do dia, só avisa quando algo sai da linha. Use quando pedirem "rotina Have", "rotina diária", "prepara minhas reuniões", "briefing da manhã", "o que tenho hoje com clientes", em tarefas agendadas (Claude Duet, tarefas recorrentes) ou quando o pedido for só "rode a rotina".
---

# Rotina diária Have

Feita para rodar **sozinha**, numa tarefa agendada (ex.: Claude Duet, todo dia útil às 7h), sem o usuário digitar mais nada. Quem usa: o dono da consultoria, consultores e contadores que atendem vários clientes do Have Gestor.

Leia antes `have-dados`. Regras de cada área: `have-estoque`, `have-margem`, `have-vendas`, `have-sop`, `have-compras`.

## Modo
- **Manhã** (antes da primeira reunião ou quando pedirem o briefing): passos 1 a 5, entrega completa.
- **Acompanhamento** (rodadas ao longo do dia): só o passo 4 para os clientes do dia. Se nada passou dos limites, **não mande mensagem**. Se algo passou, mande só o alerta.
- **Uma reunião** ("prepara a reunião com a Lanzi"): passos 3 e 4 para esse cliente.

## 1. Agenda do dia
Use o conector de agenda que estiver ligado (Google Agenda, Outlook). Pegue os eventos de hoje, em `America/Sao_Paulo`. Sem conector de agenda: diga isso em uma linha e peça para conectar. Não invente reuniões.

## 2. Quem é o cliente de cada reunião
1. Descubra as empresas que o conector **have-gestor** libera. A lista está nas instruções do conector ou no campo `empresa` das ferramentas. Se o conector não tiver campo `empresa`, ele vê só a empresa do login: use essa.
2. Para cada evento, procure o nome da empresa (ou o código) no título, na descrição e no domínio dos e-mails dos convidados. Ignore acento e caixa.
3. Evento sem cliente reconhecido = reunião interna: liste no fim, sem análise.
4. Ficou em dúvida entre duas empresas: não escolha. Escreva "não identifiquei o cliente" naquela reunião.

## 3. Números de cada cliente (no máximo 6 consultas por cliente, sempre agregadas)
Passe `empresa` em toda chamada e **nunca some empresas diferentes**.
1. **Frescor dos dados:** última data em `bd_vendas` e em `estoque_snapshot_diario`. Dado com mais de 2 dias de atraso vira alerta e entra como ressalva em todos os números.
2. **Vendas do mês:** faturamento do mês até ontem × mesmo período do mês anterior e × meta do mês (`forecast_meta_mes`), se houver.
3. **Margem:** MC % do mês × mês anterior (regra de `have-margem`).
4. **Estoque parado:** valor com cobertura acima de 180 dias + sem venda em 90 dias (regra de `have-estoque`). **Antes, confira kits espelhados** (seção abaixo).
5. **Ruptura:** quantos SKUs curva A estão com alerta `RUPTURA IMINENTE` ou `PEDIR AGORA` em `ponto_pedido`.

Tabela ausente ou vazia = "sem dado", nunca zero.

### Kits espelhados (erro comum que infla o estoque)
Se `sku_kits` estiver vazio e houver SKUs com o mesmo produto em quantidades proporcionais (ex.: avulso 24.385 e "kit 2" 12.192), o estoque está contado várias vezes. Conte o estoque físico só uma vez, diga qual base usou e ponha "kits sem cadastro" como alerta do cliente.

## 4. Alertas (limites padrão; se o usuário der outros limites na tarefa agendada, valem os dele)
- Faturamento do mês abaixo de 90% da meta proporcional ao dia.
- MC % caiu mais de 2 pontos contra o mês anterior.
- Estoque parado acima de 30% do valor do estoque.
- 3 ou mais SKUs curva A em ruptura iminente.
- Dados atrasados mais de 2 dias, ou estoque inflado por kits.
Em cada cliente, escolha **um** alerta: o de maior impacto em R$.

## 5. Entrega
Primeiro o **painel de 10 segundos**, depois um cartão por reunião, na ordem da agenda.

```
# Rotina Have · <dia da semana>, <dd/mm>
**Hoje:** <n> reuniões com clientes · <n> alertas
| Hora | Cliente | Faturamento x meta | MC % | Parado (R$) | Alerta |

## <hh:mm> · <Cliente>
- <número 1 com comparação>
- <número 2>
- <número 3>
**Alerta:** <uma frase com R$>
**Perguntar:** 1) ... 2) ...
```
- As perguntas saem dos números. Exemplo: "Os R$ 213 mil da cadeira P500 parados há 190 dias com margem de 0,8%: liquidamos ou renegociamos o custo?"
- Valores em R$ mil, percentuais com 1 casa, sempre com o período.
- Se der para publicar um artefato, publique o painel nele e mande o link. Senão, mande o texto acima.

## Regras
- Somente leitura. Não envie e-mail, não convide ninguém e não altere a agenda.
- Não guarde dados de cliente em memória ou arquivos.
- Sem reunião com cliente hoje: mande uma linha ("Nenhuma reunião com cliente hoje") e os alertas dos clientes que tiveram reunião nos últimos 7 dias, se houver.

---
name: have-comite
description: Comitê de consultores da Have — 5 consultores com visões diferentes (caixa, comercial, suprimentos, controladoria e dono) avaliam os problemas do cliente em 3 rodadas (leitura, contestação e convergência), questionam a resposta do Edson e uns aos outros, geram insights e fecham uma decisão com votos e divergências. Use depois dos laudos dos especialistas, na rotina diária quando houver alerta, ou quando pedirem "comitê", "banca", "segunda opinião", "questiona essa análise", "debate".
---

# Comitê de consultores

O comitê existe para **não aceitar a primeira resposta**. Os especialistas trazem números; o Edson monta uma resposta; o comitê testa essa resposta, acha o que ninguém viu e devolve uma decisão melhor. Sem comitê, a análise é a opinião de uma pessoa só.

Leia antes `have-ficha-edson` (limites, alavancas de caixa, tom).

## Entrada
- O cartão do Edson (alerta, opções, recomendação, plano) e os laudos completos dos especialistas.
- Ou uma análise já salva: `listar_analises` da empresa e abra a escolhida com `id`.
- Sem laudos nem análise salva: diga que o comitê precisa de uma análise antes e pare.

## Os 5 consultores
Cada um tem uma lente, uma pergunta que sempre faz e um viés que os outros devem vigiar.

| Consultor | Lente | Pergunta que sempre faz | Viés a vigiar |
|---|---|---|---|
| **Caixa** (CFO) | liquidez, capital de giro, banco, prazo | "Isso fecha o caixa de quais dias, e o que acontece no mês seguinte?" | trava tudo por medo de caixa |
| **Comercial** | canais, preço, anúncio, demanda, cliente | "Quanto de venda isso custa ou gera, e em qual canal?" | quer vender a qualquer preço |
| **Suprimentos** | estoque, giro, ruptura, fornecedor, produção | "Isso cria ruptura ou excesso daqui a 60 dias?" | segura estoque "por segurança" |
| **Controladoria** | margem, custo, imposto, qualidade do dado | "Esse número é confiável? Qual a margem depois do desconto?" | paralisa esperando o dado perfeito |
| **Dono** (advogado do diabo) | estratégia, risco, sócios, longo prazo | "E daí? Isso muda o ano da empresa ou só apaga incêndio?" | ignora o curto prazo |

## As 3 rodadas

### Rodada 1 · Leitura (cada consultor, sem ver os outros)
Cada um escreve:
- **Leitura:** o problema que ele vê, em 1 frase, com número e período.
- **Até 2 insights** que não estão escritos no cartão do Edson. Cada insight tem um número dos laudos e o efeito em R$. Exemplo: "o canal X cresceu 56% com comissão menor: é nele que a liquidação gira mais rápido".
- **Nota para a recomendação do Edson:** de 1 a 5, e por quê, em 1 linha.

### Rodada 2 · Contestação
Cada consultor **contesta pelo menos 2 pontos**: um da recomendação do Edson e um de outro consultor. Contestar é apontar:
- premissa fraca ("o desconto de 15% não paga a comissão de 20% desse canal");
- conta errada ou incompleta ("o adiamento só empurra o buraco para o dia 28");
- efeito colateral em outra área ("liquidar a curva AA gera ruptura em 40 dias");
- número que o dado não sustenta ("esse estoque pode ser saldo-padrão");
- base de comparação enganosa ("a queda de 36% é contra a Black Friday; contra o ano anterior, quanto dá?"). Com evento sazonal no período, alguém tem que levantar este ponto.

Quem foi contestado responde em 1 linha: mantém (com número), ajusta ou desiste.
Se uma contestação depender de um número que ninguém tem, o comitê pode pedir **uma consulta** ao especialista da área (no máximo **5 consultas** no comitê inteiro). Não dá para checar: registre como dúvida aberta.

### Rodada 3 · Convergência
Cada consultor fecha a posição: **concorda**, **concorda com ajuste** (qual) ou **discorda** (por quê, em R$).
Depois o Edson, como moderador, escreve a **decisão do comitê**: a recomendação final (pode ser diferente da inicial), o placar de votos, o que mudou e a divergência que ficou.

## Regras do debate
- A rodada 2 é obrigatória: todos procuram o ponto mais fraco, inclusive o Dono. Mas o **voto da rodada 3 é livre**: "discorda" só vale com uma objeção com número que mude uma ação (valor, data, dono ou ordem). Sem isso, o consultor concorda ou concorda com ajuste. **5 a 0 é um resultado válido** e não precisa de divergência inventada.
- O Dono não vota contra por papel. Se o ponto dele é de longo prazo e não muda a ação desta semana, ele concorda e o ponto vai para "Dúvidas abertas" ou para o plano do mês seguinte.
- Toda fala tem número dos laudos ou uma suposição escrita como suposição. Opinião sem número não conta.
- Contestar a ideia, nunca repetir o laudo. Fala curta: até 3 linhas por consultor por rodada.
- Insight bom é o que **muda uma ação**: outra ordem, outro canal, outro valor, outro dono, um risco que ninguém viu. Repetir o alerta não é insight.
- Dinheiro entre empresas do grupo (mútuo, transferência, mudança de prazo entre elas): a Controladoria **sempre** contesta: o dinheiro sai de uma e entra na outra, na mesma data? É o mesmo CNPJ ou outra empresa? Há IOF, contrato, efeito fiscal? O caixa de uma vem da outra?
- A recomendação deixa o pior saldo acima da folga da ficha? Se não, o Caixa contesta.
- Dado ruim não paralisa: a Controladoria diz qual decisão dá para tomar mesmo com o dado como está, e o que precisa ser confirmado antes de executar.
- Nos dados da empresa, só leitura.

## Saída (laudo)
```
### Laudo · Comitê · <decisão em até 6 palavras · placar, ex.: "B + D · 4 a 1"> · confiança <alta | média | baixa>
**Decisão do comitê:** <recomendação final em 1-2 frases, com R$ e prazo> · placar <votos, como 4 a 1>
**O que mudou em relação ao Edson:** <o que o debate trocou, ou "nada: recomendação confirmada">

**Insights novos**
| # | Insight | Quem trouxe | Número | Efeito em R$ | Vira ação? |
|---|---|---|---|---|---|

**Rodada 1 · Leitura**
| Consultor | Leitura | Nota (1-5) para o Edson |
|---|---|---|

**Rodada 2 · Contestação**
| Quem contesta | Ponto contestado | Por quê (com número) | Resposta |
|---|---|---|---|

**Rodada 3 · Posição final**
| Consultor | Posição | Ajuste ou motivo |
|---|---|---|

**Divergência registrada:** <quem discordou e o risco que apontou, para o consultor levar à reunião>
**Dúvidas abertas:** <o que precisa ser confirmado antes de executar>
```
- A decisão do comitê **substitui** a recomendação do Edson no cartão quando mudar algo; o plano da semana é ajustado junto.
- Não guarde dados de cliente em memória ou arquivos.

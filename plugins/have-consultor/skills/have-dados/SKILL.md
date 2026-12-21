---
name: have-dados
description: Dicionário de dados e regras gerais do banco de uma empresa no Have Gestor (MCP have-gestor). Use SEMPRE antes de montar qualquer consulta SQL no MCP da Have — vendas, margem, estoque, compras, fluxo de caixa, S&OP ou contábil — para acertar nomes de colunas, filtros de status, unidades (subempresas) e evitar números duplicados.
---

# Have Gestor — dicionário de dados e regras gerais

O conector **have-gestor** dá acesso **de leitura** ao banco da empresa (a do login, ou as empresas liberadas nele). Ferramentas de dados: `listar_tabelas`, `descrever_tabela`, `consultar_sql`. Ferramentas de análises: `listar_analises` (análises salvas antes) e `salvar_analise` (guarda o texto de uma análise pronta no Have Gestor). Análise geral de cliente e rotina diária são salvas sempre, sem perguntar; análise de uma área só, quando o usuário pedir.

## Pedido geral de um cliente → Edson
Se o pedido for uma análise geral de um cliente ("analisa a Empresa X", "faz uma análise da X", "como está a X", "prepara a reunião com a X"), e não de uma área só (vendas, estoque…), não responda com uma skill de área: siga a skill `have-analise-cliente`, do começo ao fim. Ela funciona sem subagentes e salva com `salvar_analise`. Skill de área é só para pergunta de uma área.

## Antes de tudo
1. Descubra a empresa: a primeira resposta do conector informa "Empresa conectada: X". Diga ao usuário qual empresa está analisando.
2. Rode `listar_tabelas` uma vez. Nem toda empresa tem todas as tabelas: **tabela ausente ou vazia = "sem dado", nunca R$ 0**.
3. Limites do MCP: máx. **500 linhas** e **30 s** por consulta. **Sempre agregue** (GROUP BY, SUM, COUNT) e filtre período. Nunca traga linhas cruas de `bd_vendas` (centenas de milhares de linhas).
4. Moeda em **reais (BRL)**, não centavos (exceção: tabelas legadas `caixa_extrato`, em centavos). Datas de "hoje" em `America/Sao_Paulo`.
5. Se as ferramentas do conector tiverem o campo `empresa` (login que libera várias empresas), passe a empresa em toda chamada. Sem esse campo, o conector vê só a empresa do login, e para outra empresa é preciso outro conector. Nunca some nem misture empresas na mesma análise.

## Tabelas por domínio
| Domínio | Tabelas principais |
|---|---|
| Vendas / margem | `bd_vendas` (1 linha por item de pedido), views `vendas_por_dia`, `vendas_por_mes`, `vendas_por_sku_dia`, `vendas_por_sku_mes`, `curva_abc`, `vendas_canais_config`, `vendas_grupos_canais`/`vendas_grupos_nomes`, `tax_rules` |
| Cadastro | `cadastros_sku` (`"Sku"`, `"Marca"` = "fornecedor" nas telas, `custo_estoque_atual`, `custo_origem`), `sku_kits`, `sku_desativadas`, `fornecedores_mascaras` |
| Estoque | `ponto_pedido` (estoque oficial por SKU do motor), `estoque_snapshot_diario`, `estoque_consolidado`, `estoque_seguranca`, `estoque_fechamento_mensal` |
| Compras | `ponto_pedido` (sugestão), `po` (pedidos em aberto), `pedidos_compra` + `pedidos_compra_itens` (parcelas financeiras), `pc_fornecedores`, `fornecedores_config` |
| S&OP | `forecast_meta_mes`, `forecast_12m`, `forecast_diario`, `ppr_sku`, `semana_pedidos`, `sopc_config` |
| Fluxo de caixa | `fc_fontes`, `fc_abas`, `fc_linhas`, `fc_lancamentos` (planilha Google do cliente), `contas_pagar` |
| Contábil | `dfs_balanco` (balancete mensal), `dfs_estrutura` |
| Unidades | `subempresas`, `subempresa_canais`, `subempresa_origens`, `subempresa_bancos` |

Tabelas `caixa_*`, `extrato_openfinance`, `cenarios*`, `_backup_*`, `rev_backup_*`, `bd_vendas_old` são **legadas**: não use para conclusões.

## `bd_vendas` — colunas (nomes com espaço exigem aspas duplas)
- Chave: `("Data","Order ID","Produto ID")`. `"Data"` = data do **pedido** (não é data fiscal).
- Produto: `"Sku"`, `"Nome Produto"`, `"Categoria"`, `"NCM"`.
- Canal: `"Canal de venda"`, `"Canal Apelido"`. **Canal canônico:** `COALESCE(NULLIF(TRIM("Canal Apelido"),''), TRIM("Canal de venda"))`.
- Quantidade: `"Quantidade Vendida"`.
- Valores por item (somáveis): `"Receita Bruta"` (fallback `"Total Venda"`), `"Imposto"`/`"Imposto Produto"`, `"Receita Liquida"`, `"CMV"` (negativo), `"Margem Bruta"`, `"Comissoes"` (negativo), `"Frete"` (negativo, já com rebate), `"Margem Contribuicao Calc"`, `"Repasse Financeiro"`.
- **Nunca some** `"Total Venda Pedido"` ou `"Total Custo Pedido"` por linha: repetem o total do pedido em cada item.
- `"Ano"`, `"Mes"` (sem acento).

## Regras que valem para tudo
- **Venda válida:** `"Status" !~* '(cancel|devol|n[aã]o.?pago)'`.
- **Faturamento bruto:** `SUM(COALESCE("Receita Bruta","Total Venda"))` sobre vendas válidas.
- **Pedidos:** `COUNT(DISTINCT "Order ID")`. Ticket médio = faturamento ÷ pedidos.
- **Receita líquida** = bruta − |imposto|. O sinal do imposto muda por conector: use a coluna pronta `"Receita Liquida"`.
- **MC %** = MC ÷ **Receita Líquida** (não sobre a bruta).
- **Indisponível ≠ zero:** se a coluna/tabela vier nula ou vazia (ex.: `"Repasse Financeiro"`), diga "dado indisponível".
- **Unidade (subempresa):** se a unidade tem canais em `subempresa_canais`, filtre pelo canal canônico; senão, pelos SKUs com estoque nas origens de `subempresa_origens`. Um SKU pode estar em duas unidades: **não some unidades** sem deduplicar.
- **Categoria:** `bd_vendas."Categoria"`. **Fornecedor/marca:** `cadastros_sku."Marca"`. **Curva:** `curva_abc.abc_cruzada`.
- `ponto_pedido.demanda_diaria` é **texto com vírgula decimal**: `REPLACE(demanda_diaria, ',', '.')::numeric` (proteja com `~ '^[0-9]+([.,][0-9]+)?$'`).

## Boas práticas de resposta
- Mostre o período, a empresa e a fonte (tabela) de cada número.
- Arredonde para R$ mil ou R$ milhão em textos executivos; mantenha 1 casa nos percentuais.
- Se um número parecer fora do normal (ex.: estoque 3× maior que o esperado), verifique duplicidade antes de concluir.
- Consultas prontas por domínio: veja as skills `have-vendas`, `have-margem`, `have-fluxo-caixa`, `have-compras`, `have-estoque`, `have-sop`, `have-contabil`.

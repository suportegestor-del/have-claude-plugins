# Plugins Have para Claude

Marketplace de plugins da Have. Hoje tem um plugin: **have-consultor**.

## O que vem no `have-consultor`
- **Conector Have Gestor** (lê os dados sem alterá-los; só grava o texto das análises prontas, na tela Análises da IA). Na primeira vez o Claude pede login: entre com o seu usuário do Have. A empresa do login é a empresa analisada.
- **Agentes**: vendas, margem, fluxo de caixa, compras, estoque, baixo giro, S&OP, contábil, reuniões do cliente no Notion, comitê de 5 consultores e resumo executivo.
- **Orquestrador**: `/have-consultor:diagnostico [período] [foco]` roda os agentes em paralelo e fecha com o resumo executivo.
- **Atalhos**: `/have-consultor:vendas`, `:margem`, `:fluxo-caixa`, `:compras`, `:estoque`, `:giro`, `:reunioes`, `:comite`, `:sop`, `:contabil`, `:resumo`.
- **Skills** (funcionam também no claude.ai e no app): dicionário de dados (`have-dados`), uma por área, `have-diagnostico`, `have-resumo-executivo`, `have-graficos` (padrão visual Have) e `have-apresentacao` (relatório/deck).

## Instalar
### Claude (claude.ai / app desktop) — organização Have
O admin da organização adiciona este repositório como fonte de plugins da organização. Depois cada consultor:
1. Abre **Personalizar → Plugins**, encontra **have-consultor** e clica em **Instalar**.
2. Em **Conectores**, clica em **Conectar** no "have-gestor" e faz login com o usuário do Have.

### Claude Code
```
/plugin marketplace add suportegestor-del/have-claude-plugins
/plugin install have-consultor@have
```
Na primeira consulta, rode `/mcp` e autentique o servidor `have-gestor`.

## Outra empresa
Cada conexão vale para uma empresa. Para analisar outra, adicione outro conector com a URL abaixo e faça login como a outra empresa (ou desconecte e reconecte):
`https://have-gestor-api-suportegestor-3031.vercel.app/mcp`

## Skills recomendadas (habilitar na organização)
- Skills oficiais da Anthropic: **pptx**, **docx**, **xlsx**, **pdf** (exportar relatórios).
- Plugin **design** e skill **dataviz** (gráficos); plugin **frontend-design** do marketplace oficial da Anthropic (páginas e dashboards).
O `have-consultor` funciona sem elas; com elas, exporta arquivos e gráficos melhores.

## Uso
- "Faz um diagnóstico de novembro" → orquestrador completo.
- "Onde estou perdendo margem no Mercado Livre?" → agente de margem.
- "O que preciso comprar esta semana e cabe no caixa?" → compras + caixa.
- "Monta um one-pager para a reunião com o dono" → resumo executivo + apresentação.

## Segurança
- O conector não altera dados da empresa (escrita bloqueada no banco); a única gravação é o texto das análises, pela ferramenta `salvar_analise`, e tem limite de 500 linhas / 30 s por consulta.
- Acesso só para perfis admin, gestor, consultor e have; o admin revoga conexões em **Configurações → Conectar IA** no Have.
- Não salve dados de cliente em memória ou arquivos pessoais.

## Atualizar a URL do conector
Ao migrar a API, troque a URL em `plugins/have-consultor/.mcp.json` e no README, suba a versão em `plugin.json` e `marketplace.json`.

---
name: have-graficos
description: Padrão de gráficos e visualização da Have — paleta, tipografia, escolha do tipo de gráfico, KPIs e cascata, no estilo visual do Have Gestor. Use SEMPRE que for criar gráfico, dashboard, KPI, tabela visual ou relatório com gráficos a partir de dados do Have (página HTML, SVG, imagem, artifact, PPTX ou PDF).
---

# Gráficos no padrão Have

Visual limpo, estilo macOS, igual ao Have Gestor. Se a skill `dataviz` estiver disponível, use o método dela (escolha da forma, validação de cores) com **esta paleta**.

## Tokens (os mesmos do Have Gestor)
| Uso | Cor |
|---|---|
| Fundo da página | `#f5f5f7` |
| Cartão / superfície | `#ffffff`, borda `rgba(0,0,0,0.09)`, raio 12px, sombra `0 0 0 1px rgba(0,0,0,.04), 0 1px 2px rgba(0,0,0,.04), 0 8px 24px rgba(0,0,0,.06)` |
| Texto principal | `#1d1d1f` · secundário `#6e6e73` · terciário `#8e8e93` |
| Destaque (série principal) | `#007cdc` · claro `#3ba5ff` · forte `#0062b1` · fundo suave `#eaf3ff` |
| Positivo | `#16a34a` (fundo `#dcfce7`) |
| Negativo | `#dc2626` (fundo `#fee2e2`) |
| Atenção | `#d97706` (fundo `#fffbeb`) |
| Séries extras (nesta ordem) | `#007cdc`, `#7c3aed`, `#f97316`, `#16a34a`, `#3ba5ff`, `#8e8e93` |
| Grade / eixos | `rgba(0,0,0,0.06)`, rótulos `#6e6e73` 12px |

Fonte: `-apple-system, BlinkMacSystemFont, 'SF Pro Text', 'Segoe UI Variable Text', 'Segoe UI', system-ui, sans-serif` (sem Google Fonts). Números de KPI: mesma família, peso 600, `font-variant-numeric: tabular-nums`.

## Qual gráfico usar
| Pergunta | Forma |
|---|---|
| Evolução no tempo (faturamento, MC%) | Linha (1–3 séries); barras se ≤ 6 períodos |
| Comparar canais/categorias | Barras horizontais ordenadas (maior em cima) |
| Receita → margem (cascata/DRE) | Waterfall: entradas em azul, deduções em vermelho, totais em cinza escuro `#1d1d1f` |
| Previsto × realizado | Linha realizado sólida azul + previsto tracejado cinza |
| Composição (até 5 partes) | Barra 100% empilhada (evite pizza; nunca pizza com > 5 fatias) |
| Cobertura de estoque por faixa | Barras na ordem das faixas (0-30 … >360), faixas críticas em vermelho/âmbar |
| Caixa semanal | Barras entradas (verde) × saídas (vermelho) + linha de saldo azul |
| KPI isolado | Tile: rótulo 12px cinza, valor 28–32px, variação com seta e cor (verde/vermelho) |

## Regras
- Um gráfico = uma mensagem. O título diz a conclusão ("Frete consome 21% da receita no Mercado Livre"), não só o tema.
- Cor tem significado: azul = dado principal, vermelho = ruim/negativo, verde = bom; o resto em cinza. No máximo 1 cor de destaque por gráfico além do cinza.
- Valores em R$ abreviados (R$ 1,2 mi; R$ 340 mil), formato brasileiro (vírgula decimal, ponto de milhar). Percentuais com 1 casa.
- Sempre: período, empresa e fonte no rodapé ("Fonte: Have Gestor · bd_vendas · nov/2026").
- Rótulos de dado direto nas barras quando ≤ 12 barras; dispense a legenda quando houver uma série só.
- Eixo Y de barras começa em zero. Sem 3D, sem sombra em barras, sem gradientes.
- Acessível: contraste mínimo 4.5:1 para texto; não dependa só de cor (use rótulo ou ícone ▲▼).

## Modelo do cartão de gráfico (página, relatório ou artifact)
- Cartão branco com o raio e a sombra da tabela de tokens e 20px de respiro interno.
- Título: 15px, peso 600, texto principal, com a conclusão. Subtítulo: 12px, texto secundário, com o período, 12px acima do gráfico.
- Gráfico com cerca de 260px de altura; textos dos eixos na fonte do padrão, em `#6e6e73`; linhas de grade em `rgba(0,0,0,0.06)`.
- Em imagem gerada por código (Python e afins): fundo branco, sem as bordas de cima e da direita, só a grade horizontal, bem clara, e as cores acima.

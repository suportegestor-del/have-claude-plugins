# Have Consultor

Agentes de análise para **clientes e consultores do Have Gestor**, a plataforma de gestão de estoque, vendas, compras e finanças da Have. O plugin transforma perguntas em linguagem natural em análises com os mesmos números das telas do Have Gestor e fecha com um resumo executivo e um plano de ação em reais.

## O que faz
- **Diagnóstico completo** da empresa: vendas, margem, estoque, compras, fluxo de caixa, S&OP (previsão × realizado) e contábil, com o cruzamento entre as áreas (por exemplo: as compras sugeridas cabem no caixa? o canal que mais cresce dá margem?).
- **Agente gestor "Edson"**: chefia a rotina diária. Escolhe os especialistas de cada cliente, confere os laudos, manda cavar mais quando algo é grave ou não fecha e escreve o relatório do dia. As prioridades e limites dele ficam na skill `have-ficha-edson`, que cada pessoa pode ajustar.
- **Agentes especialistas**: saúde dos dados (atraso e kits sem cadastro), vendas, margem, fluxo de caixa, compras, estoque, baixo giro, S&OP, contábil, preço contra concorrentes, reuniões do cliente no Notion (combinados, números ditos e pendências, conferidos no Have Gestor) e resumo executivo.
- **Comitê de consultores**: 5 consultores (caixa, comercial, suprimentos, controladoria e dono) debatem a resposta do Edson em 3 rodadas (leitura, contestação e convergência), geram insights e fecham uma decisão com placar e divergências. Todos devolvem o mesmo laudo: números, alerta, confiança, causa, ação e pergunta aberta.
- **Skills** com o dicionário de dados e as regras de cálculo do Have Gestor, padrão de gráficos e modelo de relatório/apresentação.
- **Comandos** (Claude Code): `/have-consultor:edson`, `:rotina`, `:diagnostico`, `:vendas`, `:margem`, `:fluxo-caixa`, `:compras`, `:estoque`, `:giro`, `:reunioes`, `:comite`, `:sop`, `:contabil`, `:resumo`.

## Requisitos
É preciso ter um **usuário ativo no Have Gestor** com perfil admin, gestor, consultor ou have. Sem esse login o plugin não acessa dado nenhum.

## Como instalar
- **Claude (web e app):** procure "Have Consultor" em Personalizar → Plugins e clique em Instalar.
- **Claude Code:**
  ```
  /plugin install have-consultor --marketplace suportegestor-del/have-claude-plugins
  ```

## Como conectar
1. Instale o plugin.
2. Na página do plugin, em **Conectores**, clique em **Conectar** no conector **have-gestor**.
3. Faça login com o seu usuário do Have Gestor e autorize. A empresa do login é a empresa analisada.
4. Para analisar outra empresa, adicione outro conector com a mesma URL e faça login como a outra empresa.

## Rotina automática no Claude Duet (dono, consultores e contadores)
A skill `have-rotina-diaria` roda sozinha todo dia: lê a agenda, acha as reuniões com clientes do Have Gestor e o agente gestor Edson prepara cada uma com os especialistas (3 números, 1 alerta, 2 perguntas, a pendência da última vez e a ação com dono e prazo). Manda um painel que se lê em 10 segundos e salva cada cartão no Have Gestor (Have > Análises da IA). Ao longo do dia, só avisa quando um cliente passa dos limites. Configuração, uma vez por pessoa:
1. No Claude Duet, instale o plugin **Have Consultor**.
2. Conecte a **agenda** (Google Agenda ou Outlook) e o conector **have-gestor**, com o login que enxerga os clientes da pessoa.
3. Em **Agendados**, crie duas tarefas:
   - Todo dia útil às 7h: `Rode a rotina diária Have.`
   - Todo dia útil, a cada 3 horas, das 10h às 18h: `Rode a rotina diária Have em modo acompanhamento.`
4. Para o Duet reconhecer o cliente, o nome da empresa precisa estar no título ou na descrição da reunião (ex.: "Reunião Empresa X").

No Claude Code, o mesmo roda com `/have-consultor:rotina`.

## Exemplos
- "Faz uma análise da Empresa X." (análise completa, com comitê, salva no Have Gestor)
- "Faz um diagnóstico de novembro."
- "Onde estou perdendo margem no Mercado Livre?"
- "O que preciso comprar esta semana e isso cabe no caixa?"
- "Monta um resumo executivo de uma página para a reunião com o dono."

## Dados e segurança
- O conector **have-gestor** (`https://have-gestor-api-suportegestor-3031.vercel.app/mcp`) é operado pela Have, usa OAuth com o login do Have Gestor e **lê** os dados da empresa sem poder alterá-los: as consultas de escrita são bloqueadas no banco, com limite de 500 linhas e 30 segundos por consulta. A única gravação é `salvar_analise`, que guarda o texto de uma análise pronta no Have Gestor (tela Análises da IA), separado dos dados da empresa. A análise completa de cliente, o diagnóstico e a rotina diária são salvos automaticamente; para não salvar, basta dizer no pedido.
- Cada conexão vê somente a empresa do usuário que fez login. O administrador da empresa pode ver e revogar conexões no Have Gestor (Configurações → Conectar IA), e toda consulta fica registrada em log de auditoria.
- O plugin não guarda dados, não envia dados para outros serviços além do conector declarado e não executa código local. Skills, agentes e comandos são apenas instruções em texto.

## Suporte
Abra uma issue em https://github.com/suportegestor-del/have-claude-plugins/issues ou fale com o seu consultor Have.

---

**English summary.** Have Consultor gives Have Gestor customers and consultants analysis agents (sales, margin, cash flow, purchasing, inventory, S&OP, accounting) plus an orchestrated diagnosis and an executive summary. It connects to the OAuth-protected Have Gestor connector, which reads company data without changing it and can only save finished analysis text back to Have Gestor (salvar_analise), and requires an active Have Gestor account; each connection only sees the company of the signed-in user.

Licença: proprietária, veja [LICENSE](LICENSE).

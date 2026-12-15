# Política de privacidade — plugin Have Consultor

Última atualização: 3 de dezembro de 2026.

## O que o plugin é
O plugin **Have Consultor** é um conjunto de instruções em texto (skills, agentes e comandos) para o Claude e a declaração de um conector, o **have-gestor**, operado pela Have Grupo. O plugin não contém código executável e não guarda dados.

## Quais dados são acessados
- Só há acesso a dados depois que a pessoa conecta o conector **have-gestor** e faz login com o próprio usuário do Have Gestor (OAuth). Sem login, nenhum dado é acessado.
- Cada conexão vê **somente a empresa do usuário que fez login**, e somente para perfis autorizados (admin, gestor, consultor, have).
- O acesso aos dados da empresa é **de leitura**: vendas, estoque, compras, finanças e contabilidade, agregados conforme a pergunta. Colunas sensíveis, como senhas e tokens, não ficam visíveis.
- A única gravação é a ferramenta `salvar_analise`: guarda no Have Gestor o texto de uma análise pronta (rotina diária, reunião, diagnóstico), com a empresa, o usuário e a data, para a equipe ler na tela Análises da IA. Nenhum dado da empresa é alterado.

## O que a Have registra
O servidor do conector registra, para auditoria e segurança: usuário, empresa, aplicativo de IA usado, consulta executada, número de linhas, duração e eventuais erros. As conexões (autorizações) ficam guardadas até expirarem ou serem revogadas. O administrador da empresa vê e revoga conexões no Have Gestor em Configurações → Conectar IA.

## Para onde os dados vão
Os resultados das consultas são enviados ao Claude, da Anthropic, para responder à pergunta feita na conversa, conforme os termos e a política de privacidade da Anthropic. O plugin não envia dados para nenhum outro serviço além do conector declarado.

## Retenção
O plugin não retém dados. Os registros de auditoria seguem a política de retenção do Have Gestor. As conversas seguem as configurações da conta Claude de quem usa.

## Menores de idade
O plugin é destinado a uso profissional por empresas clientes da Have e não é dirigido a menores de 18 anos.

## Contato
Dúvidas ou pedidos sobre dados: abra uma issue em https://github.com/suportegestor-del/have-claude-plugins/issues ou fale com o seu consultor Have.

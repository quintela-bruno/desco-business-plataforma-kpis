# 09 — Decisões e aprendizados

## Decisões de arquitetura (resumo dos ADRs do plano)

As decisões foram tomadas em setembro de 2026, num plano escrito antes do código, confrontando o escopo do
MVP com o projeto irmão de atendimento que já rodava em produção. O plano completo está resumido em
[11 — Plano de reaproveitamento](11-plano-de-reaproveitamento.md).

| # | Tema | Decisão | Trade-off aceito |
|---|---|---|---|
| D1 | Backend | TypeScript + Fastify, não Python + FastAPI | Drivers de dados em Node são menos tradicionais; ganha-se o casco de plataforma testado e uma linguagem só no monorepo |
| D2 | Infraestrutura | AWS no padrão do projeto irmão, com recursos novos e isolados, não um PaaS | Dependência do time de plataforma para rede e GitOps; ganha-se rede privada até os bancos, cofre e governança existentes |
| D3 | Autenticação | Google OIDC no lugar de senha, mantendo a sessão JWT com revogação | Refresh token no cliente (Bearer) no MVP; SPA e API sob o mesmo domínio desde o início deixam a migração para cookie `HttpOnly` barata |
| D4 | Acesso ao banco | `pg` com SQL parametrizado e helpers pequenos | Sem query builder; disciplina de nunca usar o pool fora da transação com identidade |
| D5 | RLS | Real desde a primeira semana, com FORCE e papéis sem privilégio | Um dia de migration e helper; toda leitura de tabela com policy precisa de identidade |
| D6 | Autorização | Uma tabela sujeito × recurso × ação, negação por padrão, fail-closed, 404 | Sem banco não há decisão de acesso: a resposta é 503, nunca acesso indevido |
| D7 | Auditoria | Escrita e leitura, com resultado, e-mail do ator e particionamento mensal | Volume de leitura ordens de grandeza maior; partições resolvem retenção |
| D8 | Tempo real | Sem WebSocket no MVP, polling de 60 s | Pendências com até um minuto de atraso; API sem sticky session |
| D9 | Segredos de fonte | AES-256-GCM com chave fora do banco, não Fernet | — |
| D10 | Snowflake | Driver oficial com par de chaves; SQL REST API como plano B | Validar o driver na imagem Alpine na primeira semana |
| D11 | Catálogo | YAML no repositório, aplicado por Job pós-migration | Dois donos (Git e tela) exigem regras de quem prevalece |
| D12 | Gráficos | Fora do MVP, grade CSS | Revertido depois, por decisão do time, com o produto em uso |
| D13 | Contratos | Pacote Zod compartilhado | Meio dia de configuração |
| D14 | Vocabulário | Português no schema e nas rotas do domínio | Dois idiomas no código depois que a constituição passou a pedir inglês no que nasce novo |

## Decisões da evolução (novembro de 2026)

Com o produto em uso, o time tomou outra leva de decisões estruturais, quase todas registradas em spec própria:

| Tema | Decisão | Alternativa descartada e motivo |
|---|---|---|
| Recuperar o que foi apagado | Lixeira de 30 dias numa tabela de fotos, restaurando com o mesmo id | Coluna `excluido_em`: um filtro a mais em dezenas de consultas |
| Painéis de assunto repetido | Fundir, com tabela de redirecionamento e migration que move favoritos, recentes, anotações e concessões | Apagar e deixar os links quebrarem |
| Mandar valores pela API | Token com tipo, cada tipo com lista própria, e o de coleta sem herança de administrador | Abrir a lista do token existente, que alcança datasets e painéis |
| Alerta por métrica | "Ruim" é pior que a meta **e** que o ano anterior, só na direção ruim, com 7 dias de silêncio; o alerta pertence à métrica, não ao bloco | Alertar contra uma referência só, que dispara com meta planejada baixa ou ano anterior com campanha |
| Painéis com informação demais | No máximo 6 blocos à vista por aba e o resto em "Ver o detalhe", como gate do catálogo | Teto de blocos por aba, que obrigaria apagar conteúdo |
| Modelos preditivos | Um workspace com um painel por modelo, no mesmo molde, sempre fechando na saúde do modelo com veredito | Métricas soltas de cada modelo nos painéis de negócio |
| Infraestrutura | RDS Single-AZ com backup automático de 7 dias e AWS Backup de 35 dias, e cache Valkey, dimensionados pelo uso medido; nó menor, instâncias reservadas e retenção de backup menor avaliados e deixados para depois | Dimensionar pelo pico teórico, sem medir o uso |

## O que a execução mudou no plano

O plano ganhou uma seção final, escrita depois de construir, com o que a realidade contradisse:

1. **Os charts foram escritos do zero** em vez de copiar o contrato do chart do projeto irmão, para cada chave de
   values (migrations e rollout incluídos) ter um template que a lê e um teste que garante isso.
2. **O reaquecimento cobre o recorte padrão**, não todo recorte já pedido: o banco guarda o hash dos parâmetros, e
   hash não se desfaz.
3. **O intervalo do worker é de 2 minutos, não 5**: com cache de 15 minutos e corte em 80%, a janela para agir é de
   3 minutos. Um teste refaz a conta.
4. **O catálogo de KPIs é a referência comum das áreas**: só resolve o problema de definições concorrentes se todas
   consultarem a mesma ficha. A edição continua restrita.
5. **A tela de configurações saiu do menu**: item que abre tela vazia promete algo e manda quem procura para o lugar
   errado.

## Desafios de engenharia resolvidos

| Desafio | Contexto | Solução | Garantia que ficou |
|---|---|---|---|
| Confiança OIDC da role do CI com *immutable subject claims* | O GitHub emite o `sub` com os IDs numéricos da organização e do repositório, formato diferente do da maior parte da documentação | O runbook pergunta o formato ao GitHub e aceita os dois; quando a role já existe, atualiza a confiança | Reexecução idempotente que converge |
| PDB e pods de Job no mesmo namespace | Os pods dos Jobs têm os mesmos rótulos do Deployment | Discriminador de componente no seletor do PDB | Teste que reprova seletor sem discriminador |
| Carga de dados em tabela com RLS e FORCE | Superusuário ignora RLS mesmo com FORCE, então validar como superusuário não reproduz o papel do Job | Carga do dono com `NO FORCE` explícito, FORCE de volta **depois** do último passo que lê a tabela, e auto-conferência de que voltou | Validação sempre com papel sem privilégio |
| Variável nova no Secret chegando aos pods | `envFrom` é lido no start; Deployment inalterado não reinicia | Conferir dentro do pod e rollout restart | Procedimento no runbook |
| Partições da auditoria com menor privilégio | O papel da aplicação não tem `CREATE` no schema, por desenho | Funções `SECURITY DEFINER` do dono para criar e apagar partição, com validações de nome, faixa e piso de retenção | Verificação do worker conecta como a aplicação |
| Leitura de tabelas com RLS | Fora da transação com identidade, o Postgres aplica a policy sem usuário e devolve zero linhas | Toda leitura "como usuário" e, nas travas de integridade, recusa de quem não vê | Varredura que reprova consulta crua sobre tabela com policy |
| Tempo de warehouse ligado nas cargas diárias | Consultas diárias espalhadas em rodadas mantinham o warehouse ativo entre elas | Diários juntos, 4 em paralelo, e chave do dia novo esperando a janela | Spec própria |
| Dataset que depende de coluna nova do warehouse | O dbt de produção e o catálogo da plataforma têm ciclos de deploy independentes | PR em rascunho até a sonda de produção mostrar a coluna | Teste que guarda o `DESCRIBE` da tabela de origem |
| Webhook do Argo CD a partir do GitHub | O host do Argo CD resolve para IP privado, fora do alcance do GitHub | Sincronização por polling, medida entre cerca de 1 e 10 minutos | Pedido à plataforma registrado na fila |
| Frescor de resultado em cache | O cache guarda o último resultado mesmo quando a atualização de fundo falha | O executor confere se a última execução da mesma chave falhou e marca o resultado do cache como desatualizado, com a hora | Teste do executor com falha depois do cache |
| Warehouse fora do horário útil | Diário reaquecendo antes da carga, recorte com falha tentando a cada rodada e cache diário com validade contada da leitura | Diário só depois da janela, espera de meia hora depois da falha, cache válido até a janela seguinte | Testes de custo do reaquecimento |
| Correção de um número já aprovado | O painel precisa manter o número aprovado enquanto a correção espera aprovação | Uma aprovada e uma pendente convivem; a aprovada só sai quando outra passa a valer | Migration com auto-conferência e regra de substituição testada |
| Mudança de rótulo ou formato sem mudar o SQL | O cache guarda a resposta montada, e a chave só muda quando o SQL muda | O esquema de saída vigente é aplicado também ao resultado do cache | Teste do executor |
| "Atrasado" igual para todo mundo | Lido como quem pede, o RLS esconde os envios de outros; lido como sistema, o usuário técnico não vê nada | Ler com a identidade do responsável pelo KPI e devolver "não sei" quando ele não vê o formulário | Verificação ao vivo da coleta no CI |
| Capacidade de nós na troca programada de AMI | A cota de vCPU on-demand da conta é compartilhada por todos os projetos | Aumento de cota junto à AWS e conferência de cota e NodeClaims antes de cada rotação | Procedimento no runbook |

## Lições

- **Intenção não sobrevive ao sexto mês; verificação automática sobrevive.** Lição entra com o mecanismo que a torna
  impossível de repetir, ou não entra.
- **Configuração decorativa é pior que configuração ausente.** Chave de Helm que nenhum template lê, env que o
  schema não declara, tabela de papéis que nenhum middleware consulta: em todos os casos o sistema fica verde e o
  valor não vale.
- **Um ponto de decisão.** Autorização com um caminho só é autorização que se consegue provar.
- **Superusuário não prova nada sobre RLS.** Teste de policy conecta como a aplicação.
- **Reexecutar um runbook tem de convergir o estado**, não confirmar que o recurso tem o nome certo.
- **Testar é executar.** O botão "testar conexão" roda algo na fonte e grava o resultado com data.
- **Sem dado não é zero.** Ausência aparece como traço; zero é um fato.
- **Medir antes de afirmar.** Número sem consulta feita agora é hipótese.
- **Cache quente não é dado em dia.** Falha de fundo tem de aparecer no mesmo selo que a falha na hora da leitura.
- **Mais informação não é mais insight.** Painel bom responde a uma pergunta por aba; o resto fica a um clique, não
  apagado.

## Próximos passos (fila do projeto, novembro de 2026)

- Levar os alertas por métrica a outros painéis e a recortes por unidade de negócio.
- Paridade das seções de área com as visões da plataforma de CRM e analytics da empresa (ver
  `zespot-crm-e-analytics` neste portfólio).
- Painéis de modelo no molde completo: registro e linhagem das versões, histórico do veredito, diário de incidentes e
  desempenho de todos os modelos no contrato comum.
- Ensaiar a recuperação de um painel apagado a partir do backup, para o que passou da janela da lixeira.
- Reduzir o tempo da suíte do frontend no CI.
- Mover a zona DNS-mãe para a conta nova, levando a delegação dos nomes do projeto.

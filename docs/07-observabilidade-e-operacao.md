# 07 — Observabilidade e operação

## Sinais da aplicação

| Sinal | Como |
|---|---|
| Log | pino em JSON, uma linha por requisição (probes excluídos), redação de segredos, `request_id` igual ao gravado na auditoria |
| `/healthz` | Não consulta nada; devolve a **revisão** (SHA da imagem). É a vivacidade do pod e o que o deploy usa para saber que o código novo está no ar, sem `kubectl` |
| `/readyz` | Postgres, Redis e **migrations pendentes** (compara o histórico do banco com os arquivos da imagem). Prontidão do pod |
| Execuções de dataset | Cada execução real grava duração, linhas, truncado, erro e quem disparou; a tela de Datasets responde "este dataset está rodando?" e tem o filtro **Com erro** |
| Selo de frescor | Em cada bloco e por seção do painel; quando a fonte cai, o leitor vê o último resultado bom com a data. O selo também indica quando a **última atualização de fundo falhou**, mesmo com o resultado vindo do cache |
| Worker | Log de início e fim de cada job com duração e resultado; agendamento antigo removido aparece no log |
| RDS | Performance Insights (7 dias), `pg_stat_statements`, log de consulta acima de 1 s exportado para o CloudWatch |

## Alarmes

Todos os alarmes seguem o padrão comum da conta: o tópico SNS do projeto entrega a uma função formatadora que
publica o alerta **como thread num canal de alertas do time no Slack**, com o "resolvido" na mesma thread; o crítico
também vai por e-mail aos responsáveis. Toda mensagem termina com uma frase pronta para pedir a investigação a um
agente de IA, que segue um roteiro documentado. Alarmes têm `AlarmActions` **e** `OKActions`, e a confirmação da
assinatura do SNS faz parte do provisionamento (sem ela, o SNS não entrega).

| Alarme | Nível | Dispara quando | Normal medido | Primeiro passo |
|---|---|---|---|---|
| Disco do RDS baixo | Crítico | < 1 GB livre | — (autoscaling até 200 GB) | Ver se o crescimento automático falhou ou bateu no teto |
| Memória do cache alta | Crítico | > 80% | ~3% | Fila em `noeviction` cheia recusa job: ver se o worker consome e se há job em loop |
| API ou worker sem réplica | Crítico | 0 réplicas disponíveis por 3 min | 2 | Pods, imagem, memória, nó |
| CPU do RDS | Atenção | > 80% por 15 min | ~5% | Performance Insights |
| Memória livre do RDS | Atenção | < 200 MB por 15 min | ~1 GB | Performance Insights; subir a classe se a carga for permanente |
| Conexões no RDS | Atenção | > 180 | até ~22 | Réplicas (HPA) e pool; conexão vazando |
| Latência de escrita no RDS | Atenção | > 300 ms por 15 min | pico de ~200 ms | Escrita em massa, espera de I/O |
| CPU do cache | Atenção | > 80% por 15 min | ~1% | Job em loop, varredura de chaves no código |
| Pods reiniciando | Atenção | > 3 reinícios em 15 min | 0 | Log do contêiner anterior |
| Taxa de 5xx da API | Atenção | > 5% por 15 min | 0 | Logs da API, banco e Redis |
| Certificado vencendo | Atenção | < 14 dias | — | cert-manager renova a partir de 30 dias |

Os alarmes de RDS e Redis são criados por um script do projeto (chamado no fim do provisionamento); os de pod, 5xx
e certificado vêm do agente do CloudWatch no cluster, mantido pela plataforma de dados.

### Revisão quinzenal

A cada 14 dias sai no mesmo canal um resumo em três blocos: alertas do período, segurança (placar do Dependabot) e
custo do projeto. Desde que o nó do pool dedicado passou a levar a tag da aplicação, o custo do projeto sai inteiro do
Cost Explorer, sem rateio por réplica; a medição de novembro de 2026 comparou o uso diário de cada serviço com a
capacidade contratada e registrou as otimizações avaliadas e as que ficaram para depois.

### Sinais de produto no Slack

Além dos alarmes de infraestrutura, a plataforma manda dois sinais de negócio pelo Slack, configurados pela tela e
ligados e rodando em produção:

- **Lembretes de preenchimento**: uma mensagem por pessoa por dia útil, com o que está atrasado, o que vence no dia e
  o que vence em 3 dias.
- **Alertas por métrica**: um aviso num canal do time quando uma métrica do funil piora contra a meta e contra o ano
  anterior, com 7 dias de silêncio por métrica, e o resumo da semana às segundas.

## Backup e retenção

| O quê | Política |
|---|---|
| RDS | Backup automático de 7 dias + plano diário do AWS Backup com 35 dias de retenção |
| Cache e filas (ElastiCache Valkey) | Snapshot de 1 dia (é cache e fila; o worker recria os agendamentos no boot) |
| Lixeira | 30 dias; a limpeza de hora em hora deixa a trilha do que saiu |
| Auditoria | 24 meses por partição mensal; o worker mantém o mês corrente e seis à frente |
| Exportações em S3 | 30 dias |
| Snapshots finais da migração de conta | 90 dias |

## Runbook

O runbook é a fonte única de armadilhas e procedimentos, dividido por arquivo e com numeração estável para as
referências não quebrarem. Um teste garante que o arquivo de regras invioláveis cabe em menos de 300 linhas.

| Parte | Conteúdo |
|---|---|
| Onde estamos e como é montado | Estado por data, o que dependeu de terceiros e quando foi feito, os três processos, o caminho de uma leitura |
| Armadilhas | Autorização, banco, deploy, filas, segredos e "o que não fazer", cada uma com o contexto que a originou |
| Tarefas do dia a dia | Ciclo de um KPI, credenciais, montar painel, catálogo em Git, agente de ajuda, MCP, como acrescentar rota, variável de ambiente e página |
| Quando algo falha | Tabela sintoma → onde olhar; acesso ao cluster; consultar o banco de produção em leitura de dentro do pod |
| Entrega | Quem decide, branch e spec, preflight, PR e auto-merge, acompanhar o deploy, deploy vermelho ou sumido, outros projetos |

Regra de manutenção: mudança grande (feature, integração, migration, infra, deploy, processo) ou aprendizado novo
atualiza o runbook **no mesmo PR**; quando não há impacto, o PR diz isso explicitamente.

### Procedimentos que viraram rotina

- **Deploy vermelho ou sumido.** O estado do deploy se mede pela API de execuções do GitHub para o SHA, não se supõe.
  Revisão velha no `/healthz` por mais de ~10 minutos (o máximo medido) não é lentidão: é o Job de migrations ou o do
  catálogo segurando o rollout.
- **Segredo novo.** Gravar no cofre **antes** de mergear o mapeamento (propriedade ausente faz o operador falhar a
  sincronização do Secret inteiro). Para conferir sem risco, aplicar um ExternalSecret descartável que aponta para
  um Secret próprio com só aquela propriedade: `SecretSynced` prova que ela existe, e nada em produção foi tocado.
- **Atualizar o Secret não reinicia os pods.** As variáveis são lidas no start do processo; com o Deployment
  inalterado, o Argo CD também não reinicia. Conferir **dentro** do pod e fazer rollout restart (com duas réplicas e
  PDB, sem indisponibilidade).
- **Consultar produção.** Só leitura, de dentro do pod, com o papel de leitura.
- **Mergear no repositório de ApplicationSets não cria a Application**: a aplicação no hub do Argo CD é um passo
  separado.
- **Lock do npm recusado sem mudança no repositório.** Quando o runner troca de versão do npm, o lock feito na versão
  anterior pode ser recusado em todas as PRs; o conserto é regerar o lock com a versão do runner e commitá-lo, nunca
  `npm install` no CI.
- **Troca de AMI dos nós.** Antes de cada rotação, conferir a cota de vCPU on-demand da conta (compartilhada por
  todos os projetos) e os NodeClaims do Karpenter.
- **Dataset que lê coluna nova do warehouse** fica em rascunho até a coluna estar em produção e a prévia pelo app
  rodar o SQL do dataset.

## Fila de tarefas

Pendência é **arquivo**, numa pasta por tema (produto, banco, CI/CD, migração, segurança), criado por um script que
também lista e checa a fila no CI. Cada tarefa diz se é executada por uma pessoa ou por um agente de IA, nunca um
nome. Um gate garante uma PR por tarefa. Não existe lista de pendências fora do repositório.

## Rotina de operação

| Rotina | Frequência |
|---|---|
| Reaquecimento de datasets | A cada 2 minutos, com janela diária concentrada para os datasets diários |
| Manutenção de partições da auditoria | De hora em hora |
| Lembretes de preenchimento | De hora em hora, dentro do horário comercial; no máximo uma mensagem por pessoa por dia útil |
| Alertas por métrica e resumo semanal | De hora em hora, dentro do horário comercial; resumo às segundas |
| Limpeza da lixeira | De hora em hora |
| Revisão de alertas, segurança e custo | Quinzenal |
| Alertas de dependência | Contínuo, correção por PR |
| Deploy | A cada merge na `main` |

# 03 — Funcionalidades

Catálogo do que a plataforma faz, por tela, por módulo de backend, por processo de fundo e pela integração com o
Claude. Retrato de novembro de 2026.

## Vocabulário

| Termo na tela | No código | O que é |
|---|---|---|
| Workspace | `workspace` | Pasta de painéis de uma área; unidade de acesso para leitura de painéis |
| Painel | `dashboard` | Página com filtros, abas (até 20) e uma grade de blocos |
| Bloco | `widget` | Card, quadro, tabela, gráfico, título, texto ou imagem, posicionado numa grade de 24 colunas |
| Dataset | `dataset` | Consulta nomeada e versionada sobre uma credencial; o único lugar com SQL |
| KPI | `indicador` | A ficha de um número: o que é, como se calcula, o que fazer quando está ruim, quem responde e de onde vem |
| Credencial | `conexao` | Fonte de dado (Snowflake, Postgres, Google Sheets, `interno`) ou modelo de IA, com segredo cifrado |
| Coleta | `formulario` + `submissoes` | Onde o responsável digita o número de um KPI por competência |

A interface diz **KPI** e o código diz `indicador`: renomear quebraria links já compartilhados, então a diferença
foi documentada em vez de "corrigida".

## Telas

### Uso diário

| Tela | O que faz |
|---|---|
| Login | Entrada pelo Google, restrita ao domínio corporativo e a quem foi cadastrado. Quem passa no Google e não tem cadastro pode **pedir acesso**: o pedido chega ao sino dos administradores, com limite de frequência por pessoa |
| Início | Busca grande, painéis abertos por último, aviso dos preenchimentos em aberto, **"O que mudou"** (as três maiores variações do número principal nos painéis que a pessoa abriu em 30 dias), favoritos em cartões com o número principal de cada painel e a lista de painéis |
| Workspaces | Gaveta no menu com os workspaces por área; a página do workspace lista os painéis visíveis |
| Busca | Ctrl K (Cmd K no Mac) em qualquer tela: acha painel, aba, bloco ou KPI |
| Painel | Barra de filtros fixa, abas, grade de blocos, selo de frescor por bloco e por seção, "Comparar com" (meta, dia, semana, mês ou ano anteriores), anotações datadas, cartão "Sobre" com o que o painel responde, seção **"Ver o detalhe"** com os blocos recolhidos de cada aba, tela cheia, exportação CSV |
| Ficha do KPI ("?") | Definição, cálculo, como agir, responsável, origem e, para KPI digitado, o histórico: período, valor, meta, quem digitou e quando |
| Meus preenchimentos | Os períodos fechados em aberto e atrasados do que a pessoa preenche, com prazo |
| Formulário | Campos de valor e meta, valor anterior ao lado, rascunho, justificativa obrigatória quando a variação passa do limite; só aceita período fechado |
| Aprovações | Fila do que aguarda decisão, com a diferença contra a versão anterior |
| KPIs e Metas | No grupo "Planejamento" do menu: o catálogo de indicadores (a edição é restrita) e a tela de metas, com a meta de cada KPI que a pessoa vê, o dono e o prazo |
| Lixeira | Painéis, blocos, datasets e KPIs excluídos pela tela nos últimos 30 dias, para restaurar com o mesmo id |
| Sino | Notificações: submissão aguardando, registrada, aprovada ou rejeitada; pedido de acesso |
| "?" do topo | Agente de ajuda com IA que responde a partir dos manuais das telas |

No celular, uma navegação de baixo leva ao Início, à coleta e ao resto do menu.

### Editor do painel

- Grade de 24 colunas com arrastar e redimensionar (`react-grid-layout`), multisseleção, cor de fundo e borda por
  lote (depois substituída por tokens únicos de cor no painel inteiro).
- Blocos de dado: **card** (valor e até três linhas de referência: meta com barra, ano anterior e a comparação
  escolhida; etiquetas como MTD e YTD; regra de "menor é melhor"), **quadro** (várias métricas lado a lado contra meta
  e ano anterior, também em forma de funil), **tabela** (até 6 colunas e 12 linhas à vista, o resto em "mostrar mais")
  e **gráficos**: funil, série temporal (com faixa de incerteza, linha do plano tracejada, faixa do normal e pequenos
  múltiplos), barras em sete desenhos (barras, lista, pontos, empilhado, histograma, ponte e dispersão com quadrantes)
  e insight.
- Blocos livres: título, texto e imagem (upload para S3, entregue por rota autenticada).
- Abas: até 20 por painel; criar, renomear, reordenar e mover blocos entre abas.
- Bloco **recolhido**: sai da grade e vai para "Ver o detalhe", no fim da aba; é como um painel fica enxuto sem apagar
  nada.
- Duplicar painel; compartilhar com grupo ou pessoa (pessoa exige prazo).
- O card nasce na altura do conteúdo, e a altura é calculada do mesmo jeito na tela e no MCP.

### Administração

| Tela | O que faz |
|---|---|
| Usuários | Cadastra (pré-autoriza) pessoas, ativa e desativa, promove administrador global e edita os grupos de cada pessoa (salvar os próprios grupos encerra a sessão) |
| Grupos | Grupos de pessoas, a unidade preferida de concessão |
| Acessos | Concede e revoga ações sobre workspace, painel, formulário ou dataset; mostra as **permissões efetivas** de uma pessoa com a origem de cada uma (direta, grupo, herdada, administrador) |
| Workspaces | Cria, edita, exclui (com confirmação pelo nome digitado); **Acessos** lista quem alcança o workspace e libera `ver`, `editar` ou `administrar` a um grupo (permanente) ou a uma pessoa (com prazo) |
| Datasets | Cria (só administrador), edita a consulta com **prévia** antes de salvar, mostra execuções e erros, libera acesso à fonte em "Datasets → Acessos", marca se contém dado pessoal |
| Novo KPI | Pergunta **de onde vem o número**: digitado, Google Sheets, Snowflake, Postgres ou um dataset existente; "Fonte" troca depois |
| Coleta do KPI | Liga a coleta: periodicidade (semanal, mensal, trimestral), prazo, se exige aprovação, quem preenche, quem aprova, **"Começar em"** (nasce no último período fechado e aceita datas para trás) e a chave **"Avisar quem preenche"** (sino e Slack), que nasce desligada para a coleta ficar quieta até virar rotina. Remover o KPI encerra a coleta; restaurá-lo da lixeira a religa |
| Credenciais | Separa fontes de dado de modelos de IA; **testar antes de salvar** executa algo de verdade na fonte; erro por campo; nunca devolve o segredo |
| Agente de ajuda | Escolhe explicitamente qual credencial de IA responde |
| Lembretes no Slack | Escolhe a credencial do bot que envia os lembretes |
| Alertas por métrica no Slack | Escolhe a credencial, o canal e o limiar dos alertas e do resumo semanal |
| Tokens de API | Dois tipos: `mcp`, o token pessoal do administrador para o Claude, e `preencher`, gerado pelo administrador para uma pessoa mandar valores de coleta por uma rotina própria. Criação, tipo, dono, último uso e revogação |
| Auditoria | Consulta paginada por cursor, com filtros por período, ação, pessoa e recurso |

## Módulos do backend

| Módulo | Responsabilidade | Rotas principais (forma) |
|---|---|---|
| `auth` | OIDC com Google, sessão, refresh, logout, perfil com as páginas do menu derivadas no servidor, pedido de acesso de quem não tem cadastro | `GET /auth/login/google`, `GET /auth/callback`, `POST /auth/refresh`, `POST /auth/logout`, `GET /auth/me`, `POST /auth/pedir-acesso` |
| `usuarios` | Cadastro e estado das pessoas | `GET/POST/PATCH` sob `/usuarios` |
| `permissoes` | Concessões, sujeitos, permissões de um recurso e permissões efetivas | `GET /efetivas`, `GET /de-recurso`, `POST`, `DELETE /:id` |
| `workspaces` | CRUD e listagem filtrada | `GET`, `POST`, `PATCH /:id`, `DELETE /:id` |
| `dashboards` | Painel, blocos (troca do conjunto inteiro), dados de um bloco, exportação, duplicação, histórico do digitado, anotações | `POST /widgets/:id/dados`, `POST /widgets/:id/exportar`, `PUT /dashboards/:id/widgets`, `POST /dashboards/:id/duplicar` |
| `datasets` | CRUD, prévia, compilador de parâmetros, executor, selo de frescor, hash do SQL | `POST /:id/previa`, `POST /previa`, `POST /planilha` |
| `indicadores` | Ficha do KPI, origem do número, coleta | `PUT /:id/fonte`, `GET/PUT /:id/coleta` |
| `submissoes` | Pendências, envio, aprovação e rejeição, atrasados | `GET /pendencias`, `GET /meus-atrasados`, `POST /submissoes/:id/aprovar`, `POST /submissoes/:id/rejeitar` |
| `conexoes` | Credenciais cifradas e o teste de cada tipo | `POST /testar`, `POST /:id/testar` |
| `catalogo` | Ler, validar, comparar, formatar, aplicar e exportar o catálogo em Git | `POST /validar`, `POST /sincronizar`, `GET /dashboards/:id/arquivo` |
| `auditoria` | Gravação (comum e "ou falha") e consulta | `GET` com filtros |
| `notificacoes` | Sino e marcação de lidas | `GET`, `POST /lidas` |
| `lembretes` | Regras de horário e de marco (D-3 e D0) e configuração | `GET/PUT /configuracao`, `GET /estado` |
| `anotacoes` | Notas datadas presas a um painel e, opcionalmente, a um KPI | `GET/POST /dashboards/:id/anotacoes`, `PATCH/DELETE /anotacoes/:id` |
| `imagens` | Upload e entrega autenticada das imagens dos painéis | `POST`, `GET /:id` |
| `home` | Favoritos, recentes, página inicial e as manchetes (número principal) dos painéis favoritos ou abertos em 30 dias | `PUT/DELETE /pins/:id`, `POST /recent`, `GET /headlines` |
| `api-tokens` | Token pessoal de dois tipos (`mcp` e `preencher`): só o hash SHA-256 no banco, prefixo para exibição, revogação | `POST`, `POST /:id/revoke` |
| `lixeira` | Foto do objeto excluído, restauração com o mesmo id, limpeza aos 30 dias | `GET`, `POST /:id/restaurar` |
| `metas` | A meta de cada KPI visível, com dono e prazo, filtrada pela mesma regra de acesso | `GET /metas` |
| `alerts` | Regras puras do alerta por métrica, rodada e configuração | `GET/PUT /admin/alertas/configuracao` |
| `ajuda` | Agente de ajuda por SSE | `POST /perguntar` |
| Saúde | `/healthz` (não consulta nada, devolve a revisão da imagem) e `/readyz` (Postgres, Redis e migrations pendentes) | |

## Processos de fundo (worker)

| Fila | Intervalo | O que faz |
|---|---|---|
| Reaquecimento de datasets | 2 min | Reexecuta o **recorte padrão** dos datasets marcados para pré-aquecer quando o cache passa de 80% da validade. O intervalo sai de uma conta: com cache de 15 min e corte aos 12, a janela para agir é de 3 min, e há teste que reprova se os dois números deixarem de concordar. Datasets diários saem juntos numa janela da manhã, 4 em paralelo, não reaquecem antes dela (de madrugada o dado ainda é o de ontem) e ficam no cache até a janela seguinte. O recorte que falhou espera meia hora antes de tentar de novo, em vez de voltar a cada rodada |
| Retenção da auditoria | 1 h | Cria a partição do mês corrente e dos seis seguintes e apaga as que saíram da janela de 24 meses, por funções do dono da tabela |
| Lembretes no Slack | 1 h | **Uma mensagem por pessoa por dia útil**, com tudo o que ela tem: o que está atrasado (aviso diário enquanto o período seguir em aberto), o que vence no dia e o que vence em 3 dias (o semanal fica sem o aviso de 3 dias). Só entre 9h e 18h de São Paulo, só para coletas com "Avisar quem preenche" ligado, sem e-mail. Ligados e rodando em produção |
| Alertas por métrica no Slack | 1 h | Avisa num canal do time quando uma métrica do funil da Aquisição piora contra a meta **e** contra o ano anterior, cada uma além do limiar, só na direção ruim; a mesma métrica fica 7 dias sem novo aviso; dado desatualizado não dispara nada; toda segunda, o resumo da semana. Lê do cache, sem consulta nova ao warehouse no recorte padrão. Ligados e rodando em produção, com o resumo semanal |
| Limpeza da lixeira | 1 h | Apaga de vez o que passou de 30 dias na lixeira, por função do dono com a data do servidor, e deixa a trilha do que saiu |

Concorrência 1 nas filas que mexem em recurso compartilhado e caro (o warehouse e DDL na tabela de auditoria). As
filas que mandam mensagem ao Slack não têm retentativa: o efeito fica fora do banco, então primeiro manda e depois
registra, e a rodada seguinte pega o que faltou.

## Jobs de deploy

| Job | Ordem | O que faz |
|---|---|---|
| Migrations | Hook de peso -10 | `node-pg-migrate` com o papel dono do schema, aceitando migration fora de ordem (carimbo UTC) |
| Catálogo | Hook de peso -5 | Valida o `catalogo/` com Zod, compara com o banco e só escreve o que difere; casa blocos pelo id de produção; nunca altera credencial; falhar aqui **para o rollout**, de propósito |

## Agente de ajuda

- O "?" do topo abre um chat por SSE que **recebe os manuais inteiros no prompt** e responde a partir deles. Não
  consulta banco, não vê número, não executa nada.
- Se o agente responde algo errado, o que se corrige é o manual: toda função nova ou alterada atualiza o manual no
  mesmo commit, e um teste reprova tela do menu sem manual ("tela sem manual é tela que o agente nega existir").
- Provedores: Anthropic (SDK oficial), OpenAI e Google Gemini (HTTP direto). A chave viaja só em cabeçalho, nunca na
  URL. A credencial que responde é configuração explícita, nunca escolhida por regra de desempate.
- A auditoria registra a pergunta como evento, sem o texto da pergunta nem da resposta.

## MCP: o Claude montando painéis

Um servidor MCP empacotado como extensão do Claude (desktop, Cowork e Claude Code) deixa um administrador pedir em
linguagem natural — "monta um painel com a receita do mês e a meta" — e o Claude opera a plataforma com o **token
pessoal** dele. São 33 ferramentas (17 de leitura, 5 que criam e 11 que mudam, nenhuma que apague): listar e ler
workspaces, painéis, datasets, KPIs e pessoas; prévia de SQL; criar e atualizar dataset, KPI, painel e blocos; planejar
e montar um painel; planejar e aplicar mudanças em vários blocos; recolher blocos em "Ver o detalhe"; ligar a coleta de
um KPI e, depois, o aviso a quem preenche; desfazer. Num painel do catálogo, a leitura devolve também a pasta e o
arquivo de cada aba, porque ali a mudança é por pull request, não pela conversa.

Regras que a especificação do MCP impõe e testes verificam:

| Regra | Por quê |
|---|---|
| O MCP só chama rotas da lista do token, e o token só **restringe** (fora da lista: 401) | A extensão nunca faz mais do que a pessoa faria na tela; nenhuma rota de exclusão nem de gestão de usuários está na lista |
| Nada apaga | Excluir painel, bloco, aba, dataset ou KPI é só pela tela |
| SQL só é gravado depois de uma prévia na mesma credencial | As colunas do dataset saem da prévia, com o nome exato que a fonte devolve |
| Painel novo ou mais de 3 blocos de dado passam por um **plano** com o número que cada card vai mostrar, e a montagem só aceita o id do plano aprovado | O Claude cria só o que a pessoa viu |
| Mudança em vários blocos mostra antes e depois e grava só com o ok | Salvar blocos troca o conjunto inteiro; o MCP lê, junta e reenvia todos |
| Bloco não lê coluna que o dataset não tem; coluna em uso não some | Todo card aponta para uma coluna que existe |
| Toda escrita tem desfazer, que recusa se alguém mexeu depois | Conflito explícito em vez de sobrescrever trabalho de outra pessoa |
| Operação que pode passar de 40 s responde `rodando` + id da operação | O cliente corta a chamada em 60 s e a resposta se perderia sem erro |
| A unidade de negócio vem do filtro explícito do SQL ou da pessoa, nunca de chute | Regra de governança do projeto |
| Depois de gravar, o MCP diz o que passa das regras de dataviz nas abas mexidas (card com mais de três linhas, tabela larga, primeira tela sem gráfico); no plano, diz antes do ok | O painel montado pela conversa segue as mesmas regras que o catálogo reprova nos testes; é aviso, e a pessoa decide |
| A versão do MCP anda com o contrato | Um gate da esteira reprova a PR que muda o que o MCP empacota sem subir a versão, e a extensão instalada acompanha o contrato da API |

## Catálogo em Git

| Pasta | Conteúdo |
|---|---|
| `catalogo/dashboards/<workspace>/<painel>/` | Um arquivo por aba mais o arquivo do painel. No retrato de novembro de 2026: 23 painéis em seis workspaces (growth, customer success, B2B, executivo, financeiro e ciência de dados), cerca de 115 abas |
| `catalogo/datasets/<assunto>/` | Cerca de 500 datasets, cada um com o YAML de metadados (chave, unidade de negócio, descrição com a fonte, responsável, credencial, TTL de cache, teto de linhas, pré-aquecer, contém dado pessoal, parâmetros e esquema de saída) e o SQL ao lado |
| `catalogo/workspaces/`, `permissoes/`, `conexoes/` | Workspaces declarados, concessões a **grupos** (marcadas com origem "catálogo") e a credencial `interno` (só configuração; segredo nunca entra no Git). O formato também aceita fichas de KPI |

A sincronização remove concessões de origem "catálogo" que saíram do arquivo, nunca as concedidas pela tela, e não
apaga workspace, credencial nem dataset. Um modo "sombra" compara e loga sem escrever, usado para virar uma seção
da tela para o Git com segurança. Também existe o caminho inverso: exportar um painel montado na tela como arquivo.

Cada painel do catálogo declara o seu **número principal** (a manchete que aparece nos favoritos e em "O que mudou"),
aprovado num arquivo que os testes conferem. Além do catálogo, cada área monta pela tela os próprios painéis de KPIs,
alimentados por coleta manual.

### Fusão de painéis

Em novembro de 2026 os painéis de assunto repetido foram fundidos (por exemplo, CRM com o custo de mensageria, e
tráfego, SEO e saúde do site num painel só de site). Cada fusão é uma migration que move anotações, concessões feitas
na tela, recentes e favoritos para o destino, registra a fusão numa tabela de redirecionamento, audita e apaga o
absorvido, com auto-conferência contra a foto de antes. O endereço antigo, por id ou por slug, abre o painel de
destino na aba que herdou o conteúdo.

## Painéis enxutos

Com o catálogo crescendo, uma revisão de novembro de 2026 passou os painéis um a um com o mesmo método, e as regras
viraram gate do catálogo:

1. Uma pergunta por aba; o nome da aba é a pergunta curta.
2. O título de cada bloco à vista diz a conclusão, não o assunto.
3. A primeira tela responde: ao menos um gráfico, até quatro cards e nenhuma tabela abrindo a aba.
4. No máximo 6 blocos à vista por aba; o resto fica recolhido em "Ver o detalhe". Nada some sem decisão escrita.
5. Bloco que repete outro sai; o que é só método vai para o "?" do bloco.

Uma varredura de legibilidade abriu todas as abas na tela de produção, com uma conferência automática por bloco
(conteúdo cortado, texto sobreposto, cabeçalho com nome de coluna do banco, coluna vazia em todas as linhas), e os
padrões recorrentes viraram ajuste no próprio componente, valendo para todos os painéis.

## Painéis de modelo (ciência de dados)

Desde novembro de 2026 um workspace de ciência de dados reúne um painel por modelo preditivo: previsão de vendas, lead
scoring, marketing mix, churn e renovação, jornada do aluno, uplift, oportunidade de SEO, criativos, preço e o modelo
de correção de redação. Os modelos são treinados em repositórios próprios do time de dados; o Desco Business é a
superfície de leitura e de decisão. O painel de negócio continua mostrando o número do modelo onde a decisão é tomada,
lendo o mesmo dataset.

Todos seguem o mesmo molde de abas, nesta ordem: **Decisão** (o que o modelo recomenda hoje), **Resultado** (previsto
contra realizado, com faixa), as abas do assunto, **Experimentos**, **Impacto e custo**, **Versões** e, sempre por
último, **Saúde do modelo** (um teste reprova o contrário). A saúde do modelo tem até 12 blocos:

| Bloco | O que mostra |
|---|---|
| Veredito | Manter, Observar, Retreinar, Voltar ao anterior ou Sem leitura, com o motivo e a próxima revisão |
| Sinais de hoje contra o limite | Valor, limites de atenção e crítico, ação, até que dia está fechado, se o limite é decidido ou proposto |
| Ficha da versão no ar | Método, janela de treino, quem promoveu e quando, idade, dado novo desde o treino |
| Desempenho vivo contra o do backtest | Com faixa e amostra |
| Calibração ou cobertura | Por faixa |
| Drift das entradas e da saída | PSI por variável, volume, nulos, frescor; a distribuição do score ou da previsão |
| Régua de comparação | Linha de base, desafiante ou versão anterior, e "comparação inválida" quando a régua quebra |
| Esteira e custo | Por etapa |
| Versões, incidentes e insight | Versões lado a lado, diário de incidentes de dado, o que mudou na saúde |

Princípios: o sinal do dia fica separado do sinal tardio (o acerto chega depois); toda taxa tem faixa e, sem faixa,
não ganha cor; a régua de comparação tem saúde própria; nenhum dado pessoal na tela (erros agregados por perfil); o
painel não calcula, toda métrica nasce num mart pequeno do warehouse; toda métrica tem uma explicação curta ao lado do
nome. O veredito e os sinais vêm de um contrato comum de metadados de modelos no warehouse (registro de versões,
sinais diários, veredito diário e diário de incidentes).

No mesmo período entrou o painel de **SEO e GEO**, que junta a busca orgânica à presença da marca nas respostas de
assistentes de IA, medida por um rastreio próprio no warehouse: um conjunto fixo de perguntas semanais a quatro
assistentes.

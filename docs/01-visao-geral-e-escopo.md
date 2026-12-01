# 01 — Visão geral e escopo

## Contexto

Numa edtech com várias unidades de negócio, os indicadores de gestão viviam espalhados: parte em painéis de BI,
parte em planilhas paralelas mantidas por cada área. Três sintomas se repetiam:

- **Número sem dono.** Ninguém respondia formalmente por um valor digitado numa planilha, e a correção feita
  depois da reunião de resultados apagava o valor anterior sem deixar rastro.
- **Número sem data.** Um card mostrava um valor sem dizer de quando era. Quando um pipeline quebrava, a reunião
  discutia um número velho sem saber.
- **Definições concorrentes.** A mesma métrica tinha definições diferentes em áreas diferentes.

O Desco Business nasceu para ser **o lugar onde a empresa consulta os próprios indicadores e, no mesmo lugar,
mantém os números que ainda não têm pipeline confiável**. Não é ferramenta de exploração: quem investiga uma
hipótese continua no warehouse. É ferramenta de consulta e de responsabilização — cada número exibido tem origem
declarada e um responsável.

> Princípio de produto registrado no escopo: consultar o indicador e responder por ele acontecem no mesmo lugar,
> com o mesmo login e a mesma régua de permissão. Toda dúvida de arquitetura ou de interface se resolve
> perguntando se a decisão mantém as duas coisas juntas ou as separa.

## Público

| Perfil | O que faz na plataforma | Frequência |
|---|---|---|
| Executivo e gestor | Abre os painéis da área, filtra por período, compara com meta e ano anterior, exporta uma tabela | Diária ou semanal |
| Responsável por KPI | Além de consultar, preenche os números da área na competência e responde às pendências | Semanal ou mensal |
| Aprovador | Aprova ou rejeita envios de KPIs marcados como críticos | Por competência |
| Engenharia de analytics | Escreve datasets, monta painéis (pela tela ou pelo catálogo em Git), cadastra KPIs | Contínua |
| Administrador | Cadastra pessoas e grupos, concede acesso, trava competências, lê a auditoria | Eventual |

## Objetivos

1. Um painel de indicadores por área, alimentado ao mesmo tempo pelo warehouse e por dado digitado, sem que o
   leitor precise saber a diferença.
2. Todo número com data e origem visíveis, e o último resultado bom exibido (marcado) quando a fonte falha.
3. Dado digitado com autoria, versão, justificativa de variação e aprovação — nunca sobrescrito.
4. Controle de acesso por grupo, negado por padrão, verificado no servidor e de novo no banco.
5. Operação barata e previsível: infraestrutura dedicada pequena, cache obrigatório na frente do warehouse.

## Escopo do MVP (setembro de 2026)

O escopo foi escrito antes da primeira linha de código, com dois cortes deliberados que tornam o projeto viável
em semanas e não em anos: **sem gráficos** (cards e tabelas cobrem a maior parte do consumo real de KPI) e **sem
self-service** (quem monta painel é o time de dados).

**Dentro do MVP:** login com Google; workspaces e painéis; cards e tabelas com filtros de página; conexões com
Snowflake e Postgres; datasets versionados em YAML; cache em Redis com selo de frescor; catálogo de indicadores;
formulários com validação, versionamento, rascunho, aprovação e travamento de competência; permissões por grupo
com matriz de ações; auditoria completa (inclusive leitura); painel administrativo.

**Fora do MVP (tratado como contrato):** gráficos; editor visual de painel; drill-through; Google Sheets como fonte;
alertas e relatórios agendados; exportação em PDF; restrição por linha baseada em atributo do usuário; app móvel;
incorporação em outros sistemas; integração com Slack; devolução do dado manual ao warehouse.

**Critérios de conclusão do MVP:**

- um painel de KPIs em produção com pelo menos um card alimentado por dado digitado;
- uma área preenchendo seu indicador mensal sem planilha paralela;
- um usuário sem acesso a um workspace recebe 404 ao pedir o identificador direto de um painel dele, coberto por
  teste automatizado;
- o relatório de permissões efetivas confere com o que os donos das áreas esperam.

### O que o produto ganhou depois do MVP

Com a plataforma em produção, o escopo cresceu a partir do uso real. Essa evolução foi conduzida por José Gomes com o
time (outro engenheiro do time e sessões de agentes de IA), sobre a base que o Bruno idealizou e construiu:

| Fase | Entrou |
|---|---|
| Fim de setembro de 2026 | Montagem de painel pela tela (grade arrastável e redimensionável), blocos de texto e imagem, Google Sheets como fonte, KPIs com origem escolhida na criação, histórico de quem digitou, agente de ajuda com IA |
| Outubro de 2026 | Unidade de negócio explícita em todo objeto, anotações datadas no painel, lembretes de preenchimento no Slack, token pessoal de API e servidor MCP para o Claude montar painéis |
| Fim de outubro e início de novembro de 2026 | Abas no painel, blocos de gráfico (funil, série, barras, insight), comparação com meta e ano anterior, catálogo em Git como fonte das seções de área, seis painéis de área publicados, regras de dataviz |
| Meados de novembro de 2026 | Um workspace por área (growth, customer success, B2B, executivo, financeiro), número principal de cada painel, favoritos, busca global, lixeira de 30 dias, tela de metas, pedido de acesso no login, alertas por métrica e resumo semanal no Slack, fusão de painéis de assunto repetido (com redirecionamento dos endereços antigos), até 20 abas por painel |
| Fim de novembro de 2026 | Workspace de ciência de dados com um painel por modelo preditivo e a aba de saúde do modelo; painéis de financeiro e de SEO e GEO; edição por área; token de preencher para mandar valores pela API; coleta que começa no último período fechado; lembretes, alertas por métrica e resumo semanal no Slack ligados e rodando em produção; "painéis enxutos" (no máximo 6 blocos à vista por aba) |

Gráficos, que estavam fora do MVP, entraram no fim de outubro de 2026 por decisão explícita do time, registrada
em especificação própria — o caminho que o escopo original exigia para mexer na lista de fora. Alertas agendados
no Slack, também fora do MVP, entraram em novembro de 2026 pelo mesmo caminho.

No retrato de novembro de 2026 o catálogo em Git tem 23 painéis em seis workspaces e cerca de 500 datasets; além
deles, cada área monta pela tela os próprios painéis de KPIs alimentados por coleta manual.

## Requisitos não funcionais

| Requisito | Como é atendido |
|---|---|
| Confidencialidade | Negação por padrão, um ponto de decisão de acesso, RLS com `FORCE` como segunda linha, 404 para o que não se vê |
| Rastreabilidade | Auditoria de escrita e de leitura (visualização, consulta de bloco, exportação, negação), particionada por mês e retida por 24 meses |
| Disponibilidade | API com no mínimo 2 réplicas e PDB; último resultado bom quando a fonte cai; RDS Single-AZ dimensionado pelo uso medido, com backup automático de 7 dias e AWS Backup de 35 dias |
| Custo de warehouse | Cache com TTL por dataset, reaquecimento agendado só do recorte padrão, warehouse pequeno com suspensão automática |
| Segurança de consulta | SQL só no dataset, parâmetros declarados e ligados pelo driver, sessão de leitura nas fontes |
| Operabilidade | Deploy contínuo por GitOps, `/healthz` com a revisão no ar, `/readyz` que reprova migration pendente, alarmes por gravidade |

## Riscos identificados no escopo

| Risco | Mitigação prevista |
|---|---|
| Vazamento de dado por falha de autorização | Ponto único de decisão, RLS redundante, teste que varre a matriz de permissões e as rotas |
| Adesão dos gestores cair depois do segundo mês | Página de pendências, lembretes, prazo visível |
| Custo do warehouse acima do previsto | Warehouse dedicado pequeno, cache obrigatório, datasets sobre marts agregados |
| SQL injection por filtro | Parâmetros declarados e ligados, lista branca para ordenação, varredura no CI |
| Projeto virar um clone de ferramenta de BI | Lista de fora do escopo tratada como contrato |
| Concentração de conhecimento | Catálogo em Git com revisão, runbook e manuais no repositório |
| Painel com informação demais, em que o insight não salta (risco que apareceu com o uso, em novembro de 2026) | Regras de dataviz como gate do catálogo: a primeira tela responde à pergunta da aba, no máximo 6 blocos à vista, o resto recolhido em "Ver o detalhe" |

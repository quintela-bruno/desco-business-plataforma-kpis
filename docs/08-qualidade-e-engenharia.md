# 08 — Qualidade e engenharia

## Garantias como teste, não como intenção

A regra que mais se pagou no projeto veio do plano de arquitetura: **cada lição do projeto irmão ganha um mecanismo
que falha o build, o teste ou o deploy quando alguém a contraria**. Item sem mecanismo implementado não fechava a fase
em que estava previsto. As varreduras cobrem SQL interpolado, rota sem guard, cor fora dos tokens, env que ninguém lê,
chave de values sem efeito e item de menu sem tela, e cada uma é validada ao contrário: introduzir o defeito e ver o
teste falhar.

| Garantia | O que impede |
|---|---|
| Toda rota com `:id` tem guard | Rota nova nascer aberta; exceção só com motivo escrito |
| Nenhum SQL interpola entrada | Concatenação de SQL, o vetor número um em BI caseiro |
| Tabela com RLS só é lida com identidade | Leitura sem a identidade que a policy exige |
| A rota responde depois do COMMIT | 200 de um dado que ainda não está (ou nunca estará) no banco |
| Values do Kubernetes batem com o código | Env que ninguém lê, PDB impossível, vivacidade matando o pod |
| Nenhuma chave de values é morta | Chave que nenhum template lê |
| PDB não casa com pod de Job | Drain de nó bloqueado pelo PDB |
| Intervalo do worker concorda com o cache | Cache vencendo entre duas rodadas |
| A implicação de ações é igual em TypeScript e SQL | Aprovador sem visibilidade da própria fila |
| Condição de página derivada do catálogo de acesso | Página sumindo do menu para todos |
| O menu não deduz permissão | Um segundo lugar decidindo acesso |
| Conexão não vaza segredo | Coluna sensível nova saindo na resposta |
| A resposta obedece ao contrato compartilhado | O schema virar só documentação |
| Toda tela do menu tem manual | Tela que o agente de ajuda nega existir |
| Toda tabela e view está documentada | Tabela que ninguém sabe o que guarda seis meses depois |
| Nenhuma cor escrita à mão | Proliferação de cinzas; cor só dos tokens |
| Versão do Node igual no `.nvmrc`, Dockerfile, workflows e `engines` | Suíte verde que não diz nada sobre o que roda no pod |
| Lista do token pessoal sem rota proibida, e toda rota dela existe | Porta aberta para o MCP, ou rota que o MCP chama e o token recusa |
| O MCP só fala com a API pela tabela de chamadas | `fetch` escrito à mão por fora da lista |
| Nada aponta para recurso do projeto irmão | Acoplamento acidental de infraestrutura |
| O caminho de deploy cita só a conta AWS atual | Resíduo da conta antiga depois da migração |
| A primeira tela de cada aba do catálogo responde: um gráfico ao menos, até quatro cards, nenhuma tabela no topo | Aba que abre por uma tabela ou por uma parede de números |
| No máximo 6 blocos à vista por aba, card com até três linhas de referência, tabela com até 6 colunas e 12 linhas | Painel com informação demais, em que o insight não salta |
| Todo painel do catálogo declara um número principal aprovado | Favorito e "O que mudou" sem manchete |
| A última aba de todo painel de modelo é a saúde do modelo | Modelo em produção sem veredito à vista |
| A versão do MCP sobe quando muda o que ele empacota | Extensão fora de sincronia com o contrato da API |

## Duas categorias de teste

**Teste unitário** cobre regra pura: matemática de competência, compilação de parâmetro, formatação de número,
cálculo de partição, regras de variação e de pendência com datas fixas. Vitest em todos os pacotes.

**Verificação ao vivo** cobre o que só existe na costura entre peças reais, e roda no CI contra Postgres 17 e
Redis 7 de verdade:

| Suíte | O que prova |
|---|---|
| RLS | As policies, conectando com os papéis reais (nunca superusuário, que ignora RLS mesmo com FORCE) |
| Caminho de leitura | Guard, herança de permissão, compilador, pool da fonte, cache, selo de frescor e auditoria juntos, com a API em processo |
| Workers | O DDL de particionamento é aceito pelo Postgres e o `DROP` acerta a partição certa, conectando como a aplicação |
| Bootstrap | Acesso e primeiro administrador |
| Token pessoal | Hash, privilégios, trilha e revogação |
| MCP | O servidor do pacote contra a API real, pelo protocolo: KPIs, plano, abas e operações em lote |
| Coleta | A coleta que começa no último período fechado, o período em curso recusado e a chave de aviso calando e devolvendo o sino e o lembrete, conectando como a aplicação |

Comportamento de RLS se prova contra banco real, não contra dublês: por isso essas verificações rodam ao vivo.

Em números (retrato de novembro de 2026): cerca de 635 arquivos de teste (cerca de 335 no backend, 170 no
frontend, 110 nos pacotes de contratos e MCP e 21 nos scripts de CI em Python).

## O CI

| Job | O que faz |
|---|---|
| `validate` | `npm ci`, recusa `.env` versionado, typecheck, lint e testes de contratos e backend |
| `frontend` | Typecheck, lint, testes e build (o único passo que pega quebra de empacotamento); teto de 20 minutos |
| `mcp` | Typecheck, lint, testes, build com esbuild para Node 18, validação e empacotamento do `.mcpb`, e uma fumaça que sobe o servidor, lista as ferramentas, chama `whoami` numa API local e confere que o token não vaza |
| `imagem` | `helm lint` e `helm template` dos dois charts com os values reais de produção, e o build da imagem |
| `workflows` | `actionlint`, testes dos gates, fila de tarefas, migration imutável e lint de migrations novas |
| `banco` | Replay das migrations do zero e incremental (base + PR), comparação dos dois bancos, prova de migration fora de ordem, as verificações ao vivo e o catálogo aplicado duas vezes numa cópia (a segunda não pode escrever) |
| `veredito` | Roda sempre e só passa com os seis anteriores verdes; é o check exigido pelo ruleset |

`npm ci`, nunca `npm install`: o PR valida exatamente a árvore de dependências que o deploy monta.

## Desenvolvimento orientado a especificação

O projeto tem uma **constituição** versionada que define o método; cada artigo cita o contexto que o motivou.
Emenda exige PR própria e versão nova.

| Artigo | Regra |
|---|---|
| Test-first | Nenhuma implementação sem um teste que falhou antes dela, com a saída do vermelho colada na PR |
| `main` é produção | O único caminho é o CI verde; o estado do deploy se mede |
| O teste tem dono e o gate não passa vazio | Teste fora do `include` do runner não existe; gate que não resolve a base sai com erro explicado, nunca verde |
| Mock não prova SQL, superusuário não prova RLS | SQL se prova num Postgres real com auto-conferência dentro da migration |
| Migration mergeada é imutável | `RENAME` e `DROP` só por expand/contract; estado de produção semeado no replay |
| Medir antes de afirmar | Número sem consulta feita agora vai escrito como "não medido" |
| Unidade de negócio explícita | Coluna obrigatória, lista fechada, nunca deduzida |

### Régua de risco

| Nível | Quando | O que exige |
|---|---|---|
| L1 | Conteúdo, manual, documentação | Spec de uma página |
| L2 | Código em superfície existente, workflows, scripts de CI | `spec.md` + `tasks.md`, teste que reprova na `main`, typecheck, lint, testes e build |
| L3 | Superfície nova, worker novo, migration em objeto vivo, autorização, RLS, credencial, rota com tráfego | L2 + contratos, análise de consistência e **teste de mutação** (até 12 mutantes, uma rodada; mutante sobrevivente é achado) |

### Gates da esteira SDD

| Gate | O que cobra |
|---|---|
| Spec do diff | Diff na superfície vigiada aponta uma spec com `spec.md` e `tasks.md` |
| Teste obrigatório | Diff vigiado traz teste novo ou alterado, ou declara `SEM-TESTE:` com motivo |
| Vermelho antes | Monta a base num worktree, copia só os testes da PR e exige que falhem lá, com um teste de controle que tem de passar |
| Régua L3 | PR L3 traz o relatório de mutantes, sem nenhum vivo na última rodada |
| Catraca de rigor | Lint e TypeScript nunca afrouxam: supressões só encolhem, `--max-warnings 0`, flags de rigor do `tsconfig` mantidas |
| Delta da spec viva | A spec de cada capacidade é derivada (base consolidada + deltas arquivados no formato do OpenSpec); a PR leva só o delta, arquivado nela mesma |
| PR concorrente | Duas PRs não fecham a mesma tarefa |
| Versão do MCP | Diff no que o MCP empacota sobe a versão do pacote, ou declara `MCP-SEM-VERSAO:` com motivo |

Um script de *preflight* roda todos os gates na máquina antes do push e lista todos os vermelhos de uma vez. No
retrato de novembro de 2026 havia cerca de 590 especificações de mudança arquivadas e 19 capacidades com spec
viva.

## Migrations

- SQL puro com `node-pg-migrate`, cada uma com auto-conferência (`DO … RAISE EXCEPTION`) e âncora fixa, nunca
  `now()`.
- Nome com **carimbo UTC de 17 dígitos** em vez de número sequencial: o sequencial fazia toda PR paralela renumerar.
  Migrations podem ser aplicadas fora de ordem, e a fila de merge prova que a ordem do carimbo (banco novo) e a
  ordem do merge (produção) produzem o mesmo banco, comparando uma impressão de esquema e linhas.
- Migration que confere estado que só produção tem traz a semente desse estado para o replay.
- Desde que o catálogo em Git passou a ser a fonte das seções de área, migration nova não mexe no que o catálogo
  gerencia (seria desfeita pelo Job seguinte), e o lint reprova.

## Convenções

- TypeScript estrito nos três pacotes; ESLint com regras que proíbem agendar fila fora do módulo de filas, importar
  entre backend e frontend por fora dos contratos e usar a marca de administrador no cliente.
- Contratos Zod compartilhados por backend, frontend e MCP.
- Código e identificadores novos em inglês; o legado do domínio fica em português; PR, commit, spec e manual em
  português do Brasil.
- Pre-commit com Husky: typecheck e testes só dos arquivos alterados, por workspace.
- Regras de mesmo commit: função nova atualiza o manual da tela; mudança de banco atualiza a documentação do
  pipeline.
- Erro diz o que fazer: mensagens de validação em português, com campo e motivo.
- Exceção sem motivo é proibida em qualquer allowlist.
- Regras de dataviz R1 a R15 para todo bloco novo: todo número tem referência (meta e ano anterior), cor só com
  significado e vinda dos tokens, ordem lógica do funil, rótulo inteiro sem depender de hover, nada de bastidor na
  tela; card com até três linhas de referência, tabela com até 6 colunas e 12 linhas à vista, a primeira tela responde
  à pergunta da aba e no máximo 6 blocos ficam à vista. As regras de forma moram no pacote de contratos, e o MCP avisa
  quando um painel montado pela conversa passa delas.

## Desenvolvimento assistido por IA

O repositório é preparado para trabalho com agentes de IA (Claude Code): arquivo de regras invioláveis curto,
runbook como fonte única, constituição, specs no formato do speckit e do OpenSpec, fila de tarefas que distingue
o que é executado por pessoa e por agente, e testes de mutação rodados em subagente. A fundação foi escrita a partir
dos documentos de escopo e de plano, que serviram de especificação para a execução. Na evolução de novembro de 2026,
boa parte das mudanças saiu de sessões de agentes de IA (Claude Code e Cowork) conduzidas pelo time, com a decisão de
produto registrada na spec e a mesma esteira de gates para todo mundo, com uma PR por tarefa da fila.

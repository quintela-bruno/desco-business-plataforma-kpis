# 06 — Segurança e privacidade

O escopo do produto registrou, antes de qualquer código, que **controle de acesso é a única parte em que um erro
vira incidente de verdade** (um número financeiro aparecendo para a área errada) e que autorização enxertada num
sistema pronto nunca fica boa. Por isso a fundação foi gasta quase toda nesta camada.

## Autenticação

| Item | Como funciona |
|---|---|
| Credencial | Google OIDC com PKCE, `state` e `nonce` (guardados no Redis por 10 minutos e consumidos uma vez). Exige `email_verified` e domínio corporativo na allowlist |
| Cadastro prévio | Passar no Google não dá acesso: a pessoa precisa estar cadastrada e ativa. Quem não está recebe `nao_autorizado` e **nada é gravado**. A regra é garantida por um teste que roda em todo CI |
| Primeiro administrador | Um e-mail de bootstrap lido do cofre, válido só enquanto não existe nenhum administrador. Nenhuma senha semeada em migration |
| Sessão | JWT HS256: acesso de 15 minutos e refresh de 7 dias. O TTL exige unidade explícita (`15m`) e o boot recusa valor numérico abaixo do piso — `60` seria lido como 60 segundos |
| Revogação | Versão do token guardada no banco e conferida **a cada requisição**, junto com `ativo`: logout, desativação e promoção valem no próximo request, não no próximo login |
| Login local | Existe só atrás de uma flag desligada em produção, para o ambiente de desenvolvimento |
| Token pessoal | Prefixo próprio, só o SHA-256 no banco, último uso, revogação auditada. Só **restringe**: fora de uma lista fechada de rotas (definida no pacote de contratos) responde 401. Tem **tipo**, e cada tipo tem a sua lista: `mcp` (do administrador global, para o Claude, com vencimento) e `preencher` (gerado pelo administrador para uma pessoa; só lê as pendências dela e manda valores de coleta). O `preencher` **nunca herda o administrador global**: sem isso, o `pode()` diria sim a qualquer formulário para o token de um administrador. O tipo só escolhe a lista; quem decide dentro dela continua sendo o `pode()` |
| Pedido de acesso | Quem passa no Google e não tem cadastro pode pedir acesso. O nome e o e-mail que o Google acabou de confirmar ficam guardados por poucos minutos no Redis, sob o hash de um valor aleatório entregue num cookie `httpOnly` restrito à rota do pedido; o pedido chega ao sino dos administradores, com limite de frequência. Nada é cadastrado: liberar continua sendo um ato do administrador |
| Limite de requisições | Por **sessão** (hash do token), não por IP: atrás do ingress, o app vê o IP do pod do ingress, e um limite por IP vira um limite compartilhado pela plataforma inteira. Balde separado para autenticação |

## Autorização

### Um ponto de decisão

Toda decisão de acesso passa por uma função, `pode(usuario, ação, tipo_de_recurso, id)`. Não existe segundo
caminho, papel decorativo nem atalho de concessão por página: mecanismos paralelos de permissão são a forma mais
comum de uma conta enxergar ou alterar mais do que devia, e o desenho os elimina desde a primeira migration.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TD
    R["Requisição com :id"] --> A{"autenticado?"}
    A -- "não" --> E401["401"]
    A -- "sim" --> T{"token pessoal?"}
    T -- "sim, rota fora da lista" --> E401
    T -- "não ou rota na lista" --> G["exige(ação, tipo)<br/>decide pelo id da URL,<br/>ANTES de carregar o objeto"]
    G --> P{"pode()"}
    P -- "consulta falhou" --> E503["503 (fail-closed)"]
    P -- "não" --> AUD["auditoria: acesso.negado"] --> E404["404 (igual a 'não existe')"]
    P -- "sim" --> H["handler carrega o objeto<br/>dentro de transação 'como usuário'"]
    H --> RLS{"policy de RLS"}
    RLS -- "nega" --> Z["zero linhas"]
    RLS -- "permite" --> OK["resposta"]

    class R canal
    class A,T,G,P,RLS seg
    class H,OK app
    class AUD obs
    class E401,E503,E404,Z ext
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
```

| Regra | Motivo |
|---|---|
| **Negação por padrão** | Ausência de concessão é negação; não há recurso "público". Só o administrador global escapa |
| **Fail-closed** | Se a consulta de permissão falha, 503. Nunca `true`, nunca `false` silencioso (que viraria um 404 enganoso): sem resposta do banco não há decisão de acesso, e a plataforma prefere dizer "indisponível" a arriscar acesso indevido |
| **404, nunca 403** | O guard decide antes de carregar o objeto, então "não existe" e "você não vê" dão a mesma resposta e o mesmo corpo. 403 seria um oráculo de existência |
| **Listagem é filtrada, nunca bloqueada** | Tela transversal responde 200 com lista vazia; bloquear o endpoint quebraria quem usa outra tela que o consome. "Todos" e "lista vazia" são estados opostos, tratados como tal |
| **Grupo, não pessoa** | Concessão a pessoa exige prazo (check constraint), exceto `preencher` e `aprovar`, que são atribuição de tarefa |
| **Ninguém concede o que não tem** | Conceder exige `administrar` no recurso ou ser administrador global |
| **Qualquer ação implica `ver` no mesmo recurso** | A fila de aprovação roda sob RLS e a policy pede `ver`; com a implicação, quem aprova sempre enxerga a própria fila. Ela existe em TypeScript e em SQL, e um teste reprova divergência |
| **Dois eixos** | Workspace → painel (organiza e mostra) e dataset → KPI (de onde vem o número). Liberar uma fonte não libera a pasta de painéis de outra área |
| **Responsável do dataset é coluna** | O dono não pode perder o próprio dataset quando um prazo de concessão vence |
| **Criar dataset é de administrador** | Escrever SQL novo é ler tudo o que a credencial alcança, e credencial não tem permissão por pessoa |
| **O frontend não decide nada** | O menu vem derivado do servidor; uma regra de lint recusa a marca de administrador no cliente |

### Matriz de ações

| Recurso | ver | editar | preencher | aprovar | administrar |
|---|---|---|---|---|---|
| Workspace | Entra e lista painéis | Cria painéis | — | — | Concede acesso |
| Painel | Abre e filtra (herda do workspace) | Altera blocos | — | — | Concede acesso |
| Formulário | Vê histórico | Muda campos | Envia valores | Aprova ou rejeita | Trava competência |
| Dataset | Usa a fonte nos próprios painéis | Muda a consulta e as fichas | — | — | Concede acesso e exclui |

Herança: a concessão no workspace vale para os painéis dele; uma concessão direta no painel **amplia, nunca
restringe**.

### Permissões efetivas

Um endpoint de administração responde "o que esta pessoa enxerga", com a **origem** de cada permissão (direta, por
grupo, herdada do workspace, administrador global). É construído sobre a mesma função que o `pode()` consulta — não
há duas implementações. O escopo o tratou como inegociável: é a pergunta que o jurídico faz.

## Row Level Security como segunda linha

- Três papéis no banco: **dono** (só o Job de migrations), **aplicação** (`NOBYPASSRLS`, não é dono de nada, limite
  de conexões) e **leitura** (só a view canônica do dado digitado, transação somente leitura, limite de conexões).
- `submissoes` e `competencias_travadas` têm RLS com **FORCE**: até o dono obedece.
- Toda requisição autenticada roda numa transação que define `app.user_id`; as policies chamam uma função
  `SECURITY DEFINER` com a mesma regra do `pode()`, com `search_path` fixo e `EXECUTE` revogado de `PUBLIC`.
- A view canônica usa `security_invoker`, herdando as policies; uma segunda view expõe só id e nome das pessoas, para
  o papel de leitura nunca alcançar e-mails.
- O worker roda "como sistema", com um usuário técnico que aparece na auditoria como tal.
- DDL que a aplicação precisa (partições da auditoria) é feita por funções do dono, que validam nome, faixa e o piso
  de 24 meses e usam a data do servidor.
- A **lixeira** tem RLS com ENABLE e sem FORCE: a função de limpeza do dono enxerga tudo, e a aplicação obedece. Gravar
  só em nome próprio; restaurar pede a mesma permissão de recriar (painel: `editar` no workspace; bloco: `editar` no
  painel e `ver` na fonte que ele lê; dataset e KPI: `administrar`), para a lixeira não virar porta dos fundos. A
  restauração tira a linha primeiro (`DELETE … RETURNING` sob o RLS), então duas restaurações simultâneas não duplicam.
- Fato que depende de tabela com FORCE e tem de dar o mesmo para todo mundo (o "atrasado" de um KPI) é lido com a
  identidade do **responsável pelo KPI**, nem com a de quem pede nem com a do usuário técnico, que não é administrador
  e leria zero linhas. Se o responsável não vê o formulário, o fato é "não sei", nunca "atrasado".

Regras que viraram teste:

- **Superusuário ignora RLS, inclusive com FORCE.** Por isso a suíte de RLS conecta com os papéis reais, nunca como
  superusuário.
- **Leitura de tabela com RLS fora da transação "como usuário" volta vazia, sem erro** (é como o Postgres aplica a
  policy sem identidade). Um teste varre o código e reprova consulta crua sobre tabela com policy.

## Consulta segura

- O pedido de dados de um bloco aceita **só valores de filtro**: não há campo para SQL, coluna ou ordenação livre.
- O dataset declara seus parâmetros (nome, tipo, obrigatório, enum, padrão simbólico). Parâmetro desconhecido é 400;
  tipo inválido é rejeitado.
- O compilador transforma `:nome` em ligação do driver (`$1…` no Postgres, `?` no Snowflake) e nunca interpola
  texto — nem nome de coluna, nem ordenação, nem `LIMIT`.
- Uma varredura no CI inspeciona os argumentos das funções de consulta e recusa interpolação fora de uma lista curta
  e justificada. Como toda varredura do projeto, ela é validada ao contrário: introduzir o defeito e ver o teste
  falhar.
- DDL montado no código usa construtores que **lançam** se o identificador ou a data não tiverem a forma exata.

## Segredos

| Segredo | Onde vive |
|---|---|
| Senhas dos papéis do banco, token do Redis, segredo do JWT, chave de cifragem | Gerados no SSM, copiados para o Vault, entregues ao pod por External Secrets |
| Credenciais de **fontes** (chave privada do Snowflake, senha de Postgres, conta de serviço) e chaves de LLM e do Slack | Cifradas no próprio banco com **AES-256-GCM**: chave mestra de 32 bytes fora do banco, IV por registro, tag de autenticação e o id da credencial como dado associado (o segredo não decifra em outra linha) |
| Senha master do RDS | Gerenciada pelo Secrets Manager, nunca em linha de comando |
| Credenciais da AWS para o CI e os pods | Não existem: OIDC do GitHub e IRSA |

Regras: a chave de cifragem é obrigatória fora de desenvolvimento (o boot aborta sem ela, para a ausência aparecer na
partida e não na primeira leitura de um segredo); a API nunca devolve segredo, nem mascarado, nem para administrador; um teste
reprova coluna sensível nova saindo na resposta; o logger redige chave privada, senha, conta de serviço, tokens e
cabeçalho de autorização; segredo nunca entra no catálogo em YAML (o histórico do Git não se apaga, e há teste);
`.env` versionado reprova o CI.

## Rede e borda

- Banco e Redis em sub-redes privadas, sem acesso público, com security groups aceitando só o CIDR do cluster.
- TLS em todo salto: CloudFront (TLS 1.2, HSTS), ingress com certificado do cert-manager, RDS com TLS obrigatório,
  Redis com TLS em trânsito e AUTH.
- Helmet/CSP e CORS restrito à origem da SPA; `trustProxy` configurado por faixa de rede, não por contagem de saltos,
  o que mantém o comportamento estável entre versões do Fastify.
- Chave de API de provedor de IA viaja só em cabeçalho, nunca em URL (que entra em log de proxy).
- Imagem com usuário não root; ECR privado; repositório de imagens e buckets exclusivos.

## Auditoria

- Eventos de **escrita e de leitura**: visualizar painel, consultar bloco, exportar tabela, negar acesso, conceder e
  revogar, alterar configuração, aprovar e rejeitar, remover dataset ou painel.
- Duas formas de gravar: comum (nunca derruba a operação) e "ou falha" (derruba), usada em concessão de acesso,
  promoção de administrador e destravamento de competência.
- Colunas: quem (id e e-mail), ação, recurso, resultado (permitido ou negado), detalhe, IP, user agent, id da
  requisição (o mesmo do log, para cruzar os dois).
- Particionada por mês, retenção de 24 meses, apagada por `DROP` de partição. Uma partição de escape nunca é
  apagada automaticamente; linha nela é sinal de que o worker parou.
- Negação é evento de primeira classe: uma sequência de negações é o primeiro sinal de conta comprometida ou de
  concessão faltando.

## LGPD

- Classificação de dado pessoal por dataset (decisão explícita na criação) e por tabela (no registro do pipeline).
- Painéis de área leem marts agregados; o próprio texto de descrição de cada dataset declara se há dado pessoal.
- A plataforma não copia dado de negócio da fonte; o que guarda de próprio é configuração, dado digitado e trilha.
- O agente de ajuda não vê dado nenhum (só os manuais) e a auditoria dele não guarda o texto da conversa.
- O MCP pergunta sobre dado pessoal quando alguma coluna pode identificar alguém.
- Os painéis de modelo mostram acerto e erro agregados por perfil, nunca lista nominal.
- Objeto excluído fica na lixeira por 30 dias e depois é apagado de vez, com trilha.

## Ameaças tratadas

| Ameaça | Controle |
|---|---|
| Rota nova nascer aberta | Teste de cobertura varre os arquivos de rotas (sem comentários) e exige guard em toda rota com `:id`; exceção só com motivo escrito, e motivo vazio reprova |
| Oráculo de existência | 404 único, guard antes do carregamento |
| SQL injection por filtro | Parâmetros declarados e ligados, varredura no CI |
| Escalada lateral por papel ou página | Um ponto de decisão, sem `requireRole` |
| Vazamento por bug de rota | RLS com FORCE e papéis sem privilégio |
| Sessão de pessoa desligada | Google recusa o próximo login; acesso de 15 min; `ativo` checado por requisição |
| Credencial de fonte vazada | AES-256-GCM com dado associado; nunca volta pela API nem pelo log |
| Escrita acidental numa fonte | Três camadas de somente leitura |
| Abuso por automação (MCP) | Lista fechada de rotas sem exclusão nem gestão de usuários; confirmação antes de gravar vários blocos; desfazer |
| Token de coleta alcançar mais do que a coleta | Lista própria do tipo `preencher`, sem herança de administrador; teste de mutação na régua L3 |
| Lixeira como caminho lateral | Restaurar passa pelo `pode()` com a permissão de recriar; RLS na tabela; objeto do catálogo em Git não passa pela lixeira (volta por `git revert`) |
| Pedido de acesso usado para inundar administradores | Só depois de o Google confirmar a identidade, com limite de frequência por pessoa e por hora |
| Dependência vulnerável | Alertas do Dependabot, correção por PR com gates; exceção dispensada com motivo e tarefa para reabrir |

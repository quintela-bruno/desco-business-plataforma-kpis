# 04 — Dados e integrações

## A direção do pipeline

O projeto irmão de atendimento (ver `descoflow-atendimento-omnichannel-ia` neste portfólio) **produz** dado e o
exporta para o warehouse. O Desco Business faz o caminho oposto: **consome** fontes que já existem e guarda, de
próprio, só três coisas — o que é **digitado à mão**, a **configuração** da plataforma e a **trilha** do que
aconteceu. Por isso não há export, nem DDL de warehouse, nem cópia de dado de negócio.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph EXT["Fontes externas (somente leitura)   "]
        SF[("Snowflake<br/>marts do dbt e<br/>saídas dos modelos")]
        OP[("Postgres operacionais<br/>sob demanda")]
        GS["Google Sheets"]
    end
    subgraph MAN["Entrada manual   "]
        F["Formulário na tela"] --> SUB[("submissoes<br/>versionadas")]
        SUB --> V["view canônica<br/>v_valores_manuais"]
    end
    subgraph CFG["Configuração   "]
        Y["catalogo/*.yaml + .sql<br/>(Git)"] -->|"Job catalogo:sync"| PG
        T["Telas de administração"] --> PG
    end
    PG[("RDS PostgreSQL 17<br/>34 tabelas e 2 views")]
    SF --> DS
    OP --> DS
    GS --> DS
    V -->|"papel de leitura"| DS
    PG --> DS["DATASET<br/>(único lugar com SQL)"]
    DS --> C[("Redis<br/>chave: dataset + versão + parâmetros")]
    C --> W["Bloco do painel · CSV · ficha do KPI"]
    DS -.->|"falha"| UB[("último resultado bom<br/>no Postgres")]
    UB -.-> W
    W --> AU[("auditoria<br/>partição mensal, 24 meses")]
    C -.->|"alerta por métrica,<br/>lido do cache"| SL["Slack<br/>lembretes e alertas"]

    class SF,OP,SUB,V,PG,C,UB dados
    class GS,SL ext
    class F,W canal
    class Y,T app
    class DS destaque
    class AU seg
    style EXT fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style MAN fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style CFG fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## Onde o dado mora

| Onde | O quê | Regra |
|---|---|---|
| RDS PostgreSQL 17 | Configuração, coleta manual, permissões, auditoria, lixeira de 30 dias | Migrations versionadas; aplicação sem privilégio de dono |
| ElastiCache (Valkey, protocolo Redis) | Cache de resultado de dataset e filas do BullMQ | Nada que se perca importa: é reconstruível relendo a fonte. `noeviction`, porque fila não pode perder job |
| S3 | Bytes das imagens dos painéis (o banco guarda só o metadado) e exportações | Bucket privado; exportações expiram em 30 dias |
| Snowflake, Postgres operacionais, Google Sheets | Dado de origem | **Lido e nunca escrito** |

### Três tipos de dado, três tratamentos

| Tipo | Exemplo | Regra |
|---|---|---|
| Dado de negócio digitado | O NPS de uma área numa competência | **Nunca sobrescreve**: a correção vira versão nova e a anterior fica para sempre |
| Dado de negócio lido | Uma série de vendas no warehouse | **Não é copiado**: lido sob demanda e cacheado por minutos ou horas; a fonte continua sendo a verdade |
| Trilha e configuração | Quem concedeu acesso, quem exportou CSV | Append-only, auditado, retenção por partição |

## Modelo de dados

São 34 tabelas (mais a partição de escape da auditoria) e 2 views, todas inventariadas num documento de registros (o
que uma linha significa, quem escreve, quem lê, se tem dado pessoal e por quanto tempo fica). Um teste reprova tabela
ou view do banco que não esteja documentada.

```mermaid
erDiagram
    usuarios ||--o{ usuario_grupo : participa
    grupos ||--o{ usuario_grupo : contem
    usuarios ||--o{ identidades_externas : "login Google"
    usuarios ||--o{ api_tokens : "token pessoal"
    permissoes }o--|| workspaces : "recurso"
    permissoes }o--|| dashboards : "recurso"
    permissoes }o--|| formularios : "recurso"
    permissoes }o--|| datasets : "recurso"
    workspaces ||--o{ dashboards : agrupa
    dashboards ||--o{ widgets : "blocos (grade e abas)"
    dashboards ||--o{ anotacoes : "notas datadas"
    widgets }o--o| datasets : "lê"
    widgets }o--o| indicadores : "ficha"
    indicadores }o--o| datasets : "de onde vem"
    datasets }o--|| conexoes : "credencial"
    datasets ||--o{ dataset_execucoes : "cada execução"
    datasets ||--o{ dataset_ultimo_bom : "último resultado bom"
    datasets ||--o{ dataset_formulario : "invalidação"
    formularios ||--o{ dataset_formulario : "invalidação"
    indicadores ||--o| formularios : "coleta"
    formularios ||--o{ formulario_campos : "valor e meta"
    formularios ||--o{ submissoes : "versões por competência"
    formularios ||--o{ competencias_travadas : "períodos fechados"
    business_units ||--o{ datasets : "bu"
    business_units ||--o{ workspaces : "bu"
    usuarios ||--o{ lixeira : "excluiu"
    dashboards ||--o{ dashboard_merges : "absorveu"
```

| Grupo | Tabelas | Observação |
|---|---|---|
| Identidade e acesso | `usuarios`, `identidades_externas`, `grupos`, `usuario_grupo`, `permissoes`, `api_tokens` | Permissão = sujeito (pessoa ou grupo) × recurso (workspace, painel, formulário, dataset) × ação (ver, editar, preencher, aprovar, administrar), com prazo obrigatório quando o sujeito é pessoa, exceto para `preencher` e `aprovar`, que são atribuição de tarefa. Token pessoal tem tipo (`mcp` ou `preencher`) e guarda só o SHA-256 e os 12 primeiros caracteres para exibição |
| Trilha | `auditoria` (particionada por mês) e uma partição de escape | Apagar é `DROP` da partição, nunca `DELETE`; linha na partição de escape é sinal de que o worker parou |
| Configuração e uso | `configuracoes`, `notificacoes`, `workspace_pins`, `recent_items`, `dashboard_favorites`, `home_settings`, `lembretes_enviados`, `metric_alerts_sent` | Chave/valor por categoria (qual credencial responde no agente de ajuda, nos lembretes e nos alertas); o registro do que já foi mandado ao Slack é o que evita repetição (um lembrete por pessoa por dia, 7 dias de silêncio por métrica) |
| Fusões e lixeira | `workspace_merges`, `dashboard_merges`, `lixeira` | As fusões guardam o endereço antigo para redirecionar; a lixeira guarda a foto em JSON do objeto excluído e do que o CASCADE levaria, com validade de 30 dias e RLS (ENABLE, sem FORCE, para a função de limpeza do dono enxergar tudo) |
| Catálogo | `workspaces`, `dashboards`, `widgets`, `anotacoes`, `indicadores`, `datasets`, `conexoes`, `business_units` | `datasets` guarda SQL, parâmetros declarados, esquema de saída, versão, hash do SQL, TTL, teto de linhas, pré-aquecer, contém dado pessoal e responsável |
| Coleta manual | `formularios`, `formulario_campos`, `submissoes`, `competencias_travadas`, `dataset_formulario` | Status da submissão: rascunho, enviado, aprovado, rejeitado, substituído; idempotência por chave única. Uma versão aprovada e uma pendente convivem por competência: a correção à espera de aprovação não tira o número aprovado do painel. O formulário guarda o início da coleta e a chave de aviso |
| Execução e frescor | `dataset_execucoes`, `dataset_ultimo_bom` | Duração, linhas, truncado, erro e quem disparou (bloco, reaquecimento, prévia) |
| Imagens | `imagens` | Metadado e chave do objeto no S3 |
| Views | `v_valores_manuais`, `v_pessoas` | A canônica do digitado e uma view só com id e nome, para mostrar *quem* preencheu sem dar ao papel de leitura acesso a e-mails |

### Unidade de negócio explícita

Desde outubro de 2026 todo workspace, KPI, dataset, credencial, painel e formulário tem a coluna `bu`, que
referencia uma lista fechada de cinco unidades de negócio mais o valor "todas" (para áreas corporativas, o quadro
geral, a plataforma ou o que não dá para identificar). A coluna é a verdade: a unidade nunca é deduzida do prefixo,
do nome ou do workspace, e nunca é nula. Unidade nova exige emenda da constituição do projeto. O objetivo declarado
é poder separar uma unidade inteira sem adivinhar, objeto por objeto, de quem ele é.

## O caminho de um número digitado

1. O administrador (pela tela ou pelo Claude, via MCP) "liga a coleta" de um KPI: periodicidade, prazo, se exige
   aprovação, quem preenche, quem aprova e **a partir de quando** (nasce no último período fechado e aceita datas para
   trás, para quem já tem o histórico). Isso cria o formulário (campos `valor` e `meta`), as concessões e a ligação
   dataset × formulário. O aviso a quem preenche nasce desligado, para a coleta não cobrar ninguém antes de virar rotina.
2. O responsável vê a pendência em "Meus preenchimentos" e no Início. Com o aviso ligado, também no sino e numa
   mensagem diária do Slack, que junta o que está atrasado, o que vence no dia e o que vence em 3 dias.
3. Ele digita, pela tela ou por uma rotina própria com o token de preencher. Só período fechado é aceito. Se a
   variação contra a competência anterior passa do limite, a justificativa vira obrigatória (não bloqueia, exige
   contexto).
4. O envio grava a versão N+1 numa transação com a identidade dele (RLS) e notifica os aprovadores; ou publica direto,
   se o KPI não exige aprovação. A versão aprovada anterior só é substituída quando a nova passa a valer.
5. Aprovado, o número aparece na view canônica; o cache dos datasets que leem o formulário é invalidado.
6. O dataset de área lê a view com o **papel de leitura** (que só alcança a view) e o bloco mostra o número com o
   nome de quem digitou e quando. Na ficha, o histórico completo de versões.
7. "Atrasado" sai do prazo da coleta e dos períodos entregues, lido com a identidade do responsável pelo KPI, para dar
   o mesmo resultado para todo mundo. Remover o KPI encerra a coleta; restaurá-lo da lixeira a religa.

## Integrações

| Integração | Como | Detalhes de engenharia |
|---|---|---|
| **Snowflake** | Driver oficial do Node com autenticação por **par de chaves RSA**, usuário de serviço com papel só de leitura e warehouse pequeno com suspensão automática. Lê marts do dbt e, desde novembro de 2026, as saídas e os sinais de saúde dos modelos preditivos | Campo de papel ou warehouse em branco significa "use o padrão do usuário" e é **omitido** (mandar string vazia faz o driver pedir um papel com nome vazio). A chave privada vem cifrada e é aberta pelo `crypto` do Node no cadastro, para senha errada aparecer no formulário e não num bloco semanas depois. O Snowflake devolve identificadores em maiúscula, e o bloco casa a coluna pelo que o driver entrega. "Não existe ou não autorizado" numa view que existe é GRANT faltando, e o `information_schema` não ajuda porque só lista o que o papel alcança |
| **Postgres operacionais** | Pool dedicado por credencial (máximo pequeno), `statement_timeout`, sessão `default_transaction_read_only`, `application_name` próprio | Sob demanda: nenhum dataset aponta para um banco operacional no retrato; a receita (papel de leitura, regra de rede) está documentada |
| **Google Sheets** | Conta de serviço; a credencial é "aberta" e o dataset diz qual planilha e intervalo lê | Cada planilha precisa ser compartilhada com a conta de serviço como leitora; a tela avisa na criação do KPI |
| **`interno`** | O próprio Postgres, lido pelo papel de leitura sobre a view canônica | Host e porta do cadastro são ignorados (usa a URL do banco da aplicação); sem a senha do papel de leitura a conexão recusa com 503 dizendo o que falta, em vez de tentar com a errada |
| **Google OIDC** | `openid-client` com PKCE, `state`, `nonce` e verificador no Redis por 10 minutos | Allowlist de domínio e cadastro prévio obrigatório |
| **LLM** | Anthropic (SDK oficial), OpenAI e Gemini (HTTP) | "Testar" consulta o catálogo de modelos do provedor, a chamada mais barata que prova chave e modelo |
| **Slack** | Bot com token cadastrado como credencial cifrada, chamado pela Web API sem SDK (o 429 chega à rodada); um app só para lembretes e alertas | Lembretes, alertas por métrica e resumo semanal ligados e rodando em produção. Mensagem para canal vai pelo ID do canal (o nome muda, o ID não), e as recusas do Slack (app fora do canal, canal inexistente) viram frase legível |
| **S3 e SES** | IRSA (sem chave de longa duração) | E-mail com kill-switch: remetente vazio significa no-op |

### Três camadas para "nunca escrever na fonte"

1. A credencial nasce marcada como somente leitura.
2. O papel do outro lado é de leitura.
3. A sessão roda com transação somente leitura.

Uma credencial de BI com permissão de escrita é um acidente esperando a hora.

## Cache e custo do warehouse

- **Chave de cache:** dataset + versão + parâmetros ordenados. Mudar o SQL incrementa a versão e invalida tudo.
- **TTL por dataset**, calibrado por medição: 15 minutos por padrão; horas para séries que mudam uma vez por dia.
- **Reaquecimento só do recorte padrão**, que é o que a pessoa vê ao abrir o painel. Guardar todo recorte já pedido
  exigiria guardar os valores dos parâmetros (o banco guarda só o hash), e isso só se justifica com evidência.
- **Janela diária concentrada.** Medido em novembro de 2026: espalhar as consultas diárias deixava o warehouse
  ligado cerca de 26 minutos para cerca de 11 minutos de consulta. Agora os datasets diários saem juntos, 4 em
  paralelo, e a chave do dia novo espera a janela em vez de aquecer na virada (antes da carga da madrugada).
- **Datas no fuso de São Paulo.** "Ontem" e os demais padrões de data são calculados no fuso do negócio, para o
  cache diário guardar sempre um dia completo.
- **Madrugada sem consulta repetida.** Uma análise do uso do warehouse em novembro de 2026 orientou três regras para
  ele não religar de madrugada só para repetir a mesma consulta: o diário
  não reaquece antes da janela da manhã (antes da carga, o dado ainda é o de ontem); o diário fica no cache até a
  próxima janela, não 24 horas a partir da leitura; e o recorte que falhou espera meia hora antes de tentar de novo.
- **Falha de fundo aparece no selo.** Se a última atualização automática de uma chave falhou, o bloco servido do cache
  sai marcado como desatualizado, com a hora da falha.
- **Alertas sem custo novo.** O alerta por métrica lê o recorte padrão que o reaquecimento já mantém quente.
- **Tag de consulta** por dataset no Snowflake, para atribuir custo.

## LGPD e classificação

- `datasets.contem_dado_pessoal` é decisão explícita na criação, aparece na lista e vai para a trilha de exportação.
- O registro de tabelas marca cada uma como contendo dado pessoal (nome, e-mail, avatar), dado indireto ou nenhum.
- Exportar CSV é permitido e auditado: bloquear faz a pessoa tirar print e mandar por mensagem, sem rastro.
- A auditoria do agente de ajuda não guarda o texto da pergunta nem da resposta.
- O dado digitado não volta para o warehouse (decisão de setembro de 2026): mora só no Postgres da plataforma.
- Os painéis de modelo não mostram dado pessoal: acerto e erro aparecem agregados por perfil, nunca em lista nominal.
- A lixeira guarda a foto do objeto excluído por 30 dias e a apaga de vez depois, com trilha do que saiu.

## Saídas dos modelos: o contrato de metadados

Os painéis de ciência de dados não calculam nada: cada métrica nasce num mart pequeno do warehouse, mantido por pull
request no repositório da plataforma de dados (ver `dataverse-plataforma-de-dados` neste portfólio). Os sinais de saúde
que já existiam por modelo entram por uma view de união num contrato comum:

| Objeto | Grão | Para quê |
|---|---|---|
| Registro de modelos | modelo × unidade de negócio × versão | Método, janela de treino, quem promoveu, quando, idade máxima, regra de retreino |
| Sinais de saúde por dia | dia × modelo × unidade × versão × sinal | Valor, limites, estado, ação, até que dia está fechado, amostra, decidido ou proposto |
| Veredito por dia | dia × modelo × unidade | Veredito, motivo, próxima revisão |
| Diário de incidentes | incidente | Data, fonte, efeito no modelo, estado |

Dataset que lê uma coluna nova do warehouse fica em rascunho até a coluna existir em produção, porque o dbt de produção
e o catálogo da plataforma têm ciclos de deploy independentes.

## Documentação viva do pipeline

Uma pasta do repositório é a documentação única do caminho do dado (registros, fontes externas, o caminho de um
número). Regra de processo: **mudança em banco atualiza essa pasta no mesmo commit**, e o teste de pipeline
documentado reprova tabela criada e não registrada.

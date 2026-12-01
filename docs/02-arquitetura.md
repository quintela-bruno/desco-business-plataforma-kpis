# 02 — Arquitetura

## Duas ideias que organizam o sistema

1. **O painel nunca fala com a fonte.** O bloco do painel aponta para um *dataset*, e o dataset é o único lugar do
   sistema que contém SQL. Daí vêm o cache reaproveitável (a chave é do dataset, não do bloco nem da pessoa), um
   ponto único para auditar consulta e a impossibilidade de o navegador mandar SQL.
2. **Todo número tem data.** Toda resposta de dado carrega um selo de frescor. Quando a fonte falha, a plataforma
   devolve o último resultado bom, marcado como desatualizado, em vez de erro ou de número velho sem aviso.

## Visão de contexto

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    U["Pessoas da empresa<br/>(navegador)"] -->|HTTPS| CDN["CloudFront<br/>SPA estática"]
    U -->|"HTTPS /api"| ING["Ingress NGINX<br/>TLS do cert-manager"]
    C["Claude (MCP)<br/>token pessoal"] -->|"HTTPS /api"| ING
    API -->|"login com PKCE"| G["Google<br/>OIDC"]
    ING --> API["API Fastify<br/>(2 a 4 réplicas)"]
    API --> PG[("RDS PostgreSQL 17<br/>configuração, coleta,<br/>permissões, auditoria, lixeira")]
    API --> R[("ElastiCache Valkey<br/>cache e filas")]
    W["Worker BullMQ<br/>(2 réplicas)"] --> PG
    W --> R
    API -->|"somente leitura"| SF[("Snowflake<br/>marts do warehouse<br/>e saídas dos modelos")]
    API -->|"somente leitura"| OP[("Postgres operacionais")]
    API -->|"somente leitura"| GS["Google Sheets"]
    W -->|"somente leitura"| SF
    API --> LLM["Provedor de LLM<br/>(agente de ajuda)"]
    W --> SL["Slack<br/>(lembretes e alertas)"]
    API --> S3[("S3<br/>imagens e exportações")]

    class U canal
    class C,LLM ia
    class CDN,ING infra
    class G seg
    class API destaque
    class PG,R,SF,OP,S3 dados
    class W app
    class GS,SL ext
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

O navegador nunca fala com banco nenhum, nem com o Postgres da aplicação. Toda leitura passa pela API, porque a
decisão de acesso depende de contexto que só o servidor tem: qual bloco foi pedido, de qual painel ele é, qual
dataset está por trás e quais filtros foram aplicados.

## Componentes

Três processos, **uma imagem só**:

| Processo | Ponto de entrada | Responsabilidade |
|---|---|---|
| API | servidor Fastify | Serve `/api`, autentica, decide acesso, executa datasets, grava coleta, audita |
| Worker | processo BullMQ | Reaquece o cache dos datasets marcados, mantém as partições da auditoria, envia lembretes e alertas por métrica no Slack, esvazia a lixeira de 30 dias |
| Jobs de deploy | `migrate` e `catalogo:sync` | Rodam **antes** do rollout: migrations com o papel dono, depois o catálogo em Git |

A SPA é um build estático do Vite publicado em S3 com CloudFront na frente; não é servida pelo pod.

### Organização do monorepo

| Pacote | Papel |
|---|---|
| `packages/contratos` | Schemas Zod compartilhados por backend, frontend e MCP: parâmetros de dataset, corpo de submissão, permissões, lista de rotas do token pessoal. Elimina a classe de bug de tipos duplicados à mão |
| `backend` | API, worker, migrations em SQL puro, scripts de catálogo |
| `frontend` | SPA React com TanStack Query e React Router |
| `packages/mcp` | Servidor MCP empacotado como extensão do Claude (`.mcpb`), que fala com a API pelo token pessoal |
| `catalogo/` | Painéis, datasets, indicadores e concessões declarados em YAML + SQL, revisados em pull request |

### Camadas do backend

| Camada | Conteúdo |
|---|---|
| `config/` | Contrato de ambiente validado com Zod (o boot aborta com a lista de campos inválidos), Redis com TLS, filas BullMQ com agendamento repetível idempotente |
| `shared/acesso/` | O ponto único de decisão (`pode()`) e o guard de rota (`exige()`) |
| `shared/db/` | Pool, transação, execução "como usuário" (define `app.user_id` para o RLS) e "como sistema" (worker), construtores seguros de filtro e de DDL |
| `shared/crypto/` | Cofre AES-256-GCM das credenciais de fonte |
| `shared/middleware/` | Autenticação, limite de requisições por sessão, log de requisição, tradução de erros e mensagens de validação em português |
| `integrations/` | Snowflake (driver oficial, par de chaves), pool para Postgres externo, Google Sheets por conta de serviço, Slack, LLM |
| `modules/` | Um módulo por domínio: auth, usuários, permissões, workspaces, dashboards, datasets, indicadores, submissões, catálogo, auditoria, notificações, lembretes, alertas, anotações, imagens, home, metas, lixeira, tokens de API, ajuda |
| `workers/` | Agenda das cinco filas: reaquecimento de datasets, retenção da auditoria, lembretes, alertas por métrica e limpeza da lixeira |

## Fluxo de leitura: do clique ao número

```mermaid
sequenceDiagram
    autonumber
    box rgb(224,242,254) Navegador
        participant SPA as SPA
    end
    box rgb(220,252,231) Plataforma
        participant API as API
        participant ACL as pode() e exige()
        participant RD as Redis
        participant PG as Postgres
    end
    box rgb(254,243,199) Fontes (somente leitura)
        participant SRC as Fonte (Snowflake, Postgres, Sheets, interno)
    end
    SPA->>API: POST /widgets/:id/dados (só valores de filtro)
    API->>ACL: pode ver o PAINEL deste bloco?
    ACL-->>API: não → 404 (e auditoria da negação)
    API->>PG: carrega o dataset (SQL, parâmetros declarados, versão)
    API->>API: valida filtros contra os parâmetros declarados (chave desconhecida → 400)
    API->>RD: chave = dataset + versão + parâmetros ordenados
    alt cache quente
        RD-->>API: resultado + quando foi executado
        API->>PG: a execução mais nova desta chave, depois do resultado guardado, falhou?
        PG-->>API: se falhou, o resultado sai marcado como desatualizado, com o erro
    else cache frio
        API->>SRC: SQL compilado (parâmetro nomeado → ligação do driver), timeout e teto de linhas
        alt sucesso
            SRC-->>API: linhas (lidas em stream até limite + 1)
            API->>RD: grava com TTL do dataset
            API->>PG: atualiza "último resultado bom" e registra a execução
        else falha da fonte
            API->>PG: registra a execução com erro
            PG-->>API: último resultado bom
        end
    end
    API->>PG: auditoria da leitura (widget.consultou)
    API-->>SPA: colunas, linhas e meta (origem, executado_em, desatualizado, truncado, responsável)
```

Detalhes que importam:

- **O teto de linhas é aplicado no stream**, lendo `limite + 1` e marcando `truncado`, e não com `LIMIT` injetado no
  SQL do dataset.
- **O "último resultado bom" fica no Postgres, não no Redis**, porque não pode ser evictado.
- **O selo do bloco de dado digitado conta a idade de quando o número foi digitado**, não de quando a consulta rodou.
- **O selo de frescor também cobre o cache.** A atualização de fundo pode falhar enquanto o cache ainda guarda o
  resultado anterior; por isso o executor confere, pelo índice das execuções, se a última atualização daquela mesma
  chave falhou e, nesse caso, o selo diz quando foi e mostra o último resultado bom. Com o banco indisponível, o cache
  sai como está.
- **O esquema de saída de agora vale para o resultado em cache.** O cache guarda a resposta já montada; mudar só o
  rótulo ou o formato de uma coluna não muda a versão do dataset, então a montagem passou a aplicar o esquema vigente
  também sobre o que vem do cache.

## Fluxo de escrita: o número digitado

```mermaid
sequenceDiagram
    autonumber
    box rgb(224,242,254) Navegador
        participant SPA as SPA (formulário)
    end
    box rgb(220,252,231) Plataforma
        participant API as API
        participant DB as Postgres (transação como usuário)
        participant RD as Redis
    end
    SPA->>API: POST submissão (competência, valores, justificativa, chave de idempotência)
    API->>DB: BEGIN e define app.user_id
    API->>DB: pode PREENCHER este formulário? senão 404
    API->>DB: competência travada? senão 409
    API->>API: valida tipos, mínimo, máximo, obrigatórios (schema gerado dos campos) senão 422
    API->>DB: compara com a versão anterior (variação acima do limite sem justificativa → 422 com o delta)
    API->>DB: SELECT ... FOR UPDATE no par formulário × competência
    API->>DB: versões anteriores viram substituídas e entra a versão N+1
    API->>DB: auditoria e notificações (aprovadores ou autor)
    API->>DB: COMMIT
    API->>RD: invalida o cache dos datasets que leem este formulário
    API-->>SPA: 201 (ou 200 com a submissão existente, se a chave de idempotência já foi usada)
```

A aprovação é uma decisão atômica: `UPDATE … WHERE status = 'enviado' RETURNING *`; zero linhas devolvidas vira
409 ("já decidida"). Uma view canônica expõe só a versão vigente de cada competência (aprovada, ou enviada quando o
formulário não exige aprovação) e é lida por um **papel de leitura** que só alcança essa view. Para o bloco do
painel, o número digitado chega por um dataset igual a qualquer outro.

## Fluxo de login

```mermaid
sequenceDiagram
    autonumber
    box rgb(224,242,254) Usuário
        participant B as Navegador
    end
    box rgb(220,252,231) Plataforma
        participant API as API
        participant RD as Redis
        participant DB as Postgres
    end
    box rgb(254,226,226) Identidade
        participant GG as Google
    end
    B->>API: GET /auth/login/google
    API->>RD: guarda state, nonce e code_verifier (TTL 10 min)
    API-->>B: redireciona ao Google (PKCE, domínio corporativo)
    B->>GG: autentica
    GG-->>B: redireciona com code
    B->>API: GET /auth/callback?code&state
    API->>RD: confere e consome o state
    API->>GG: troca o code (com o verifier) e valida o id_token
    API->>API: exige e-mail verificado e domínio na allowlist
    API->>DB: a pessoa está CADASTRADA e ativa? senão nao_autorizado (nada é gravado)
    API->>DB: grava a identidade externa e o último acesso
    API-->>B: par de tokens (acesso de 15 min e refresh de 7 dias, com versão do token)
```

Passar no login do Google não dá acesso: são duas perguntas, *quem é você* (responde o Google) e *você pode entrar
aqui* (responde o cadastro da plataforma). A única exceção é o e-mail de bootstrap do primeiro administrador, e só
enquanto não existir nenhum.

## Fluxo de entrega

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    PR["Pull request"] --> CI["CI: 6 jobs em paralelo<br/>+ esteira SDD"]
    CI --> FILA["Fila de merge<br/>(CI de novo, constrói a imagem)"]
    FILA --> MAIN["merge na main"]
    MAIN --> CD["CD: chama o CI,<br/>promove a imagem no ECR"]
    CD --> BUMP["commit do bot:<br/>image.revision nos values"]
    BUMP --> ARGO["Argo CD sincroniza"]
    ARGO --> J1["Job de migrations"]
    J1 --> J2["Job do catálogo"]
    J2 --> RO["rollout da API e do worker"]
    CD --> WAIT["espera o /healthz<br/>responder a revisão nova"]
    WAIT --> SPA["publica a SPA no S3<br/>e invalida o CloudFront"]

    class PR canal
    class CI,FILA seg
    class MAIN destaque
    class CD,BUMP,ARGO,WAIT infra
    class J1,J2,RO,SPA app
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

Não há staging: **um merge é um deploy**. A SPA só é publicada depois que a API nova responde a revisão do deploy
cinco vezes seguidas, para tela nova não chamar rota que ainda não existe. Detalhes em
[05 — Infraestrutura e deploy](05-infraestrutura-e-deploy.md).

## Implantação

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph GH["GitHub (repositório privado)   "]
        REPO["main + ruleset<br/>fila de merge"]
        ACT["GitHub Actions<br/>CI, CD, SDD"]
    end
    subgraph EDGE["Borda   "]
        CF["CloudFront<br/>TLS 1.2, HTTP/2 e 3, HSTS"]
        R53["Route53<br/>zonas filhas do projeto"]
    end
    subgraph AWS["Conta AWS da área de dados · us-west-2   "]
        S3SPA[("S3 SPA<br/>privado, OAC")]
        S3D[("S3 dados<br/>imagens, exportações 30 d")]
        ECR[("ECR<br/>50 imagens")]
        subgraph EKS["Cluster EKS compartilhado   "]
            ARGO["Argo CD<br/>ApplicationSets"]
            ESO["External Secrets"]
            subgraph NS["Namespace do projeto · NodePool dedicado do Karpenter   "]
                ING["Ingress NGINX<br/>cert-manager, external-dns"]
                API["Deployment API<br/>HPA 2–4, PDB"]
                WRK["Deployment worker<br/>2 réplicas, PDB"]
                JM["Job migrations<br/>hook -10"]
                JC["Job catálogo<br/>hook -5"]
            end
        end
        subgraph VPCDB["VPC de bancos · sub-redes privadas em 2 AZs   "]
            RDS[("RDS PostgreSQL 17<br/>db.t4g.small Single-AZ")]
            RED[("ElastiCache Valkey<br/>TLS + AUTH, noeviction")]
        end
        SSM["SSM Parameter Store"]
        CW["CloudWatch + SNS<br/>alarmes"]
    end
    VAULT["Vault corporativo"]
    REPO --> ACT
    ACT -->|"OIDC, role restrita ao repo"| ECR
    ACT -->|"sync + invalidação"| S3SPA
    ACT -->|"bump image.revision"| REPO
    ARGO -->|"lê values e charts"| REPO
    ARGO --> JM --> JC --> API
    ARGO --> WRK
    ESO -->|"segredos da aplicação"| VAULT
    ESO --> API
    ESO --> WRK
    R53 --> CF --> S3SPA
    R53 --> ING --> API
    API -->|"Transit Gateway, SG só do CIDR do cluster"| RDS
    API --> RED
    WRK --> RDS
    WRK --> RED
    API -->|"IRSA"| S3D
    RDS --> CW
    RED --> CW
    API --> CW

    class REPO,ACT,CF,R53,ECR,ARGO,ING infra
    class S3SPA,S3D,RDS,RED dados
    class ESO,SSM,VAULT seg
    class API,WRK,JM,JC app
    class CW obs
    style GH fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style EDGE fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style AWS fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style EKS fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style NS fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style VPCDB fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
```

O banco e o cache ficam numa VPC de bancos separada da VPC do cluster, ligada pelo Transit Gateway; os security
groups aceitam conexão só do CIDR do cluster. O que é da conta (VPC, sub-redes, Transit Gateway, cluster, Argo CD,
cofre) é referenciado e nunca alterado pelo projeto.

## Decisões estruturais

| Decisão | Alternativa descartada | Motivo |
|---|---|---|
| TypeScript + Fastify | Python + FastAPI (proposta original do escopo) | O mesmo time mantinha o DescoFlow em TypeScript; reaproveitar o casco de plataforma testado em produção encurtava a fundação |
| `pg` com SQL parametrizado e helpers pequenos | Query builder estilo PostgREST herdado | O builder não modelava `SET LOCAL` por transação, que o RLS exige, e SQL parametrizado explícito é mais simples de revisar e de varrer no CI |
| RLS real desde a primeira semana | Só checagem na API | Redundância deliberada: rota nova sem guard ainda esbarra no banco |
| Uma tabela de permissões sujeito × recurso × ação | Papéis + páginas + concessões por objeto | Um modelo só, com um ponto de decisão e sem caminho lateral |
| Dois eixos de acesso: workspace → painel e dataset → KPI | Dataset pendurado no workspace | Liberar uma fonte não pode obrigar a liberar a pasta inteira de painéis |
| Catálogo em YAML aplicado por Job | Só configuração pela tela | Revisão em PR para definição de número, histórico no Git; a tela continua existindo para o dia a dia |
| Contratos Zod num pacote compartilhado | Tipos duplicados em cada lado | Uma fonte de verdade para backend, frontend e MCP |
| Sem WebSocket | Socket.IO herdado | Polling de 60 s basta para pendências; a API escala horizontalmente sem sticky session |
| Português no schema e nas rotas do domínio | Schema bilíngue | Vocabulário estável entre código, API e interface (a interface diz KPI; o código, `indicador`) |
| Lixeira numa tabela de fotos (`to_jsonb` da linha e do que o CASCADE levaria), gravada na mesma transação do DELETE | Coluna `excluido_em` nas tabelas vivas | A coluna exigiria um filtro em dezenas de consultas (tela, MCP, catálogo, executor, início, favoritos); com a foto, nenhuma leitura muda e restaurar reinsere com o mesmo id |
| Fusão de painéis registrada numa tabela de redirecionamento | Apagar o painel absorvido e deixar os links quebrarem | Endereço antigo (por id ou por slug) abre o painel de destino na aba herdada; favoritos, recentes, anotações e concessões feitas na tela mudam de painel na mesma migration, com auto-conferência contra a foto de antes |
| Token pessoal com tipo, cada tipo com a sua lista fechada de rotas | Abrir a lista do token existente | Mandar valores de coleta pela API não pode dar acesso a datasets e painéis; o tipo só escolhe a lista, e quem decide dentro dela continua sendo o `pode()` |

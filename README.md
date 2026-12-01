<!-- portfolio:topo:inicio -->
<div align="center">

<a href="https://github.com/quintela-bruno"><img src="https://img.shields.io/badge/Portfolio-Bruno%20Quintela-4F46E5?style=flat-square&logo=github&logoColor=white" alt="Portfolio of Bruno Quintela"></a>
<img src="https://img.shields.io/badge/Track%201-Product%20platforms-0284C7?style=flat-square" alt="Track 1: Product platforms">
<img src="https://img.shields.io/badge/project-2%20of%2018-64748B?style=flat-square" alt="Project 2 of 18">
<a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/"><img src="https://img.shields.io/badge/LinkedIn-Bruno%20Quintela-0A66C2?style=flat-square" alt="LinkedIn of Bruno Quintela"></a>

# 📈 Desco Business

### Internal KPI platform with row-level security on top of Snowflake

🇧🇷 Plataforma interna de indicadores da empresa

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/typescript/typescript-original.svg" height="40" alt="TypeScript" title="TypeScript">&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/fastify/white"><img src="https://cdn.simpleicons.org/fastify" height="40" alt="Fastify" title="Fastify"></picture>&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/react/react-original.svg" height="40" alt="React" title="React">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/postgresql/postgresql-original.svg" height="40" alt="PostgreSQL" title="PostgreSQL">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/redis/redis-original.svg" height="40" alt="Redis" title="Redis">&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/snowflake" height="40" alt="Snowflake" title="Snowflake">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/Containers/ElasticKubernetesService.png" height="40" alt="Amazon EKS" title="Amazon EKS">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/NetworkingContentDelivery/CloudFront.png" height="40" alt="Amazon CloudFront" title="Amazon CloudFront">&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/helm/white"><img src="https://cdn.simpleicons.org/helm" height="40" alt="Helm" title="Helm"></picture>&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/argocd/argocd-original.svg" height="40" alt="Argo CD" title="Argo CD">
</p>

<img src="https://img.shields.io/badge/status-in%20production-16A34A?style=for-the-badge" alt="status: in production">
<img src="https://img.shields.io/badge/my%20role-creator%20and%20builder-4F46E5?style=for-the-badge" alt="my role: creator and builder">
<img src="https://img.shields.io/badge/snapshot-Nov%202026-475569?style=for-the-badge" alt="snapshot: Nov 2026">

**[👀 Quick view](#quick-view--visão-rápida)** &nbsp;·&nbsp; **[🛠️ Technical view](#technical-view--visão-técnica)** &nbsp;·&nbsp; **[📚 Docs](#full-documentation--documentação-completa)** &nbsp;·&nbsp; **[🧭 Other projects](#keep-exploring--continue-navegando)**

</div>

> [!NOTE]
> This repository documents the project: what it does, how it was built and what my role was. The source code is
> proprietary and not published; identifiers, secrets and personal data were removed.
>
> 🇧🇷 Este repositório documenta o projeto: o que ele faz, como foi construído e qual foi o meu papel. O código-fonte
> é proprietário e não é publicado; identificadores, segredos e dados pessoais foram removidos.

<!-- portfolio:topo:fim -->
## Quick view · Visão rápida

### What it is · O que é

Desco Business is an internal KPI platform where business areas track their indicators (sales, customer service,
student retention, marketing, finance) and the health of the company's predictive models in governed dashboards, and
where managers record, with ownership and full history, the figures no system produces yet. Built at Descomplica, the
edtech where I work as Lead AI Engineer.

🇧🇷 O Desco Business é uma plataforma interna de KPIs em que as áreas acompanham seus indicadores (vendas, atendimento,
retenção de alunos, marketing, financeiro) e a saúde dos modelos preditivos da empresa em painéis governados, e em que
os gestores registram, com responsável e histórico completo, os números que ainda não vêm de nenhum sistema. Construído
na Descomplica, edtech onde atuo como Lead AI Engineer.

### The problem · Que problema resolve

Management figures were scattered across reports and side spreadsheets. A value corrected after a meeting overwrote
the previous one, nobody formally owned it, and dashboards did not say how fresh the data was. The platform brings it
all into one place: every number shows its source, its last update and its owner, and access is enforced per person
down to the database (row-level security).

🇧🇷 Os números de gestão viviam espalhados entre relatórios e planilhas paralelas. Um valor corrigido depois da reunião
apagava o anterior, ninguém respondia formalmente por ele e o painel não dizia de quando era o dado. A plataforma junta
tudo num lugar só: cada número mostra a origem, a última atualização e o responsável, e o acesso é controlado por pessoa
até dentro do banco (row-level security).

### How it works · Como funciona

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    A["🗄️ Warehouse and operational data, read in place"] --> C["📈 Desco Business: access control, cache and version history"]
    B["✍️ Managers record figures not yet automated"] --> C
    C --> D["📊 Area and model dashboards with freshness and owner on every number"]
    C --> F["🔔 Slack reminders and metric alerts"]
    D --> E["🤝 Business reviews decide on the right number"]
    F --> E

    class A dados
    class B,E canal
    class C destaque
    class D,F app
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

Dashboards query the Snowflake warehouse and operational databases on demand, without copying business data, through
a Redis result cache. Manually entered figures go through a form; corrections create a new version and keep the
previous one. If a source fails, the dashboard serves the last good result, flagged as stale. Whoever owns a figure gets
a daily Slack reminder while it is due, and every access is audited.

🇧🇷 Os painéis consultam o data warehouse Snowflake e os bancos operacionais sob demanda, sem copiar o dado de
negócio, através de um cache de resultados no Redis. Números digitados entram por formulário; correções viram uma nova
versão e a anterior fica guardada. Se uma fonte falha, o painel serve o último resultado bom, marcado como
desatualizado. Quem responde por um número recebe um lembrete diário no Slack enquanto ele está pendente, e todo acesso
é auditado.

### Results · Resultados

- From scope document to the first production release (foundation, login and first dashboards) in **6 days** (September 2026).<br>🇧🇷 Do documento de escopo à primeira versão em produção (fundação, login e primeiros painéis) em **6 dias** (setembro de 2026).
- **23 dashboards** in the Git catalog across six workspaces (growth, customer success, B2B, finance, executive and data science), backed by about **500 datasets** reviewed as code.<br>🇧🇷 **23 painéis** no catálogo em Git, em seis workspaces (growth, customer success, B2B, financeiro, executivo e ciência de dados), apoiados em cerca de **500 datasets** revisados como código.
- A **data science workspace** with one dashboard per predictive model (forecasting, lead scoring, marketing mix, churn and others), each closing on a model-health tab with a verdict: keep, watch, retrain or roll back.<br>🇧🇷 Um **workspace de ciência de dados** com um painel por modelo preditivo (previsão de vendas, lead scoring, marketing mix, churn e outros), cada um fechando numa aba de saúde do modelo com um veredito: manter, observar, retreinar ou voltar à versão anterior.
- The whole platform **migrated to a dedicated AWS account in 2 days**, with a planned overnight cutover window of under 2 hours, no data loss and no configuration drift.<br>🇧🇷 A plataforma inteira foi **migrada para uma conta AWS dedicada em 2 dias**, com uma janela de cutover planejada de menos de 2 horas, na madrugada, sem perda de dados e sem mudar nenhuma configuração.
- **In use by the business areas.**<br>🇧🇷 **Em uso pelas áreas** da empresa.
- Infrastructure cost **well below the market average for a tool of this kind**: right-sized instances and a result cache that avoids hitting the warehouse on every dashboard load.<br>🇧🇷 Custo de infraestrutura **bem abaixo da média de mercado para uma ferramenta desse tipo**: instâncias no tamanho certo e um cache de resultados que evita consultar o warehouse a cada abertura de painel.

### My role · Meu papel

I conceived Desco Business, wrote the product scope and the architecture plan, and built it all the way to production:
the AWS infrastructure, the PostgreSQL schema with row-level security and three database roles, Google OIDC login, the
centralized authorization model and the first version of every screen, with the first production release 6 days
after the scope document. In October 2026 I planned
and executed the migration to a dedicated AWS account, set up the operational alerting and moved the workloads to a
dedicated node pool. Further evolution (the area dashboards, the spec-and-test delivery process, charts, the Claude
integration over MCP and, in November 2026, the model-health dashboards, the 30-day trash and the Slack reminders and
alerts) was led by José Gomes with the team, and the product continues to be evolved by a member of my team.

🇧🇷 Idealizei o Desco Business, escrevi o escopo do produto e o plano de arquitetura e o construí até a produção: a
infraestrutura na AWS, o banco PostgreSQL com row-level security e três papéis de banco, o login Google OIDC, o modelo
centralizado de autorização e a primeira versão de todas as telas, com a primeira versão em produção 6 dias depois
do documento de escopo. Em outubro de 2026 planejei e
executei a migração para uma conta AWS dedicada, montei os alertas de operação e levei as cargas para um pool de nós
dedicado. A evolução seguinte (os painéis de área, o processo de entrega com spec e teste, os gráficos, a integração com
o Claude via MCP e, em novembro de 2026, os painéis de saúde dos modelos, a lixeira de 30 dias e os lembretes e alertas
no Slack) foi conduzida por José Gomes com o time, e a evolução do produto segue com uma pessoa do meu time.

### Skills · Habilidades demonstradas

- Software and data-product architecture.<br>🇧🇷 Arquitetura de software e de produto de dados.
- AWS and Kubernetes (EKS, RDS, ElastiCache, CloudFront).<br>🇧🇷 AWS e Kubernetes (EKS, RDS, ElastiCache, CloudFront).
- Security and access control (OIDC, RBAC, row-level security).<br>🇧🇷 Segurança da informação e controle de acesso (OIDC, RBAC, row-level security).
- Data engineering and BI: warehouse, caching, KPI governance.<br>🇧🇷 Engenharia de dados e BI: warehouse, cache, governança de indicadores.
- DevOps and continuous delivery (GitOps with Argo CD).<br>🇧🇷 DevOps e entrega contínua (GitOps com Argo CD).
- Data protection – LGPD (audit trail, personal-data classification).<br>🇧🇷 Proteção de dados – LGPD (auditoria, classificação de dado pessoal).
- Technical planning and zero-loss infrastructure migration.<br>🇧🇷 Planejamento técnico e migração de infraestrutura sem perda de dados.
- Spec-driven, AI-assisted development.<br>🇧🇷 Desenvolvimento assistido por IA, guiado por especificação.

### Status · Status

**In production** since September 2026 and **in use by the business areas**, with continuous deployment and active
evolution; Slack reminders, metric alerts and the weekly summary are live. Snapshot of November 2026.

🇧🇷 **Em produção** desde setembro de 2026 e **em uso pelas áreas** da empresa, com deploy contínuo e evolução ativa;
os lembretes, os alertas por métrica e o resumo semanal no Slack estão ligados e rodando. Retrato de novembro de 2026.

---

## Technical view · Visão técnica

### Technical summary · Resumo técnico

TypeScript monorepo (Node 24, npm workspaces) with a Fastify 5 API, a BullMQ worker, a React 19 + Vite SPA and a shared
Zod contracts package, plus an MCP server packaged as a Claude extension (33 tools, none that deletes). Platform state
lives in an RDS PostgreSQL 17 with **RLS (FORCE) and three database roles**; ElastiCache (Valkey engine, Redis protocol,
TLS + AUTH, `noeviction`) holds the result cache and queues. Reads go through **datasets**, the only place SQL lives,
over Snowflake (official driver, key pair; dbt marts and model outputs), operational Postgres (read-only pool), Google
Sheets (service account) and the canonical view of manually entered data; declared parameters become driver bindings,
results are cached with a per-dataset TTL and the "last good result" is served, flagged, when the source fails or the
last background refresh failed. Authorization runs through a single fail-closed `pode()` (404 instead of 403), with RLS
as a second line; Google OIDC + PKCE login with pre-registration; personal API tokens of two kinds, each with its own
closed route list; source secrets in AES-256-GCM. The worker rewarms the cache, keeps audit partitions, sends Slack
reminders and metric alerts and empties a 30-day trash. Runs on EKS (dedicated Karpenter NodePool, HPA 2–4) with
in-house Helm charts, migration and catalog Jobs before rollout, and continuous deployment from `main`: six-job CI + SDD
pipeline, merge queue, image promotion in ECR, `image.revision` bump and Argo CD. SPA on S3 + CloudFront. Infrastructure
provisioned by an idempotent Bash runbook; CloudWatch → SNS → Slack alarms.

🇧🇷 Monorepo TypeScript (Node 24, npm workspaces) com API Fastify 5, worker BullMQ, SPA React 19 + Vite e um pacote de
contratos Zod compartilhado, mais um servidor MCP empacotado como extensão do Claude (33 ferramentas, nenhuma que
apague). O estado da plataforma vive num RDS PostgreSQL 17 com **RLS (FORCE) e três papéis de banco**; o ElastiCache
(motor Valkey, protocolo Redis, TLS + AUTH, `noeviction`) guarda cache de resultado e filas. Leitura por **datasets**,
o único lugar com SQL, sobre Snowflake (driver oficial, par de chaves; marts do dbt e saídas dos modelos), Postgres
operacionais (pool somente leitura), Google Sheets (conta de serviço) e a view canônica do dado digitado; parâmetros
declarados viram ligação do driver, o resultado é cacheado com TTL por dataset e o "último resultado bom" é servido,
marcado, quando a fonte falha ou quando a última atualização de fundo falhou. Autorização por um único `pode()`
fail-closed (404 em vez de 403), com RLS como segunda linha; login Google OIDC + PKCE com cadastro prévio; tokens
pessoais de API de dois tipos, cada um com a sua lista fechada de rotas; segredos de fonte em AES-256-GCM. O worker
reaquece o cache, mantém as partições da auditoria, manda lembretes e alertas por métrica no Slack e esvazia uma
lixeira de 30 dias. Roda em EKS (NodePool dedicado do Karpenter, HPA 2–4) com charts Helm próprios, Jobs de migration e
de catálogo antes do rollout, e deploy contínuo pela `main`: CI de seis jobs + esteira SDD, fila de merge, promoção da
imagem no ECR, bump do `image.revision` e Argo CD. SPA em S3 + CloudFront. Infra provisionada por runbook Bash
idempotente; alarmes CloudWatch → SNS → Slack.

### Architecture · Arquitetura completa

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph USR["Users and channels   "]
        BR["Browser (company staff)"]
        CL["Claude Desktop, Cowork, Code: MCP extension (33 tools) + personal token"]
        SL["Slack: reminders and metric alerts"]
    end
    subgraph EDGE["Edge   "]
        R53["Route 53 child zones"]
        CF["CloudFront + OAC, TLS 1.2, HTTP/3, HSTS"]
        S3SPA[("S3: React SPA")]
    end
    subgraph APP["Application on EKS   "]
        ING["Ingress NGINX, cert-manager, external-dns"]
        API["Fastify 5 API, HPA 2-4, PDB, pode() + exige()"]
        WRK["BullMQ worker: cache rewarm, partitions, reminders, alerts, trash"]
        JOBS["Migration and catalog Jobs (pre-rollout)"]
    end
    subgraph SEC["Security and identity   "]
        GOO["Google OIDC, PKCE, corporate domain"]
        VAULT["Vault + External Secrets"]
        SSM["SSM Parameter Store"]
        IRSA["IRSA, no long-lived keys"]
    end
    subgraph DATA["Platform data   "]
        RDS[("RDS PostgreSQL 17: RLS FORCE, 3 roles, partitioned audit, 30-day trash")]
        RED[("ElastiCache Valkey: cache + queues")]
        S3D[("S3: images, exports")]
    end
    subgraph SRC["Sources and AI   "]
        SF[("Snowflake: dbt marts and model outputs, read-only")]
        OP[("Operational Postgres, read-only")]
        GS["Google Sheets (service account)"]
        LLM["Anthropic, OpenAI, Gemini help agent"]
    end
    subgraph CICD["Delivery   "]
        GHA["GitHub Actions: 6-job CI + SDD + merge queue"]
        ECR[("ECR")]
        ARGO["Argo CD ApplicationSets"]
    end
    subgraph OBS["Observability   "]
        CW["CloudWatch alarms: RDS, Redis, pods, 5xx"]
        SNS["SNS, formatter, Slack thread per alert"]
    end

    USR -->|"HTTPS"| EDGE
    EDGE -->|"/api"| APP
    SEC -.->|"identity and secrets"| APP
    APP <-->|"state, cache, queues"| DATA
    APP -->|"datasets and help agent"| SRC
    CICD -->|"GitOps"| APP
    APP -.->|"metrics"| OBS

    class BR,SL canal
    class CL,LLM ia
    class R53,CF,ING,GHA,ARGO,ECR infra
    class S3SPA,RDS,RED,S3D,SF,OP dados
    class API destaque
    class WRK,JOBS app
    class GOO,VAULT,SSM,IRSA seg
    class GS ext
    class CW,SNS obs
    style USR fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style EDGE fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style APP fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style SEC fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style DATA fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style SRC fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    style CICD fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style OBS fill:#F0FDFA,stroke:#0D9488,stroke-width:1.5px,color:#134E4A
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

> [!TIP]
> Detailed diagram: on GitHub, hover over it to use the zoom and pan controls.
> 🇧🇷 Diagrama detalhado: no GitHub, passe o mouse sobre ele para usar os controles de zoom e de movimento.

### Main pipeline · Pipeline principal

The path of a read, from a click on a dashboard block to a number with a freshness badge: the access decision comes
first, SQL lives only in the dataset, the cache is keyed by dataset and parameters, and a source failure returns the
last good result, flagged as stale. The freshness badge also covers the cache: when the latest background refresh of
that key failed, the cached result is served with the time of that refresh, so the badge always reflects the real age
of the number.

🇧🇷 O caminho de uma leitura, do clique no bloco do painel até o número com selo de frescor: a decisão de acesso vem
antes de tudo, o SQL mora só no dataset, o cache é por dataset e parâmetros, e a falha da fonte devolve o último
resultado bom, marcado como desatualizado. O selo de frescor também cobre o cache: quando a última atualização de fundo
daquela chave falhou, o resultado em cache sai com a hora dessa atualização, e o selo mostra sempre a idade real do
número.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    clk(["Click on a dashboard block"]) --> api["API receives filter values only"]
    api --> acl{"pode() view the block's dashboard?"}
    acl -->|"no"| nf["404 + denial audited"]
    acl -->|"yes"| ds["Dataset: declared SQL and parameters"]
    ds --> val["Validate filters against parameters"]
    val --> cache{"Cache hit?"}
    cache -->|"hot"| chk{"Did the last refresh of this key fail?"}
    chk -->|"no"| aud
    chk -->|"yes, flagged as stale"| aud
    cache -->|"cold"| src[("Source: Snowflake, Postgres, Sheets or entered-data view")]
    src -->|"success"| grava["Write cache with TTL and last good result"]
    src -->|"failure"| ubom[("Last good result in Postgres")]
    grava --> aud["Read audited"]
    ubom -->|"flagged as stale"| aud
    aud --> resp(["Number with source, date and owner"])

    class clk,resp canal
    class api,val,grava app
    class acl seg
    class nf ext
    class ds destaque
    class cache,chk infra
    class src,ubom dados
    class aud obs
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Stack · Stack

| Layer · Camada | Technologies · Tecnologias | Purpose · Para quê |
|---|---|---|
| Frontend | React 19, Vite, TanStack Query, React Router 7, react-grid-layout, Zod | SPA with a 24-column grid dashboard editor, cached server state and shared validation<br>🇧🇷 SPA com editor de painel em grade de 24 colunas, estado de servidor com cache e validação compartilhada |
| API | Node 24, Fastify 5, Zod 4, pino, Helmet, rate limit, openid-client | validated HTTP contracts, OIDC authentication, centralized authorization, logs with secret redaction<br>🇧🇷 HTTP com contrato validado, autenticação OIDC, autorização centralizada, logs com redação de segredo |
| Background processing<br>🇧🇷 Processamento de fundo | BullMQ 6, ioredis | cache rewarm, audit retention, Slack reminders and metric alerts, trash cleanup, with idempotent scheduling<br>🇧🇷 reaquecimento de cache, retenção da auditoria, lembretes e alertas por métrica no Slack, limpeza da lixeira, com agendamento idempotente |
| Platform data<br>🇧🇷 Dados da plataforma | PostgreSQL 17 (RDS), `pg`, node-pg-migrate, RLS | configuration, versioned data entry, permissions, audit and the 30-day trash; second line of defense in the database<br>🇧🇷 configuração, coleta versionada, permissões, auditoria e a lixeira de 30 dias; segunda linha de defesa no banco |
| Cache | ElastiCache (Valkey engine, Redis protocol) | dataset results by version and parameters<br>🇧🇷 resultado de dataset por versão e parâmetros |
| Sources<br>🇧🇷 Fontes | snowflake-sdk (key pair), read-only `pg` pool, Google Sheets API | on-demand reads of dbt marts and model outputs, no copy of business data<br>🇧🇷 leitura sob demanda de marts do dbt e de saídas dos modelos, sem cópia do dado de negócio |
| Messaging<br>🇧🇷 Mensageria | Slack Web API (bot credential stored encrypted) | one reminder per person per business day; metric alerts and weekly summary to a team channel<br>🇧🇷 um lembrete por pessoa por dia útil; alertas por métrica e resumo semanal num canal do time |
| AI<br>🇧🇷 IA | Anthropic SDK, OpenAI and Gemini over HTTP, Model Context Protocol (`.mcpb`) | help agent over the manuals; Claude building dashboards and setting up data collection with a restricted token<br>🇧🇷 agente de ajuda sobre os manuais; Claude montando painéis e ligando coletas com token restrito |
| Contracts<br>🇧🇷 Contratos | shared Zod package | one type definition for backend, frontend and MCP<br>🇧🇷 uma definição de tipos para backend, frontend e MCP |
| Infrastructure<br>🇧🇷 Infraestrutura | AWS EKS, RDS, ElastiCache, S3, CloudFront, ACM, Route 53, IAM (OIDC and IRSA), SSM, SNS, CloudWatch, AWS Backup | dedicated hosting with a private network down to the databases<br>🇧🇷 hospedagem dedicada ao projeto, com rede privada até os bancos |
| Delivery<br>🇧🇷 Entrega | GitHub Actions, ECR, Helm, Argo CD, External Secrets, Vault | continuous GitOps deployment, secrets outside the repository<br>🇧🇷 deploy contínuo por GitOps, segredos fora do repositório |
| Quality<br>🇧🇷 Qualidade | Vitest, Testing Library, ESLint, actionlint, Python gate scripts, Husky | unit and live tests, rigor ratchet, SDD pipeline<br>🇧🇷 testes unitários e ao vivo, catraca de rigor, esteira SDD |

### Engineering highlights · Destaques de engenharia

- **SQL only in the dataset → the browser never sends a query → cache shared across blocks and people, query auditing in one place, and filter-based SQL injection closed at the source.** Declared parameters become driver bindings; a CI scan fails interpolation.<br>🇧🇷 **SQL só no dataset → o navegador nunca manda consulta → cache reaproveitado entre blocos e pessoas, auditoria de consulta num ponto e SQL injection por filtro fechada na origem.** Parâmetros declarados viram ligação do driver; uma varredura no CI reprova interpolação.
- **Last good result in Postgres → source failure becomes visible information → managers keep seeing the number, stamped with its date, instead of an error.**<br>🇧🇷 **Último resultado bom no Postgres → a falha da fonte vira informação visível → o gestor continua vendo o número, marcado com a data, em vez de um erro.**
- **A single fail-closed `pode()`, decided before loading the object → no side path and no existence oracle → "does not exist" and "cannot see" return the same 404**, and a database failure becomes 503, never access.<br>🇧🇷 **Um `pode()` fail-closed, decidido antes de carregar o objeto → sem caminho lateral e sem oráculo de existência → "não existe" e "não pode ver" dão o mesmo 404**, e a falha do banco vira 503, nunca acesso.
- **RLS with FORCE and an application role without `BYPASSRLS` → a forgotten new route still hits the database guard → deliberate redundancy**, proven by a suite that connects with the real roles (a superuser bypasses RLS even with FORCE).<br>🇧🇷 **RLS com FORCE e papel de aplicação sem `BYPASSRLS` → rota nova esquecida ainda esbarra no banco → redundância deliberada**, provada por suíte que conecta com os papéis reais (superusuário ignora RLS mesmo com FORCE).
- **Entered data is never overwritten → version N+1 with atomic approval and idempotency → "why did this number change after the meeting?" has an answer**, and a canonical view brings entered data to dashboards through the same path as the warehouse.<br>🇧🇷 **Dado digitado nunca sobrescreve → versão N+1 com aprovação atômica e idempotência → a pergunta "por que esse número mudou depois da reunião" tem resposta**, e a view canônica faz o digitado chegar ao painel pelo mesmo caminho do warehouse.
- **Helm charts written from scratch with migration and catalog Jobs before rollout → every values key must have an effect → migrations run in a pre-rollout Job bound to the project's own account, a test fails any values key no template reads** and `/readyz` fails on pending migrations, so a release only takes traffic with the schema it expects.<br>🇧🇷 **Charts Helm escritos do zero com Jobs de migration e de catálogo antes do rollout → toda chave de values precisa ter efeito → as migrations rodam num Job pré-rollout ligado à conta do próprio projeto, um teste reprova chave de values que nenhum template lê** e o `/readyz` reprova migration pendente, para uma versão só receber tráfego com o schema que espera.
- **Image promotion instead of rebuild → the merge queue pushes `ci-<sha>` and CD only copies the manifest → build removed from the deploy critical path**; the SPA is published only after the API answers the new revision 5 times.<br>🇧🇷 **Promoção de imagem em vez de rebuild → a fila de merge sobe `ci-<sha>` e o CD só copia o manifesto → o build saiu do caminho crítico do deploy**; a SPA só é publicada depois de a API responder a revisão nova 5 vezes.
- **Guarantees as tests → every inherited lesson became a mechanism that fails the build → scans fail interpolated SQL, unguarded routes, dead env vars and menu items without a screen, and each scan is validated in reverse (inject the defect, watch it fail)**; the same approach later turned the dataviz rules (first screen answers the tab's question, at most 6 blocks in view, tables capped at 6 columns and 12 rows) into catalog gates with a ratchet that only tightens.<br>🇧🇷 **Garantias como teste → cada lição herdada ganhou um mecanismo que falha o build → as varreduras reprovam SQL interpolado, rota sem guard, env morta e item de menu sem tela, e cada varredura é validada ao contrário (introduzir o defeito e ver o teste falhar)**; o mesmo caminho depois transformou as regras de dataviz (a primeira tela responde à pergunta da aba, no máximo 6 blocos à vista, tabela com até 6 colunas e 12 linhas) em gates do catálogo, com catraca que só aperta.
- **Calculated rewarm → a 15-min cache with an 80% cutoff leaves a 3-min window → worker every 2 min, with a test that redoes the math**; daily refreshes concentrated in one window so the warehouse stays up as little as possible, and a slice that fails waits before retrying instead of hitting the source every round.<br>🇧🇷 **Reaquecimento calculado → cache de 15 min com corte em 80% deixa janela de 3 min → worker a cada 2 min, com teste que refaz a conta**; diários concentrados numa janela para o warehouse ficar ligado o mínimo, e o recorte que falha espera antes de tentar de novo, em vez de bater na fonte a cada rodada.
- **Trash as a snapshot table, not a `deleted_at` column → no read path had to change → a deleted dashboard, block, dataset or KPI is restored with the same id for 30 days**; the snapshot is written in the same transaction as the delete, restore re-checks `pode()` and is race-safe, and an hourly job empties what expired.<br>🇧🇷 **Lixeira como tabela de fotos, não como coluna `excluido_em` → nenhuma leitura precisou mudar → painel, bloco, dataset ou KPI excluído volta com o mesmo id por 30 dias**; a foto é gravada na mesma transação do DELETE, restaurar passa de novo pelo `pode()` e é seguro contra corrida, e um job de hora em hora esvazia o que venceu.
- **Infrastructure as an idempotent runbook with `check | apply | status` → re-running converges state → the same tool provisioned the new account during the migration.**<br>🇧🇷 **Infra por runbook idempotente com `check | apply | status` → reexecutar converge o estado → a mesma ferramenta provisionou a conta nova na migração.**
- **IRSA and OIDC instead of IAM keys; AES-256-GCM with associated data for source credentials → no long-lived credential in any vault or repository.**<br>🇧🇷 **IRSA e OIDC em vez de chaves IAM; AES-256-GCM com dado associado para credenciais de fonte → nenhuma credencial de longa duração em cofre ou repositório.**

### Technical figures · Números técnicos

| Metric · Métrica | Value · Valor (November 2026 · novembro de 2026) |
|---|---|
| Platform tables and views<br>🇧🇷 Tabelas e views da plataforma | 34 tables (plus the audit escape partition), 2 views, all documented by tests<br>🇧🇷 34 tabelas (mais a partição de escape da auditoria), 2 views, todas documentadas por teste |
| Datasets in the Git catalog<br>🇧🇷 Datasets no catálogo em Git | ~500 (YAML + SQL) |
| Dashboards in the catalog<br>🇧🇷 Painéis no catálogo | 23 in 6 workspaces, ~115 tabs; up to 20 tabs per dashboard<br>🇧🇷 23 em 6 workspaces, ~115 abas; até 20 abas por painel |
| Migrations | ~150 (numbered and, since November, UTC-stamped)<br>🇧🇷 ~150 (numeradas e, desde novembro, com carimbo UTC) |
| Test files<br>🇧🇷 Arquivos de teste | ~635 |
| Archived change specs<br>🇧🇷 Especificações de mudança arquivadas | ~590; 19 capabilities with a living spec<br>🇧🇷 ~590; 19 capacidades com spec viva |
| MCP server tools<br>🇧🇷 Ferramentas do servidor MCP | 33 (17 read, 5 create, 11 change, none deletes)<br>🇧🇷 33 (17 de leitura, 5 que criam, 11 que mudam, nenhuma que apague) |
| API | HPA 2–4 replicas, 100m/192 MiB request, 800m/512 MiB limit<br>🇧🇷 HPA 2–4 réplicas, 100m/192 MiB de request, 800m/512 MiB de limite |
| Worker | 2 replicas, concurrency 1 per queue, 5 queues<br>🇧🇷 2 réplicas, concorrência 1 por fila, 5 filas |
| Node<br>🇧🇷 Nó | 1 `t3a.medium` on-demand in a dedicated Karpenter NodePool; ~5% CPU, ~30% reserved<br>🇧🇷 1 `t3a.medium` on-demand num NodePool dedicado do Karpenter; CPU ~5%, ~30% reservado |
| Database<br>🇧🇷 Banco | RDS `db.t4g.small` Single-AZ sized by measured usage, gp3 20→200 GB, 7-day automated backups + 35-day AWS Backup; ~5% CPU (November)<br>🇧🇷 RDS `db.t4g.small` Single-AZ dimensionado pelo uso medido, gp3 20→200 GB, backup automático de 7 dias + AWS Backup de 35 dias; CPU ~5% (novembro) |
| Cache and queues<br>🇧🇷 Cache e filas | ElastiCache Valkey `cache.t4g.micro`, ~3% memory used<br>🇧🇷 ElastiCache Valkey `cache.t4g.micro`, uso de memória ~3% |
| Cache | 15-min default TTL; hours for daily series; default cap of 20k rows per dataset<br>🇧🇷 TTL padrão de 15 min; horas para séries diárias; teto padrão de 20 mil linhas por dataset |
| Deploy | parallel CI jobs; Argo CD picks up the bump in ~1 to ~10 min (26 deploys measured)<br>🇧🇷 CI em jobs paralelos; Argo CD vê o bump entre ~1 e ~10 min (26 deploys medidos) |

### Challenges solved · Desafios resolvidos

1. **AWS account migration without changing a single setting.** Normalized inventory, field-by-field diff with an allow-list of differences, two restore rehearsals, a temporary KMS key to copy an encrypted snapshot across accounts, names in child DNS zones and an Argo CD freeze that would not trigger the cascading finalizer. The planned cutover window closed in under 2 hours (data restored and verified in 28 minutes, then the hosts swapped in the vault), and the old account was decommissioned the same day with snapshots retained.<br>🇧🇷 **Migração de conta AWS sem mudar nenhuma configuração.** Inventário normalizado, diff campo a campo com lista de diferenças permitidas, dois ensaios de restauração, chave KMS temporária para copiar snapshot cifrado entre contas, nomes em zonas DNS filhas e um congelamento do Argo CD que não disparasse o finalizer em cascata. A janela de cutover planejada fechou em menos de 2 horas (dados restaurados e conferidos em 28 minutos, depois a troca dos hosts no cofre), e a conta antiga foi descomissionada no mesmo dia, com snapshots guardados.
2. **Row-level security that holds for every role, including data loads.** A superuser bypasses RLS even with FORCE, and reads outside the identity-scoped transaction return zero rows by design. Solution: owner loads with explicit `NO FORCE` and FORCE restored after the last reading step, with a self-check at the end; every read on a policy table runs "as the user"; RLS suites connect with the real, unprivileged roles; a scan fails raw queries on RLS tables. Result: the database guard behaves the same in tests, in the migration Job and in production.<br>🇧🇷 **Row-level security que vale para todo papel, inclusive nas cargas de dados.** Superusuário ignora RLS mesmo com FORCE, e leitura fora da transação com identidade volta zero linhas por desenho. Solução: carga do dono com `NO FORCE` explícito e FORCE devolvido depois do último passo que lê, com auto-conferência no fim; toda leitura de tabela com policy roda "como usuário"; as suítes de RLS conectam com os papéis reais, sem privilégio; uma varredura reprova consulta crua sobre tabela com RLS. Resultado: a guarda do banco se comporta igual no teste, no Job de migration e em produção.
3. **CI trust with GitHub's immutable subject claims.** With *immutable subject claims*, GitHub issues the OIDC `sub` with numeric organization and repository IDs, a format different from the one in most documentation. The provisioning runbook asks GitHub which format is active, accepts both and **updates** the trust policy when the role already exists, so re-running always converges.<br>🇧🇷 **Confiança do CI com os *immutable subject claims* do GitHub.** Com *immutable subject claims*, o GitHub emite o `sub` do OIDC com os IDs numéricos da organização e do repositório, formato diferente do da maior parte da documentação. O runbook de provisionamento pergunta ao GitHub qual formato vale, aceita os dois e **atualiza** a política de confiança quando a role já existe, para reexecutar sempre convergir.
4. **Shared account capacity on a node image rollout.** A scheduled AMI rotation of the cluster nodes ran into the account's on-demand vCPU quota, which is shared by every project in the account. Solution: a quota increase with AWS and a runbook procedure that checks the quota and the Karpenter NodeClaims before each rotation. Result: node rotations proceed with known headroom, on a dedicated NodePool whose cost is fully attributable.<br>🇧🇷 **Capacidade compartilhada da conta na troca de imagem dos nós.** A troca programada de AMI dos nós do cluster esbarrou na cota de vCPU on-demand da conta, compartilhada por todos os projetos dela. Solução: aumento de cota junto à AWS e um procedimento no runbook que confere a cota e os NodeClaims do Karpenter antes de cada rotação. Resultado: as rotações de nó acontecem com folga conhecida, num NodePool dedicado com custo inteiramente atribuível.

## Full documentation · Documentação completa

| Document · Documento | What the specialist finds · O que o especialista encontra |
|---|---|
| [01 — Visão geral e escopo](docs/01-visao-geral-e-escopo.md) | Problem, audience, goals, MVP scope (in and out), completion criteria, non-functional requirements and risks<br>🇧🇷 problema, público, objetivos, escopo do MVP (dentro e fora), critérios de conclusão, requisitos não funcionais e riscos |
| [02 — Arquitetura](docs/02-arquitetura.md) | Context, components, read, write and login sequences, delivery flow, deployment and structural decisions<br>🇧🇷 contexto, componentes, sequência de leitura, escrita e login, fluxo de entrega, implantação e decisões estruturais |
| [03 — Funcionalidades](docs/03-funcionalidades.md) | Screens, backend modules and routes, workers, Jobs, help agent, MCP, the Git catalog and the model-health dashboards<br>🇧🇷 telas, módulos e rotas do backend, workers, Jobs, agente de ajuda, MCP, catálogo em Git e os painéis de saúde dos modelos |
| [04 — Dados e integrações](docs/04-dados-e-integracoes.md) | Data model, the path of an entered number, external sources and their engineering details, cache and warehouse cost, LGPD<br>🇧🇷 modelo de dados, caminho do número digitado, fontes externas e seus detalhes de engenharia, cache e custo do warehouse, LGPD |
| [05 — Infraestrutura e deploy](docs/05-infraestrutura-e-deploy.md) | AWS services and configuration, Kubernetes, Helm charts, provisioning runbook, CI/CD and cost optimization techniques<br>🇧🇷 serviços AWS com configuração, Kubernetes, charts Helm, runbook de provisionamento, CI/CD e técnicas de otimização de custo |
| [06 — Segurança e privacidade](docs/06-seguranca-e-privacidade.md) | Authentication, authorization, RLS, safe querying, secrets, network, audit and threats addressed<br>🇧🇷 autenticação, autorização, RLS, consulta segura, segredos, rede, auditoria e ameaças tratadas |
| [07 — Observabilidade e operação](docs/07-observabilidade-e-operacao.md) | Signals, alarms by severity, backup, runbook and procedures, task queue<br>🇧🇷 sinais, alarmes por gravidade, backup, runbook e procedimentos, fila de tarefas |
| [08 — Qualidade e engenharia](docs/08-qualidade-e-engenharia.md) | Automated guarantees, live tests, CI, constitution, risk scale, SDD gates, migrations<br>🇧🇷 garantias automáticas, testes ao vivo, CI, constituição, régua de risco, gates SDD, migrations |
| [09 — Decisões e aprendizados](docs/09-decisoes-e-aprendizados.md) | ADRs, what execution changed, engineering challenges solved, lessons and next steps<br>🇧🇷 ADRs, o que a execução mudou, desafios de engenharia resolvidos, lições e próximos passos |
| [10 — Migração de conta AWS](docs/10-migracao-de-conta-aws.md) | Mandate, rules, stages E0–E8, minute-by-minute cutover, tooling and risks<br>🇧🇷 mandato, regras, etapas E0–E8, cutover minuto a minuto, ferramentas e riscos |
| [11 — Plano de reaproveitamento](docs/11-plano-de-reaproveitamento.md) | What came from the sibling project, what was dropped and why, and the 40 lessons turned into mechanisms<br>🇧🇷 o que veio do projeto irmão, o que foi descartado e por quê, e as 40 lições transformadas em mecanismo |

<!-- portfolio:rodape:inicio -->

---

<div align="center">

## Keep exploring · Continue navegando

<a href="https://github.com/quintela-bruno/descoflow-atendimento-omnichannel-ia">⬅️ 💬 <b>DescoFlow</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno">🏠 <b>Full portfolio · Portfólio completo</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/">💼 <b>LinkedIn</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno/zespot-crm-e-analytics"><b>Zé Spot</b> 🎯 ➡️</a>

</div>

| 🚀 **Product platforms**<br>🇧🇷 Plataformas de produto | 📊 **Data, BI and governance**<br>🇧🇷 Dados, BI e governança | ⚙️ **Automation and infrastructure**<br>🇧🇷 Automação e infraestrutura | 🤖 **Applied AI and agents**<br>🇧🇷 IA aplicada e agentes |
|:--|:--|:--|:--|
| [💬 DescoFlow](https://github.com/quintela-bruno/descoflow-atendimento-omnichannel-ia) | [🗄️ Dataverse](https://github.com/quintela-bruno/dataverse-plataforma-de-dados) | [☸️ n8n no Amazon EKS](https://github.com/quintela-bruno/n8n-queue-mode-eks) | [📣 HQ Agents](https://github.com/quintela-bruno/agentes-marketing-social) |
| 📍 **📈 Desco Business** | [📊 CLI do Power BI](https://github.com/quintela-bruno/power-bi-cli-e-migracao) | [⚡ Catálogo de automações n8n](https://github.com/quintela-bruno/n8n-automacoes-catalogo) | [🔎 Auditoria SEO, GEO e AEO](https://github.com/quintela-bruno/agentes-auditoria-seo-geo-aeo) |
| [🎯 Zé Spot](https://github.com/quintela-bruno/zespot-crm-e-analytics) | [💸 Lens](https://github.com/quintela-bruno/lens-finops-ia) | [✍️ Blog automático](https://github.com/quintela-bruno/n8n-blog-postagem-automatica) | [🧪 Matrix](https://github.com/quintela-bruno/matrix-simulacao-de-publico) |
| [📝 MeuCurri](https://github.com/quintela-bruno/meucurri-curriculo-com-ia) | [🔐 Automação LGPD](https://github.com/quintela-bruno/n8n-lgpd-anonimizacao) | [📱 Agente da Meta](https://github.com/quintela-bruno/meta-business-agente-operacional) | [🧠 AndreIA Analyst](https://github.com/quintela-bruno/andreia-analyst-extensao-chrome) |
| [🏆 Arena](https://github.com/quintela-bruno/arena-jogo-educacional) |   |   | [🎨 Brand kit para IA](https://github.com/quintela-bruno/brand-kit-design-system-para-ia) |

<p align="center"><sub>Portfolio documentation by Bruno Quintela · proprietary source code, publication authorized by the company · snapshot of Nov 2026<br>🇧🇷 Documentação de portfólio de Bruno Quintela · código-fonte proprietário, publicação autorizada pela empresa · retrato de nov/2026</sub></p>

<!-- portfolio:rodape:fim -->

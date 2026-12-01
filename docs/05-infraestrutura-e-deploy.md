# 05 — Infraestrutura e deploy

## Princípio: tudo exclusivo, nada compartilhado com o projeto irmão

A plataforma roda na AWS no mesmo padrão do projeto de atendimento do time (EKS, RDS, ElastiCache, S3 + CloudFront,
Vault), mas com **recursos novos e exclusivos**: banco, Redis, registro de imagens, buckets, distribuição,
certificado, papéis IAM, tópico de alerta e prefixo de fila próprios. Há um teste que reprova qualquer values do
Kubernetes apontando para recurso do outro projeto.

O que é infraestrutura da conta (VPC, sub-redes, Transit Gateway, cluster EKS, zona DNS-mãe, provedores OIDC) é
**referenciado, nunca alterado**.

Motivos da escolha de AWS em vez do PaaS sugerido no primeiro rascunho do escopo: os bancos operacionais e o cofre
de segredos da empresa já estão numa rede privada, KPI financeiro não deveria sair desse perímetro, e o time já
operava EKS e GitOps — uma segunda plataforma de deploy seria um segundo runbook.

## Serviços e configuração

| Serviço | Configuração | Por quê |
|---|---|---|
| **RDS PostgreSQL 17** | `db.t4g.small` **Single-AZ**, gp3 de 20 GB com autoscaling até 200 GB (3000 IOPS), cifrado com a chave gerenciada da AWS, TLS obrigatório, sem acesso público, deletion protection, backup automático de 7 dias + AWS Backup diário de 35 dias, Performance Insights de 7 dias, log de consultas acima de 1 s, `pg_stat_statements` | Dimensionado pelo uso medido (CPU perto de 5%, poucas escritas por segundo), com recuperação garantida pelos dois backups. Senha master gerenciada pelo Secrets Manager: nunca passa por linha de comando |
| **ElastiCache** | `cache.t4g.micro`, 1 nó, TLS em trânsito e em repouso, AUTH token, snapshot de 1 dia, `maxmemory-policy=noeviction`. Nasceu com o motor Redis 7.1 e passou ao **Valkey** (compatível com o protocolo Redis) em novembro de 2026 | `noeviction` é exigência do BullMQ: a fila não pode ter job descartado por pressão de memória. O uso medido é de poucos por cento de memória; a troca de motor reduziu o custo sem mudar uma linha do cliente |
| **ECR** | Repositório próprio, criptografia AES256, ciclo de vida de 50 imagens | A vigilância de vulnerabilidades das dependências fica com o Dependabot, com correção por PR que passa pelos gates |
| **S3** | Dois buckets privados com SSE-S3: SPA (leitura só pelo OAC do CloudFront, escrita só pela role do CI) e dados (imagens e exportações, que expiram em 30 dias) | Menor privilégio por bucket |
| **CloudFront** | Origem S3 via OAC, 403/404 → `index.html` (SPA), HTTPS forçado, HTTP/2 e HTTP/3, IPv6, TLS 1.2, cabeçalhos de segurança (HSTS, nosniff, frame DENY, referrer policy) | |
| **ACM** | Certificado próprio da SPA, validado por DNS | Evita depender do wildcard compartilhado |
| **Route53** | Os dois nomes do projeto em **zonas filhas próprias**, delegadas pela zona-mãe da área de dados | O projeto tem autoridade sobre os próprios nomes sem tocar registro de outro projeto |
| **IAM** | Role do CI por OIDC do GitHub, restrita ao repositório (push no ECR do projeto, sync no bucket da SPA, invalidação da distribuição); role dos pods por **IRSA** (bucket de dados e envio de e-mail) | Sem chave de longa duração em lugar nenhum |
| **SSM Parameter Store** | Senhas dos três papéis do banco, token do Redis, segredo do JWT e chave de cifragem, gerados com `openssl` direto no SSM | Nunca impressos no terminal |
| **SNS + CloudWatch** | Tópico de alertas do projeto e alarmes de RDS, Redis, pods, 5xx e certificado | Ver [07 — Observabilidade e operação](07-observabilidade-e-operacao.md) |
| **Vault + External Secrets** | Os segredos da aplicação chegam ao pod por ExternalSecret; os segredos de **fontes de dado** não vão ao Vault, ficam cifrados no banco | |

## Kubernetes

Topologia de implantação em produção:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    usr(["Pessoas da empresa e Claude (MCP)"])
    subgraph k_borda["Borda   "]
        r53["Route53: zonas filhas do projeto"]
        cf["CloudFront + OAC, TLS 1.2, HSTS"]
        s3spa[("S3: SPA")]
    end
    subgraph k_eks["Cluster EKS, namespace do projeto   "]
        ing["Ingress NGINX: 50 conexões, corpo até 2 MB"]
        subgraph k_np["NodePool dedicado do Karpenter: 1 x t3a.medium on-demand   "]
            api["API: HPA 2 a 4, PDB, prontidão em /readyz"]
            wrk["Worker: 2 réplicas, PDB"]
            jm["Job de migrations (hook -10, papel dono)"]
            jc["Job do catálogo (hook -5)"]
        end
        eso["External Secrets"]
    end
    subgraph k_vpcdb["VPC de bancos, sub-redes privadas em 2 AZs   "]
        rds[("RDS PostgreSQL 17 Single-AZ")]
        red[("ElastiCache Valkey, TLS + AUTH")]
    end
    s3d[("S3: imagens e exportações (30 dias)")]
    vault["Vault corporativo"]
    irsa["IRSA: role dos pods"]
    cw["CloudWatch + SNS"]

    usr --> r53
    r53 --> cf --> s3spa
    r53 --> ing --> api
    jm --> jc -->|"depois, rollout"| api
    api & wrk -->|"Transit Gateway"| rds
    api & wrk --> red
    irsa --> api
    api --> s3d
    vault --> eso --> api & wrk
    rds & red & api --> cw

    class usr canal
    class r53,cf,ing infra
    class s3spa,s3d,rds,red dados
    class api,wrk,jm,jc app
    class eso,vault,irsa seg
    class cw obs
    style k_borda fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style k_eks fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style k_np fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style k_vpcdb fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
```

| Item | API | Worker |
|---|---|---|
| Réplicas | HPA de 2 a 4, alvo de 80% de CPU e memória | 2 fixas |
| Requests / limits | 100m e 192 MiB / 800m e 512 MiB | 100m e 256 MiB / 500m e 512 MiB |
| PDB | `maxUnavailable: 1` | `maxUnavailable: 1` |
| Rollout | `maxSurge: 25%`, `maxUnavailable: 0` | `maxUnavailable: 0` |
| Probes | prontidão em `/readyz` (5 s), vivacidade em `/healthz` (10 s) | — |
| Nó | NodePool **dedicado** do projeto no Karpenter (um `t3a.medium` on-demand, com rótulo e taint próprios) | idem |

Decisões que cada número carrega:

- **Piso de duas réplicas.** Com uma só, a rotação de um nó deixa a API sem resposta, e o autoescalador pede a
  segunda réplica justamente quando não há CPU reservável. Com PDB `maxUnavailable: 1`, uma réplica também travaria
  todo drain de nó para sempre.
- **Limite de CPU bem acima do pedido.** A carga é de rajadas curtas sobre uma média baixa; um limite alto absorve a
  rajada sem estrangulamento de CPU e não reserva recurso (padrão medido no projeto irmão).
- **Vivacidade em `/healthz`, que não consulta nada.** Apontá-la para `/readyz` faria o Kubernetes matar o processo
  num soluço do banco, trocando uma indisponibilidade curta por um ciclo de reinícios.
- **`/readyz` reprova se sobrar migration pendente.** Se o Job falhar, o pod não recebe tráfego em vez de responder
  500 ao usuário.
- **NodePool dedicado (novembro de 2026).** Antes os pods dividiam um pool com outros projetos; a decisão de
  servidores separados por projeto faz o custo do nó ser atribuível. A política de admissão do cluster recusa pod
  do namespace sem o `nodeSelector` certo. O nó leva a mesma tag de aplicação dos outros recursos, e o custo do
  projeto passou a sair inteiro do Cost Explorer, sem rateio por réplica. Os pods pedem cerca de 0,6 vCPU e 1,1 GiB e
  cabem num nó, que roda perto de 5% de CPU com 30% reservado.
- **Cota de vCPU também é capacidade.** Em novembro de 2026 a troca programada de AMI dos nós esbarrou na cota de
  vCPU on-demand da conta, compartilhada por todos os projetos dela. A solução combinou aumento de cota junto à AWS e
  um procedimento no runbook que confere a cota e os NodeClaims antes de cada rotação de nós.
- Ingress NGINX com limite de 50 conexões e corpo máximo de 2 MB (a API recebe filtros e formulários, não arquivos);
  TLS por cert-manager e DNS por external-dns, derivados do próprio Ingress.

## Charts Helm escritos do zero

A primeira ideia era adaptar o chart do projeto irmão. A leitura dos templates mostrou que as chaves de migrations e
de rollout daquele chart não tinham template correspondente, e o Helm ignora chave que nenhum template lê sem acusar
nada. A escolha foi escrever os charts do zero, com testes que garantem que cada chave tenha efeito e que as
migrations rodem em Job apontado para a conta do próprio projeto.

Os dois charts do Desco Business (API e worker) implementam o que prometem:

| O que | Por quê |
|---|---|
| Job de migrations como hook de peso -10, com a conexão do papel **dono** | O Helm espera o Job antes de tocar no Deployment |
| Job do catálogo como hook de peso -5 | Escreve em tabelas que a migration pode ter acabado de criar; falhar aqui para o rollout, e a versão anterior continua no ar |
| Estratégia de rollout real | Sem o bloco, a plataforma fica sem réplica durante a implantação |
| Anotação `checksum/config` | Trocar uma env passa a ter efeito sem esperar o próximo deploy de código |
| Espalhamento por zona como `ScheduleAnyway` | A regra dura deixa réplica pendente para sempre quando só há nó elegível numa zona |
| Janela de estabilização antes de reduzir réplica | Sem ela, o próximo pico recomeça com cache frio |
| Seletor do PDB com discriminador de componente | Os pods dos Jobs têm os mesmos rótulos do Deployment; o discriminador mantém o PDB só sobre os pods da aplicação, e o **drain de nó** segue livre |

Um teste varre os **templates** (não os `values.yaml`) e reprova chave de override que nenhum template lê, para
nenhuma configuração herdada ficar sem efeito.

## Provisionamento: runbook idempotente

A infraestrutura AWS é criada por um script Bash idempotente com três modos:

| Modo | O que faz |
|---|---|
| `check` | Só leitura: confere a identidade, detecta colisão de nomes, imprime o plano e o custo estimado |
| `apply` | Pede a palavra de confirmação digitada; cria cada recurso **só se não existir**; rodar de novo depois de uma falha retoma de onde parou |
| `status` | Estado de RDS, Redis, CloudFront, ACM e IAM |

Em nove passos: security groups (ingresso só do CIDR do cluster) → subnet e parameter groups → segredos no SSM →
RDS → Redis → ECR e buckets → certificado, CloudFront e DNS → roles IAM → SNS e alarmes. Dimensionamento por
variável de ambiente (classe do banco, Multi-AZ, versão, tipo do Redis). O script aborta se a conta ativa não for a
esperada e aplica o mesmo conjunto de 13 tags de custo e governança em todo recurso.

Dois princípios do script:

- **Reexecutar converge, não só confirma.** Quando a role já existe, o script atualiza a política de confiança em vez
  de pular o passo.
- **A confiança da role do CI é montada a partir do GitHub.** Com *immutable subject claims* ligado, o GitHub emite o
  `sub` com os IDs numéricos da organização e do repositório, formato diferente do da maior parte da documentação. O
  script pergunta o formato ao GitHub e aceita os dois.

## CI/CD

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph PR["Pull request e fila de merge   "]
        V["validate<br/>npm ci, recusa .env, typecheck,<br/>lint e testes de contratos e backend"]
        FE["frontend<br/>typecheck, lint, testes, build"]
        MCP["mcp<br/>build, empacota .mcpb, fumaça"]
        IMG["imagem<br/>helm lint e template com values reais,<br/>build da imagem"]
        WF["workflows<br/>actionlint, testes dos gates,<br/>migration imutável"]
        DB["banco<br/>Postgres 17 e Redis 7 reais:<br/>replay de migrations, RLS, leitura,<br/>workers, MCP contra a API"]
        SDD["sdd<br/>spec, teste que falhou antes,<br/>régua, delta da spec viva,<br/>versão do MCP"]
        V & FE & MCP & IMG & WF & DB --> VER["veredito"]
    end
    VER --> Q["fila de merge<br/>(CI de novo, imagem ci-sha no ECR)"]
    SDD --> Q
    Q --> M["main"]
    M --> CD1["cd-main: chama o CI"]
    CD1 --> CD2["promove ci-sha para sha e latest<br/>(cópia de manifesto, sem rebuild)"]
    CD2 --> CD3["bump de image.revision<br/>(deploy key, único bypass do ruleset)"]
    CD3 --> AR["Argo CD: migrations → catálogo → rollout"]
    CD2 --> CD4["espera /healthz com o SHA novo<br/>5 vezes seguidas, teto de 20 min"]
    CD4 --> CD5["SPA: build Vite → S3 → invalidação"]

    class V,FE,MCP,IMG,WF,DB,SDD,VER,Q seg
    class M destaque
    class CD1,CD2,CD3,AR,CD4 infra
    class CD5 app
    style PR fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

| Peça | Detalhe |
|---|---|
| Ruleset da `main` | PR obrigatória, `veredito` e `sdd` obrigatórios, entrada pela fila de merge; auto-merge ligado na PR; o único bypass é a deploy key do bump de imagem |
| CI | Seis jobs em paralelo com `timeout-minutes`; push novo na PR cancela o CI anterior; o deploy **chama o CI** e só publica com todos os jobs verdes; o teto de tempo de cada job acompanha o tamanho da suíte (20 minutos no frontend) |
| Imagem | Multi-stage, usuário não root, a mesma imagem para API, worker e Jobs; `GIT_SHA` gravado na imagem e devolvido no `/healthz` |
| Promoção | A fila de merge sobe a imagem como `ci-<sha>`; o CD só copia o manifesto. O job de API caiu de cerca de 68 s de build para segundos |
| SPA | Publicada só depois de a API nova responder a revisão do deploy, para tela nova não chamar rota inexistente |
| Node | A versão vive no `.nvmrc` e um teste exige que Dockerfile, workflows e `engines` concordem: o perigo é o CI numa versão e a imagem noutra |
| MCP | Workflow próprio de release que publica o pacote `.mcpb` versionado. Desde novembro de 2026 um gate da esteira SDD reprova a PR que muda o que o MCP empacota (contratos de leitura e de blocos, ou o próprio servidor) sem subir a versão |
| Dependabot | Alertas ligados; correção por PR normal, que passa pelos gates |

Tempo medido em outubro de 2026: o que mais demora é o Argo CD perceber o commit do bump (polling), entre cerca de
1 e 10 minutos em 26 deploys.

## Ambientes

| Ambiente | Como |
|---|---|
| Local | Docker Compose com Postgres 17, Redis 7 e as migrations; a aplicação conecta como o papel **sem privilégio de dono**, para o RLS valer também em desenvolvimento; login local habilitado só aqui |
| Produção | Único ambiente na nuvem; `main` é produção |

A ausência de staging foi discutida no plano (custo pequeno, mas o dobro de pedidos à infraestrutura). A rede de
segurança escolhida foi o CI contra Postgres e Redis reais, a fila de merge e o replay incremental das migrations.

## Otimização de custo

O custo de infraestrutura ficou bem abaixo da média de mercado para uma ferramenta desse tipo. As técnicas usadas:

| Técnica | Onde | Efeito |
|---|---|---|
| Right-sizing com classes pequenas | RDS `db.t4g.small` e cache `cache.t4g.micro` (Graviton), NodePool com um `t3a.medium` | capacidade do tamanho do uso medido (CPU do banco perto de 5%, memória do cache em poucos por cento) |
| Configuração do tamanho do uso medido | RDS Single-AZ com backup automático de 7 dias e AWS Backup de 35 dias; cache no motor Valkey (novembro de 2026) | a configuração acompanha o uso real, sem mudança de código |
| Storage que cresce sob demanda | gp3 de 20 GB com autoscaling até 200 GB | paga-se pelo disco usado, sem provisionar o máximo desde o início |
| Requests baixos e limits altos | API com 100m de request e 800m de limit | a rajada é absorvida sem reservar CPU ociosa |
| Cache obrigatório na frente do warehouse | TTL por dataset e reaquecimento só do recorte padrão ([04](04-dados-e-integracoes.md)) | o warehouse não é consultado a cada abertura de painel |
| Janela diária concentrada | datasets diários juntos, 4 em paralelo | o warehouse liga uma vez e suspende em seguida, em vez de ficar ligado entre consultas espalhadas |
| Atribuição por tag | 13 tags de custo e governança em todo recurso, tag de consulta por dataset no Snowflake, NodePool dedicado com o nó etiquetado | o custo do projeto sai inteiro do Cost Explorer, sem rateio |
| Warehouse sem consulta repetida | o diário não reaquece antes da carga, fica no cache até a janela seguinte, e o recorte que falha espera antes de tentar de novo | o warehouse para de religar de madrugada para repetir a mesma consulta |
| Sem ambiente de staging | CI contra Postgres e Redis reais, fila de merge e replay das migrations como rede de segurança | um ambiente a menos para manter e operar |
| Ferramenta que já está no fluxo | vulnerabilidades de dependências pelo Dependabot, com correção por PR | sem cobrança adicional por varredura de imagem |
| Ciclo de vida | 50 imagens no ECR, exportações expiram em 30 dias | armazenamento com teto |

Outras otimizações foram avaliadas em novembro de 2026 e ficaram para depois, por decisão do time: nó menor,
instâncias reservadas para banco e cache, retenção de backup menor. Banco menor e cache dentro do cluster ficaram fora
por risco.

Na migração de conta, o paralelo entre as duas contas durou o mínimo: a antiga foi descomissionada no mesmo dia do
"no ar" ([10](10-migracao-de-conta-aws.md)).

## Migração de conta AWS

Em outubro de 2026 a plataforma inteira foi movida para outra conta AWS da área de dados, com cutover ensaiado,
comparação de configuração campo a campo e a conta antiga descomissionada no mesmo dia do "no ar". O plano, as
ferramentas e a sequência estão em [10 — Migração de conta AWS](10-migracao-de-conta-aws.md).

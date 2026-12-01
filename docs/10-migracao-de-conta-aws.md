# 10 — Migração de conta AWS

Em outubro de 2026 a área de dados passou a concentrar suas cargas de produção numa conta AWS nova, com um cluster
EKS próprio, e a conta antiga seria descontinuada. A plataforma inteira — banco, Redis, imagens, buckets, CDN,
certificado, DNS, papéis IAM, alarmes, segredos e as aplicações no cluster — foi movida com um plano escrito,
ensaiado e executado em dois dias, em outubro de 2026. O Bruno planejou e executou a migração.

## Mandato

> 100% do que o sistema tem na AWS, e todas as dependências dele, passam para a conta nova. **Nenhuma configuração
> muda**: classe das máquinas, capacidade, parâmetros dos bancos, réplicas, limites, políticas, alarmes. Muda só o
> que muda por natureza ao trocar de conta.

## Regras do plano

1. **O inventário é o contrato.** Cada recurso foi lido ao vivo e normalizado; um script compara origem e destino
   campo a campo e reprova qualquer diferença que não esteja numa lista de diferenças permitidas, cada uma com motivo
   registrado **antes** de ser aceita.
2. Cada etapa tem criação, implementação, validação, teste, critério de saída e volta atrás.
3. A conta antiga não é tocada até o descomissionamento: lá só se lê, se cria snapshot e, no cutover, se escala para
   zero (reversível).
4. **Ensaio antes do real**: o banco é restaurado na conta nova duas vezes, uma para ensaio e outra no cutover.
5. Dois perfis de credencial com nomes fixos; nenhum comando roda sem perfil explícito, e o script de
   provisionamento aborta se a conta ativa não for a esperada.
6. **Segredos nunca passam pelo terminal nem pelo Git**: a cópia é por pipe, com saída mascarada, e a conferência é
   por hash SHA-256 nas duas pontas.
7. Toda ação destrutiva exige aprovação escrita, no dia, nomeando o recurso.

## O que muda por natureza (e nada mais)

| Item | Por quê |
|---|---|
| Número da conta em ARNs e no registro de imagens | É a migração |
| Endpoints do RDS e do Redis | A AWS gera hostnames por conta |
| IDs de VPC, sub-rede, security group | IDs são por conta |
| Nomes dos buckets | Nome de bucket é global e não pode existir nas duas contas durante a construção em paralelo |
| IDs da distribuição CloudFront, do OAC, das políticas e o ARN do certificado | Criados na conta nova |
| Provedor OIDC do cluster na confiança da IRSA | Cluster novo |
| Nomes de classe do Ingress e do emissor de certificado | São da plataforma do cluster novo; mudar o controller público afetaria outro projeto que já rodava lá |
| Três valores no cofre (URLs do banco, do migrator e do Redis) | Só os hosts mudam; usuários, senhas, JWT, chaves e credenciais do Google ficam iguais |

Hostnames públicos, nomes de recursos, classes, versões, parâmetros, políticas, tags, réplicas, limites, probes,
caminho no cofre, prefixo de filas e alarmes ficaram idênticos.

## Etapas

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    E0["E0<br/>acesso, descoberta,<br/>inventário congelado"] --> E1["E1<br/>fundação: IAM, rede,<br/>ECR, buckets, CDN,<br/>alertas, segredos"]
    E1 --> E1b["E1b<br/>nomes do projeto em<br/>zonas DNS filhas"]
    E1b --> E2["E2<br/>gate da plataforma<br/>do cluster novo +<br/>aplicação de ensaio"]
    E2 --> E3["E3<br/>ensaio de dados:<br/>RDS e Redis<br/>por snapshot"]
    E3 --> E4["E4<br/>ensaio ponta a ponta<br/>no cluster novo"]
    E4 --> E5["E5<br/>preparação e<br/>go/no-go assinado"]
    E5 --> E6["E6<br/>cutover<br/>(escrita congelada)"]
    E6 --> E7["E7<br/>pós-cutover"]
    E7 --> E8["E8<br/>descomissionamento<br/>da conta antiga"]

    class E0,E1,E1b,E2 infra
    class E3,E4 dados
    class E5 seg
    class E6 destaque
    class E7 obs
    class E8 ext
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

| Etapa | Destaques |
|---|---|
| E0 | Acesso SSO à conta nova; descoberta do que a plataforma já oferecia (cluster com Karpenter, cert-manager, external-dns, External Secrets com o mesmo cofre, ingress público, VPC de bancos própria, Transit Gateway até o cofre e o Argo CD) e do que faltava (NodePool equivalente, metrics-server, nomes de ingress e de emissor, registro no Argo CD, acesso ao cluster pelo SSO) |
| E1 | O mesmo runbook idempotente de provisionamento, agora parametrizado por um arquivo de conta, com flags para criar a CDN sem alias e sem dados |
| E1b | A zona DNS-mãe servia 15 hosts, 13 de outros projetos, e sua delegação morava numa terceira conta. Em vez de mover a zona (tarefa da organização), cada nome do projeto foi para uma **zona filha** na conta nova, delegada por NS; external-dns e cert-manager do cluster novo passaram a cuidar dos nomes sem mudança na plataforma |
| E2 | Gate que confere, item a item com `kubectl` e `aws`, os pré-requisitos da plataforma; aplicações de ensaio num host separado |
| E3 | Snapshot do RDS copiado entre contas. Snapshot cifrado com a chave gerenciada da AWS não pode ser compartilhado, então uma **chave KMS temporária** foi criada só para a transferência e agendada para exclusão. Redis exportado e importado por RDB. Tempos medidos no ensaio: cerca de 19 minutos para o RDS e 5 para o Redis |
| E4 | Roteiro manual com duas assinaturas: login real, painel, KPI digitado, Snowflake, Sheets, imagem, submissão, agente de ajuda. Teste de troca de alias do CloudFront entre contas num host de teste |
| E5 | Registro TXT de autorização para mover o alias da CDN, imagens copiadas tag a tag com digest conferido, variáveis do GitHub preparadas, PRs aprovadas nos repositórios de charts e de ApplicationSets |

## O cutover

Planejado para duas pessoas (uma digita, outra confere), com cada passo técnico como subcomando de um script que,
sem a variável de confirmação, só mostra o que faria. Tudo cronometrado num diário de evidências. A sequência
planejada:

| T | Passo |
|---|---|
| T0 | **Congelar**: reaplicar os ApplicationSets sem sincronização automática e escalar API e worker antigos para zero |
| T0+2 | Snapshot final, transferência, restauração do RDS e do Redis |
| T0+25 | Validar dados: sonda nos dois bancos e nos dois Redis; diff vazio (a escrita estava parada) |
| T0+30 | Trocar os três hosts no cofre; conferir `SecretSynced` |
| T0+35 | Merges na ordem: charts (registro novo) → aplicação (values, role do CI) → ApplicationSets (cluster novo). O Argo CD adota os objetos do ensaio e sincroniza: segredo → migrations (no-op) → catálogo → rollout |
| T0+45 | DNS da API: o Ingress antigo sai, a delegação vai para a zona filha, external-dns cria o alias e cert-manager reemite |
| T0+50 | SPA: alias da CDN movido para a distribuição nova, publicação no bucket novo, invalidação |
| T0+60 | Fumaça e roteiro curto; "no ar" só com tudo verde |

### O detalhe que definiu a ordem do cutover

Escalar a aplicação antiga para zero não funcionava enquanto o Argo CD a gerenciava: o self-heal desfazia em
segundos, e o ApplicationSet recriava qualquer Application alterada à mão. Esvaziar o ApplicationSet também não
servia: as Applications geradas têm o finalizer de recursos, e apagá-las **apagaria em cascata tudo no cluster
antigo**. O congelamento correto foi reaplicar os ApplicationSets sem sincronização automática — nada é apagado, o
self-heal para e o `scale` para zero passa a valer. A mudança de destino depois também não apaga nada, porque o
finalizer só age quando a Application é apagada.

## Ferramentas construídas

Todas com teste e spec, nenhuma imprime segredo.

| Ferramenta | Função |
|---|---|
| Inventário | Lê cada recurso (`describe`/`get`) e grava JSON normalizado: chaves ordenadas, campos voláteis removidos, segredos mascarados |
| Diff de configuração | Diff estrutural origem × destino com a lista versionada de diferenças permitidas; saída vazia = igual |
| Cópia de imagens | `crane copy` tag a tag com conferência de digest |
| Cópia de parâmetros | SSM por pipe com SHA-256 nas duas pontas |
| Sondas de banco e de Redis | Schema, contagens, histórico de migrations, papéis, sequências, parâmetros; tamanho e padrões de chave do Redis |
| Script de cutover | Subcomandos `preflight`, `congelar`, `dados`, `validar-dados`, `mover`, `dns-api`, `spa`, `smoke` e os de volta |
| Fumaça | `/healthz` com a revisão, `/readyz`, login 302, SPA 200 com o `index.html` novo, CORS, HSTS |
| Gate de plataforma | Pré-requisitos do cluster novo, item a item |

## Volta atrás por etapa

Até o anúncio de "no ar", voltar era trocar DNS, cofre e escala: a conta antiga continuava pronta, sem perda de
dados porque a escrita estava congelada. Depois do anúncio, só correção para a frente. Cada etapa anterior tinha
volta de custo zero em produção (apagar o que foi criado na conta nova).

## Riscos tratados

| Risco | Mitigação |
|---|---|
| Cluster novo sem NodePool equivalente | Gate com pod de prova; sem gate, a E2 não sai |
| external-dns novo sobrescrevendo DNS de produção durante o ensaio | Host de ensaio diferente e dono de registro próprio |
| Cópia de snapshot recusar a chave gerenciada no destino | Parar, registrar como diferença, aprovar; nunca improvisar na janela |
| IP de saída novo bloqueado no warehouse | Testado no ensaio ponta a ponta |
| Cofre ou Argo CD inalcançáveis da rede nova | Pré-requisito testado com `curl` de dentro de um pod |
| Alias da CDN não mover entre contas | TXT de autorização e ensaio em host de teste |
| Merge na `main` durante a janela | Congelamento acordado e fila de merge |
| Segredo vazar no terminal ou no Git | Cópia por pipe, conferência por hash, varredura de segredos no CI |
| Custo em duplicidade durante o paralelo | Aceito por poucas semanas; o descomissionamento encerra |

## Resultado

- Cutover concluído numa madrugada de outubro de 2026, numa janela planejada de cerca de 1 hora e 50 minutos:
  snapshot final, restauração do RDS, importação do Redis e a conferência (diff **igual** nas tabelas e nas chaves do
  Redis) levaram 28 minutos, e o restante foi a troca coordenada dos hosts no cofre, executada pelo time dono do
  cofre. Hostnames públicos inalterados e login sem mudança no Google Cloud.
- Detalhe de plataforma: mover o alias do CloudFront entre contas pede a distribuição de origem desligada; o alias
  foi trocado em segundos, com as duas ativas, pelo caminho de remover e associar.
- O primeiro deploy normal (um merge de documentação) percorreu o caminho inteiro na conta nova.
- Descomissionamento da conta antiga antecipado para o mesmo dia, em vez dos 7 dias previstos, com a lista de
  recursos aprovada por escrito, na ordem inversa do runbook: alarmes, roles, registros DNS, distribuição, certificado, buckets, ECR, Redis, RDS (com snapshot final),
  grupos, security groups, parâmetros, Applications antigas e a chave KMS temporária.
- Snapshots finais do banco e do Redis guardados por 90 dias, com tarefa na fila para apagá-los na data.
- A delegação dos dois nomes fica na zona-mãe, compartilhada por vários projetos e mantida na conta de origem; mover
  a zona é tarefa da organização, e o registro dos dois NS vai junto quando ela for movida.

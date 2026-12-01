# 11 — Plano de reaproveitamento da arquitetura do DescoFlow

O Desco Business não começou do zero nem como fork. Antes da primeira linha de código, um plano de cerca de mil
linhas, escrito pelo Bruno junto com o escopo do produto, leu o repositório do DescoFlow — a plataforma de atendimento omnichannel do mesmo time, em produção havia
dois meses (ver `descoflow-atendimento-omnichannel-ia` neste portfólio) — e decidiu, arquivo a arquivo, o que copiar,
o que adaptar, o que usar só como molde e o que descartar. Regra do plano: **nada no DescoFlow é alterado**, e
nenhum recurso é compartilhado.

## Veredito do plano

- Cerca de **60 a 70% do "casco" de plataforma** era copiável com adaptação pequena: bootstrap da API, sessão e
  revogação de tokens, cofre de segredos, auditoria, filas e jobs repetíveis, pool para Postgres externo, conta de
  serviço Google, shell do frontend, Docker, workflows e hooks de pre-commit.
- **O que não vinha do DescoFlow era justamente o produto**: permissões por grupo × recurso × ação, workspaces,
  painéis, datasets, executor com cache e frescor, formulários com versionamento e aprovação, catálogo de KPIs,
  conector Snowflake, Google SSO e RLS. Metade do esforço do MVP continuava sendo trabalho novo.
- **Ganho de calendário estimado:** fase de fundação de 3 para cerca de 2 semanas e endurecimento de 2 para 1,5;
  total de 9 a 11 semanas contra 10 a 13 do escopo original. O caminho crítico continuava sendo acesso a terceiros,
  não código.
- O ganho que não aparece no cronograma: **decisões já validadas em produção** (limite por sessão, TTL de JWT com
  unidade, job repetível que não duplica, migrations em Job, refresh que não desloga em falha transitória). O Desco
  Business nasceu com todas.

## Legenda de veredito

| Veredito | Significado |
|---|---|
| Copiar | Trazer como está, só renomear |
| Adaptar | Trazer a estrutura e mudar o conteúdo |
| Molde | Não copiar o arquivo, copiar o padrão |
| Descartar | Não trazer, com o motivo escrito |

## Mapa por área

| Área | Copiar ou adaptar | Molde | Descartar |
|---|---|---|---|
| Bootstrap e configuração | Fastify com CORS, Helmet/CSP, limite de requisições no Redis, log de requisição, tratador de erros, `/healthz` e `/readyz`; processo da API e do worker com fail-fast; contrato de ambiente com Zod; Redis com TLS; filas BullMQ com agendamento idempotente; pools | — | Query builder no estilo PostgREST (shim da era Supabase, sem modelar o `SET LOCAL` que o RLS exige) |
| Identidade e sessão | Middleware de autenticação em modo **fail-closed**, geração de tokens com versão, logout no servidor | — | Hierarquia de papéis por `requireRole` (substituída pelo ponto único de decisão) |
| Autorização | — | Catálogo de acesso puro e testado; concessão com prazo, unicidade e "concedido por"; decisão atômica; "ninguém concede o que não tem"; escopo em que `null` ≠ `[]`; endpoint "o que esta pessoa enxerga"; teste que varre rotas exigindo guard | Modelo de papéis paralelo ao catálogo de acesso; concessão por página como atalho de papel; 403 com motivo |
| Auditoria | Tabela, gravação comum e "ou falha", listagem por cursor | — | — (ampliada com leitura, resultado e particionamento) |
| Segredos e conexões | Cifra AES-256-GCM (chave obrigatória fora de desenvolvimento, só hex de 64), serviço do cofre com `toPublic`, conta de serviço Google, pool externo | — | Seleção "esperta" de credencial por escopo |
| Frontend | Cliente HTTP com refresh que distingue credencial recusada de falha transitória, layout, menu derivado de permissão, formatadores, filtro de período | Telas de administração | Configuração de compilador menos estrita (trocada por `strict`); toasts unificados num sistema só |
| CI/CD e Kubernetes | Workflow de PR com `npm ci` e build; deploy com guarda anti-regressão no bump de imagem e retentativas; ciclo de vida do ECR | Values do chart | Kustomize legado (substituído pelos charts Helm); configuração do Dependabot (refeita do zero) |
| Documentação e operação | Política de testes, hook de pre-commit, compilador de manuais para o agente de ajuda | Runbook com bloco de aprovação obrigatória para ação destrutiva; changelog de diretrizes | — |

## Onde o Desco Business foi além do casco herdado

| Tema | Escolha no Desco Business |
|---|---|
| Permissões | Uma tabela de permissões que **decide**; se não decide, não existe |
| Autorização | Um ponto de decisão, `pode()` |
| Isolamento de dados | RLS real com FORCE e papéis sem privilégio, além da checagem na aplicação |
| Tipagem do frontend | `strict: true` desde o primeiro arquivo, catraca de rigor no CI |
| Listagens | Contratos de listagem com cursor e limite, filtro no servidor |
| Auditoria | Escrita e leitura |
| Migrations | Charts escritos do zero com Jobs reais e `/readyz` que reprova migration pendente |
| Operação | Alarmes de aplicação desde o primeiro mês |

## Quarenta lições que viraram regra

O plano listou 40 lições, cada uma com o contexto de origem, em cinco grupos:

| Grupo | Exemplos |
|---|---|
| Rede, sessão e limites | Limite por sessão e não por IP atrás do ingress; `trustProxy` por faixa de rede; TTL com unidade e piso validado no boot; falha transitória não desloga; revogação no banco |
| Autorização | Um ponto de decisão; rota transversal filtrada, nunca bloqueada; guarda de escalada em todos os verbos; fail-closed para dado; `null` não é `[]`; teste de cobertura validado "ao contrário" |
| Dados, filas e jobs | O intervalo faz parte da identidade de um job repetível; retry só onde é idempotente; pool externo pequeno com `statement_timeout`; "testar conexão" executa algo na fonte; conta de serviço e par de chaves, não OAuth de pessoa; fail-fast no boot; 500 nunca vaza texto do driver |
| Deploy e operação | `npm ci` e build no PR; bump de imagem com guarda anti-regressão; redeploy manual disponível; migration em Job apontando para a conta certa; frontend publicado depois da API; segredo no cofre antes do mapeamento; `noeviction` no Redis de fila; alarme com `OKActions` e assinatura confirmada; conferência de cutover com número mínimo de linhas |
| Frontend | Modo estrito desde o início; destino pós-login único derivado das permissões; ausência de dado é traço, nunca 0 nem 100%; erro de validação com campo e motivo em português; ajuda de indicador em três partes obrigatórias |

### Mecanismo para cada lição

A seção que "mais se pagou" exigia que cada item tivesse um mecanismo automático que falhasse o build, o teste ou o
deploy, com fase de entrega definida. Exemplos:

| Lição | Mecanismo |
|---|---|
| Toda rota com guarda de permissão | Sem `requireRole`; teste de cobertura de rotas com allowlist que exige motivo |
| Isolamento no banco | Suíte de integração no CI conectando como a aplicação, sem e com permissão |
| Autenticação fail-closed | Teste "consulta ao banco falha → 503, nunca 200" |
| Não confirmar existência | Teste "inexistente e invisível devolvem corpo e status idênticos" |
| SQL por concatenação | Varredura de SQL e teste do compilador com cargas de injeção conhecidas |
| `.env` commitado | Passo do CI que falha com `.env` versionado |
| Merge com CI pendente | Ruleset com PR e check obrigatórios, criado antes do primeiro PR |
| Job repetível duplicado | Lint proíbe agendar fora do módulo de filas |
| TTL sem unidade | Teste do normalizador e piso no boot |
| Segredo opcional em produção | Boot aborta sem a chave fora de desenvolvimento |

## Pedidos a terceiros

O plano listava nove pedidos a outros times (warehouse, cofre, banco, Redis, Argo CD, DNS, certificado, OAuth,
bancos operacionais). Uma verificação só de leitura na conta AWS, no mesmo dia, mostrou que a zona DNS, o
certificado e a criação de Applications estavam ao alcance do time. **RDS, Redis, ECR, buckets, CloudFront, DNS,
certificado, IAM e alarmes deixaram de ser pedidos e viraram o runbook de provisionamento.** Sobraram os que de fato
dependiam de outra pessoa: papel no warehouse, segredos no cofre, merge dos ApplicationSets, cliente OAuth e papéis
nos bancos operacionais.

## O que a execução mudou

Ver [09 — Decisões e aprendizados](09-decisoes-e-aprendizados.md), seção "O que a execução mudou no plano". A regra
registrada no próprio plano: onde houver divergência entre o plano e o código, o código e o runbook valem.

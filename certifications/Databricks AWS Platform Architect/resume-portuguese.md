# Databricks AWS Platform Architect — Resumo Completo

Guia consolidado dos módulos 1, 2 e 3, direcionado à preparação para a avaliação Databricks AWS Platform Architect.

# Módulo 1 — Arquitetura, Infraestrutura e Operação

## 1.1 — Architecture and Account Setup

### Arquitetura do Databricks na AWS

A arquitetura do Databricks é dividida entre Control Plane e Compute Plane.

| Componente | Localização | Responsabilidade |
|---|---|---|
| Control Plane | Conta AWS do Databricks | Interface, APIs, orquestração e gerenciamento |
| Classic Compute | Conta AWS do cliente | Processamento utilizando EC2 |
| Serverless Compute | Conta AWS do Databricks | Processamento totalmente gerenciado |

- O Control Plane sempre está na conta AWS do Databricks.
- Classic Compute utiliza uma IAM Role cross-account para provisionar recursos na AWS do cliente.
- Serverless Compute executa na infraestrutura gerenciada pelo Databricks.
- Classic e Serverless Compute podem coexistir.
- Ambos podem acessar dados armazenados no S3 do cliente utilizando Unity Catalog.

### Métodos de criação de conta

| Método | Características |
|---|---|
| Express Setup | Apenas e-mail, sem necessidade de conta AWS, teste de 14 dias |
| AWS Marketplace | Pagamento por consumo, faturamento pela AWS e possibilidade de utilização de compromissos EDP |
| Direct Contract | Contrato direto com compromissos de consumo e possíveis descontos |
| Free Edition | Ambiente gratuito e limitado para aprendizado |

### Pricing Tiers

| Recurso | Premium | Enterprise |
|---|---|---|
| Unity Catalog | Sim | Sim |
| RBAC | Sim | Sim |
| Audit Logs | Sim | Sim |
| Serverless Compute | Sim | Sim |
| Databricks SQL | Sim | Sim |
| AWS PrivateLink | Não | Sim |
| Customer-Managed Keys | Não | Sim |
| Compliance Security Profile | Não | Com add-on aplicável |
| Enhanced Security Monitoring | Não | Com add-on aplicável |

- Premium é o tier padrão.
- Enterprise oferece funcionalidades avançadas de segurança e conectividade.
- Standard Tier foi descontinuado em 1º de outubro de 2025, segundo o curso.
- E2 é uma nomenclatura antiga da arquitetura Databricks na AWS.
- O Terraform ainda utiliza recursos com o prefixo `databricks_mws_*`.

---

## 1.2 — Serverless and Classic Workspaces

Serverless Workspaces tornaram-se Generally Available em janeiro de 2026, passando a representar a opção padrão de implantação, segundo o curso.

### Comparação entre Serverless e Classic

| Característica | Serverless | Classic |
|---|---|---|
| Conta de execução | Databricks | Cliente |
| IAM Role inicial | Não necessária | Necessária |
| Root Bucket | Default Storage | S3 do cliente |
| VPC | Databricks | Cliente ou Databricks |
| Runtime | Environment Versions | Databricks Runtime |
| Seleção de instâncias | Automática | Configurável |
| Custom Containers | Não | Sim |
| Controle de rede | NCC e Network Policies | VPC, firewall e rotas |
| Unity Catalog | Automático | Conforme configuração |
| Complexidade operacional | Menor | Maior |
| Infraestrutura de compute | Incluída nas DBUs | Cobrada separadamente pela AWS |

### Quando utilizar Serverless

- Reduzir complexidade operacional.
- Evitar gerenciamento de infraestrutura.
- Provisionar compute automaticamente.
- Simplificar dimensionamento e escalabilidade.
- Reduzir o tempo de implantação.

### Quando utilizar Classic

- Necessidade de controle completo da VPC.
- Inspeção de tráfego por firewall próprio.
- Integração com ambientes on-premises.
- AWS Direct Connect.
- Necessidade de instâncias EC2 específicas.
- GPUs ou armazenamento NVMe local.
- Custom Containers.
- Compromissos de capacidade reservada.
- Funcionalidades indisponíveis no Serverless.

### Default Storage

Default Storage é um armazenamento gerenciado pelo Databricks utilizado por Serverless Workspaces.

Limitações:

- Classic Compute não consegue acessar Default Storage.
- O cliente não controla diretamente as políticas do bucket gerenciado.
- A integração com mecanismos externos possui limitações.

Para ambientes mistos, utilize buckets S3 do cliente governados pelo Unity Catalog.

    Classic Compute ----+
                        |
                        +---- Unity Catalog ---- Amazon S3
                        |
    Serverless Compute -+

---

## 1.3 — Classic Workspace Configurations

### Objetos de configuração

| Configuração | Obrigatória | Responsabilidade |
|---|---|---|
| Credential Configuration | Sim | IAM Role para provisionamento |
| Storage Configuration | Sim | S3 Root Bucket |
| Network Configuration | Não | VPC, subnets e security groups |

### Credential Configuration

Permite que o Databricks provisione recursos na conta AWS do cliente.

Conta AWS comercial do Databricks:

    414351767826

A Trust Policy deve permitir:

- `sts:AssumeRole`
- `sts:ExternalId`

O External ID corresponde ao ID da conta Databricks e protege contra o Confused Deputy Problem.

### Storage Configuration

O Root Bucket pode armazenar:

- Dados internos do workspace.
- Revisões de notebooks.
- Resultados de jobs.
- Logs.
- Workspace Catalog.
- Dados legados do DBFS.

O parâmetro opcional `role_arn` permite configurar o acesso ao Workspace Catalog.

Sem esse parâmetro, um Classic Workspace configurado manualmente pode ser criado sem Workspace Catalog.

### Network Configuration

Uma Customer-Managed VPC exige:

- VPC ID.
- Pelo menos duas subnets privadas.
- Subnets em Availability Zones diferentes.
- Security Group IDs.

Caso a Network Configuration seja omitida, o Databricks cria e gerencia a VPC.

### Métodos de implantação

| Método | Aplicação |
|---|---|
| CloudFormation Quickstart | Implantação inicial |
| Account Console | Configuração manual |
| Account API | Automação programática |
| Databricks CLI | Automação por linha de comando |
| Terraform | Infraestrutura reproduzível |

### Recursos Terraform

- `databricks_mws_credentials`
- `databricks_mws_storage_configurations`
- `databricks_mws_networks`
- `databricks_mws_workspaces`

### Configurações modificáveis

| Configuração | Pode alterar posteriormente? |
|---|---|
| Região AWS | Não |
| Root Bucket | Não |
| Databricks-Managed VPC para Customer-Managed VPC | Não |
| Network Configuration de Customer-Managed VPC | Sim |
| Credential Configuration | Sim |
| Key Configuration | Sim |
| Private Access Settings | Sim |

Não é possível converter diretamente uma Databricks-Managed VPC para Customer-Managed VPC. É necessário criar outro workspace.

---

## 1.4 — Unity Catalog on AWS

Unity Catalog fornece governança centralizada, controle de acesso, auditoria, lineage e organização dos ativos de dados.

### Hierarquia

    Metastore
        |
        Catalog
            |
            Schema
                |
                Tables
                Views
                Volumes
                Functions

### Metastore

- Existe um metastore por região AWS.
- Pode ser compartilhado por múltiplos workspaces da região.
- Centraliza governança e metadados.
- Metastores criados automaticamente não possuem Root Storage.

### Managed Storage

A precedência para resolução do armazenamento gerenciado é:

    Schema > Catalog > Metastore

- Schema possui maior prioridade.
- Catalog representa o limite de isolamento recomendado.
- Metastore funciona como fallback, quando configurado.
- Sem localização aplicável, a criação de objetos gerenciados falha.

Prefira Managed Storage por catálogo, separando os domínios de negócio.

### Objetos do Unity Catalog

| Objeto | Responsabilidade |
|---|---|
| Metastore | Governança regional |
| Catalog | Isolamento de domínio |
| Schema | Organização lógica |
| Storage Credential | Identidade de acesso ao armazenamento |
| External Location | Credencial associada a um caminho |
| Volume | Acesso governado a arquivos |
| Managed Table | Tabela com armazenamento gerenciado pelo UC |
| External Table | Tabela com armazenamento externo |

### Workspace Catalog

| Workspace | Armazenamento |
|---|---|
| Classic | Workspace Root Bucket |
| Serverless | Default Storage |

### Descontinuação do DBFS

DBFS Root e DBFS Mounts estão depreciados.

| Legado | Substituição |
|---|---|
| DBFS Root | Workspace Files ou UC Volumes |
| DBFS Mounts | External Locations |
| Arquivos compartilhados | UC Volumes |
| Staging de bibliotecas | UC Volumes |
| Staging de dados | UC Volumes |

---

## 1.5 — Compute Economics on AWS

### Modelo de custos

Classic Compute:

    Custo Total = DBUs + Infraestrutura AWS

Serverless Compute:

    Custo de Compute = DBUs Serverless

Serverless inclui a infraestrutura de processamento nas DBUs. Armazenamento externo, conectividade privada e outros serviços podem gerar custos adicionais.

Jobs Compute possui tarifas DBU menores que All-Purpose Compute.

### Fleet Instance Types

Fleet seleciona dinamicamente uma instância EC2 adequada no momento da inicialização.

| Identificador | Significado |
|---|---|
| m | General Purpose |
| c | Compute Optimized |
| r | Memory Optimized |
| g | Graviton |
| d | Disco NVMe local |
| fleet | Seleção dinâmica |

Exemplo:

    mgd-fleet.xlarge

Representa uma Fleet General Purpose, Graviton, com armazenamento NVMe local.

Pontos importantes:

- Fleet começa em `.xlarge`.
- Não existe Fleet `.large`.
- Fleet sem `d` exige configuração de EBS.
- Graviton utiliza arquitetura Arm64.
- Bibliotecas nativas x86 devem ser avaliadas quanto à compatibilidade.

### Spot Instances

Configuração recomendada para jobs tolerantes a interrupções:

    {
      "aws_attributes": {
        "availability": "SPOT_WITH_FALLBACK",
        "first_on_demand": 1
      }
    }

Essa configuração permite utilizar um driver On-Demand, workers Spot e fallback para On-Demand.

O valor padrão de `first_on_demand` na API é `0`. Configure explicitamente `1` para proteger o driver.

### Estratégia de otimização

Para workloads não interativos e tolerantes a interrupções:

    Jobs Compute
        + Fleet
        + Graviton
        + Spot Workers
        + On-Demand Driver
        + On-Demand Fallback

Para workloads interativos ou com SLA crítico, priorize On-Demand.

### Cost Attribution

Tags recomendadas:

- `cost_center`
- `project`
- `environment`
- `team`

| Tipo de implantação | Tags propagadas à AWS |
|---|---|
| Cluster direto | Cluster Tags |
| Instance Pool | Pool Tags |

As tags também podem ser consultadas em `system.billing.usage.custom_tags`.

### AWS Cost Allocation Tags

- Devem ser ativadas na conta management/payer.
- Contas membro podem receber `AccessDenied`.
- A ativação pode levar até 48 horas.
- Segundo o curso, a atribuição é aplicada aos custos posteriores à ativação.

### Ferramentas de controle de custos

| Ferramenta | Finalidade |
|---|---|
| `system.billing.usage` | Consumo de DBUs |
| Databricks Budgets | Gastos Databricks |
| AWS Cost Explorer | Análise de custos AWS |
| AWS CUR | Relatório detalhado de custos |
| AWS Budgets | Orçamento AWS |
| Compute Policies | Padronização de configurações |
| IAM Request Tags | Obrigatoriedade de tags |

É necessário monitorar tanto os custos Databricks quanto os custos AWS.

---

## 1.6 — Operating AWS Databricks Estates

### Separação de ambientes

Arquitetura recomendada:

    Databricks Account
        |
        Regional Unity Catalog Metastore
        |
        |-- Development Workspace
        |       AWS Development Account
        |
        |-- Staging Workspace
        |       AWS Staging Account
        |
        |-- Production Workspace
                AWS Production Account

Benefícios:

- Isolamento de segurança.
- Redução do Blast Radius.
- Separação de custos.
- Separação de quotas.
- Políticas IAM independentes.
- SCPs específicas por ambiente.

Prefira separar workspaces por ambiente SDLC e equipes por catálogo.

Catalog Bindings permitem restringir quais workspaces podem acessar determinados catálogos.

### Well-Architected Framework

| Pilar | Aplicação |
|---|---|
| Operational Excellence | Terraform, Bundles e automação |
| Security and Governance | IAM, Unity Catalog e networking |
| Reliability | Multi-AZ, retries e Disaster Recovery |
| Cost Optimization | Fleet, Spot, Graviton e tags |
| Performance Efficiency | Photon, dimensionamento e Serverless |
| Interoperability and Usability | Formatos abertos e Delta Sharing |

### Disaster Recovery

A estratégia DIY utiliza uma arquitetura Active-Passive em regiões diferentes.

| Recurso | Estratégia de recuperação |
|---|---|
| Delta Tables | Deep Clone agendado |
| Arquivos S3 | Cross-Region Replication |
| Metadados Unity Catalog | Terraform ou SDK |
| Jobs e Pipelines | Automation Bundles |
| Código | Git |
| Infraestrutura | Terraform |

A replicação do Workspace Root Bucket não é suficiente para recuperar todo o ambiente.

### RPO e RTO

| Conceito | Significado |
|---|---|
| RPO | Quantidade máxima aceitável de dados perdidos, medida em tempo |
| RTO | Tempo máximo aceitável para recuperação do serviço |

### Managed Disaster Recovery

Segundo o curso, estava em Public Preview em meados de 2026.

Requisitos:

- Enterprise Tier.
- Mission Critical add-on.
- Serverless.
- Habilitação pela equipe de conta.
- Requisitos atendidos nos dois workspaces participantes.

Automatiza aspectos da replicação e do failover.

### Entitlements

Segundo o cronograma apresentado no curso:

- Início da mudança em 15 de junho de 2026.
- Aplicação obrigatória em 14 de setembro de 2026.
- Entitlements passam a exigir concessão explícita.
- O grupo `users` deixa de conceder automaticamente os entitlements anteriores.
- Configurações legadas são preservadas por grupos locais de workspace criados durante a migração.

---

# Módulo 2 — IAM, Governança e Integrações AWS

## 2.1 — The Cross-Account IAM Model

O Databricks utiliza AWS STS para assumir temporariamente uma IAM Role localizada na conta AWS do cliente.

    Databricks Control Plane
        |
        STS AssumeRole + External ID
        |
        Cross-Account IAM Role
        |
        AWS Resources

### Trust Policy vs. Permissions Policy

| Política | Responsabilidade |
|---|---|
| Trust Policy | Define quem pode assumir a role |
| Permissions Policy | Define quais ações a role pode executar |
| SCP | Limita permissões dentro da AWS Organization |
| Permissions Boundary | Limita permissões da identidade |

### Contas AWS do Databricks

| Ambiente | AWS Account ID |
|---|---|
| Commercial | 414351767826 |
| GovCloud | 044793339203 |
| GovCloud DoD | 170661010020 |

### Exemplo de Trust Policy

    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Allow",
          "Principal": {
            "AWS": "arn:aws:iam::414351767826:root"
          },
          "Action": "sts:AssumeRole",
          "Condition": {
            "StringEquals": {
              "sts:ExternalId": "<databricks-account-id>"
            }
          }
        }
      ]
    }

### Confused Deputy Problem

O External ID associa a operação AssumeRole ao contexto da conta Databricks autorizada, reduzindo o risco de utilização indevida da role por intermédio de um terceiro confiável.

### Variantes de permissões

| VPC | Permissões |
|---|---|
| Databricks-Managed | Permissões amplas de provisionamento de rede |
| Customer-Managed Default | Não exige criação da VPC |
| Customer-Managed Custom | Restrições específicas de VPC, Security Groups e recursos |

Condições IAM importantes:

- `ec2:ResourceTag/Vendor`
- `aws:RequestTag`
- `ec2:CreateAction`

### Service Control Policies

SCPs não concedem permissões. Elas estabelecem limites máximos de permissões dentro da AWS Organization.

Um Explicit Deny prevalece sobre um Allow aplicável.

### Troubleshooting

| Problema | Investigar |
|---|---|
| AssumeRole negado | Trust Policy e External ID |
| RunInstances UnauthorizedOperation | IAM Policy, SCP e Permissions Boundary |
| Falha ao criar Spot Instances | Service-Linked Role |
| Development funciona, Production não | Diferenças de SCP e IAM |
| Instância não autorizada | Restrições de tipo, região ou tags |

---

## 2.2 — Unity Catalog Storage Credentials

Storage Credential representa uma identidade governada para acesso ao armazenamento externo.

    Unity Catalog
        |
        Storage Credential
        |
        IAM Role
        |
        Amazon S3

### Unity Catalog Master Role

O Unity Catalog utiliza uma Master Role diferente da identidade de provisionamento do workspace.

    arn:aws:iam::414351767826:role/unity-catalog-prod-UCMasterRole-14S5ZJVKOTYTL

### Self-Assuming Role

A IAM Role utilizada pela Storage Credential deve conseguir assumir a si mesma.

Requisitos:

- Trust Policy permitindo a Master Role do Unity Catalog.
- Trust Policy permitindo a própria IAM Role.
- Permissions Policy permitindo `sts:AssumeRole` para a própria role.
- External ID correto.

Segundo o curso, Storage Credentials sem Self-Assumption passaram a ser bloqueadas em 20 de janeiro de 2025.

### Processo de configuração

1. Criar a IAM Role com Trust Policy inicial.
2. Criar a Storage Credential.
3. Obter o External ID retornado.
4. Atualizar a Trust Policy com o External ID correto.
5. Configurar Self-Assumption.
6. Validar a Storage Credential.
7. Criar e validar a External Location.

Utilize sempre o External ID retornado durante a criação da credencial.

### Permissões S3

| Permissão | Finalidade |
|---|---|
| `s3:GetObject` | Leitura |
| `s3:PutObject` | Escrita |
| `s3:DeleteObject` | Exclusão |
| `s3:ListBucket` | Listagem |
| `s3:GetBucketLocation` | Localização do bucket |

### Permissões KMS

Para buckets com SSE-KMS:

- `kms:Decrypt`
- `kms:GenerateDataKey*`
- Outras permissões aplicáveis à operação.
- Autorização na KMS Key Policy.

SNS e SQS podem ser necessários para Managed File Events, Auto Loader e File Arrival Triggers.

### External Location

    Storage Credential + S3 Path = External Location

Exemplo:

    s3://company-data-lake/finance/

Privilégios importantes:

- `READ FILES`
- `WRITE FILES`
- `CREATE EXTERNAL TABLE`
- `CREATE EXTERNAL VOLUME`

Evite External Locations sobrepostas. Prefira configurações no nível de bucket ou prefixo principal.

---

## 2.3 — Service Credentials and Instance Profiles

### Service Credentials

Service Credentials são objetos governados pelo Unity Catalog que permitem acesso a APIs e serviços AWS.

Exemplos:

- AWS Secrets Manager.
- AWS Glue.
- Amazon Bedrock.
- DynamoDB.
- Amazon SQS.

Utilizam IAM Roles, External ID, Self-Assumption e o privilégio `ACCESS`.

Segundo o curso, tornaram-se GA em fevereiro de 2025, com suporte completo a partir do DBR 16.2.

### Comparação

| Característica | Storage Credential | Service Credential | Instance Profile |
|---|---|---|---|
| Finalidade | Armazenamento | APIs AWS | Identidade EC2 |
| Governança UC | Sim | Sim | Não diretamente |
| Controle por usuário | Sim | Sim | Identidade compartilhada pelo cluster |
| Classic | Sim | Sim | Sim |
| Serverless | Sim | Quando suportado | Não |
| Abordagem | Moderna | Moderna | Legada |

### Default Service Credential

Variável de ambiente:

    DATABRICKS_DEFAULT_SERVICE_CREDENTIAL_NAME

Pode definir uma credencial padrão para determinados workloads Classic All-Purpose e Jobs Compute.

Não deve ser considerada uma solução universal para Serverless ou SQL Warehouses.

Prefira referenciar explicitamente a Service Credential.

### Migração de Instance Profiles

| Uso atual | Substituição |
|---|---|
| Acesso ao S3 | Storage Credential e External Location |
| APIs AWS | Service Credential |
| Segredos | Unity Catalog Secrets |
| Segredos externos | UC External Secrets, quando disponível |
| Dependências EC2 específicas | Instance Profile como exceção |

Instance Profiles ainda podem ser necessários para init scripts e ferramentas legadas dependentes da identidade EC2.

A migração deve incluir inventário, substituição, validação, auditoria e remoção das configurações antigas.

---

## 2.4 — Catalog and Data Integrations

### Foreign Catalogs

Permitem integrar metadados existentes ao Unity Catalog sem exigir migração imediata.

| Fonte | Acesso |
|---|---|
| Internal Hive Metastore | Leitura e escrita |
| External Hive Metastore | Somente leitura |
| AWS Glue Data Catalog | Somente leitura |

A integração com AWS Glue utiliza uma Connection e uma Service Credential para acessar a API do Glue.

O acesso aos dados físicos no S3 continua exigindo autorização própria.

### Hive Metastore legado

Após migrar os workloads para Unity Catalog:

1. Atualizar referências dos workloads.
2. Validar permissões no Unity Catalog.
3. Desabilitar acesso direto ao Hive Metastore legado.
4. Reiniciar computes quando necessário.
5. Validar os workloads migrados.

O acesso direto ao Hive Metastore legado pode permitir que usuários contornem a governança do Unity Catalog.

### Proteção de buckets S3

Restrinja o acesso aos buckets utilizando Bucket Policies.

Identidades autorizadas podem incluir:

- Unity Catalog Storage Credential Roles.
- Roles administrativas emergenciais auditadas.
- Integrações explicitamente aprovadas.

Remova acessos diretos desnecessários de usuários e Instance Profiles.

### Cross-Account S3

    IAM Role Permissions
        + S3 Bucket Policy
        + KMS Key Policy, quando aplicável
        + Unity Catalog Grants

IAM Policy isoladamente pode ser insuficiente para acesso cross-account.

### Delta Sharing

Delta Sharing é um protocolo aberto para compartilhamento governado de dados entre organizações e plataformas.

Características:

- Integração com Unity Catalog.
- Governança por Shares e Recipients.
- Credenciais temporárias intermediadas pelo Databricks.
- Não exige alteração individual da Bucket Policy para cada destinatário.
- Suporta compartilhamento com plataformas externas.

Databricks Marketplace utiliza Delta Sharing como mecanismo de distribuição.

---

## 2.5 — Audit and Billing Integrations

### Os três mecanismos de auditoria

| Mecanismo | Responsabilidade |
|---|---|
| `system.access.audit` | Atividades dentro do Databricks |
| S3 Audit Log Delivery | Retenção de logs na AWS do cliente |
| AWS CloudTrail | Operações realizadas nas APIs AWS |

### Databricks System Audit Table

    system.access.audit

Permite investigar atividades por SQL e correlacionar registros com tabelas de billing e lineage.

### S3 Audit Log Delivery

Entrega registros JSON em buckets S3 controlados pelo cliente.

Estrutura:

    workspaceId=<id>/date=...

Eventos no nível da conta utilizam:

    workspaceId=0

Limites apresentados no curso:

- Duas configurações habilitadas no nível da conta.
- Duas configurações filtradas por workspace, por tipo de log.
- Configurações são desabilitadas, não excluídas.

### AWS CloudTrail

Registra operações como:

- `AssumeRole`
- `RunInstances`
- Operações KMS.
- Alterações de IAM Policies.
- Alterações de Bucket Policies.
- Operações S3, quando configuradas.

Pontos importantes:

- Tentativas cross-account de AssumeRole negadas podem aparecer apenas no CloudTrail da conta chamadora.
- CloudTrail não identifica diretamente todos os usuários Databricks.
- Operações em objetos S3 exigem Data Events.
- A correlação deve utilizar horários, ARN da role, sessões e registros Databricks.

### Integração de custos

| Fonte | Informação |
|---|---|
| `system.billing.usage` | Consumo Databricks |
| `system.billing.list_prices` | Preços de lista |
| AWS CUR | Custos detalhados AWS |

Arquitetura:

    AWS CUR
        |
        Amazon S3
        |
        External Location
        |
        Unity Catalog
        |
        Join com system.billing.usage
        |
        Relatório consolidado

Agregue as fontes antes de realizar joins para evitar multiplicação indevida dos custos.

List Prices não representam necessariamente os valores efetivamente faturados em contratos negociados.

### Integração SIEM

| Estratégia | Aplicação |
|---|---|
| S3 Audit Delivery | Processamento em lotes |
| Lakeflow Jobs e Pipelines | Processamento periódico |
| CloudTrail e EventBridge | Alertas de operações AWS |
| Splunk ou Microsoft Sentinel | Monitoramento centralizado |

---

## 2.6 — Automation Integrations

### Account API

Endpoint:

    accounts.cloud.databricks.com

Gerencia:

- Workspaces.
- Credential Configurations.
- Storage Configurations.
- Network Configurations.
- NCCs.
- Audit Log Delivery.

A Workspace API gerencia recursos associados ao workspace.

### Terraform vs. Declarative Automation Bundles

| Terraform | Automation Bundles |
|---|---|
| Infraestrutura | Workloads |
| IAM Roles | Jobs |
| VPC | Pipelines |
| S3 | Código de aplicações |
| KMS | Configurações de execução |
| Workspaces | Targets de deployment |
| Unity Catalog | Recursos associados ao workload |

Terraform deve controlar a plataforma. Automation Bundles devem controlar os workloads.

Evite que as duas ferramentas gerenciem o mesmo recurso.

### OAuth Workload Identity Federation

Permite autenticação de CI/CD sem credenciais permanentes.

    GitHub Actions / GitLab CI
        |
        OIDC Token
        |
        Federation Policy
        |
        Databricks Service Principal
        |
        Short-Lived Access Token

Na AWS:

    GitHub Actions / GitLab CI
        |
        OIDC Token
        |
        STS AssumeRoleWithWebIdentity
        |
        Temporary AWS Credentials

Benefícios:

- Elimina credenciais de autenticação de longa duração no CI/CD.
- Utiliza tokens temporários.
- Permite restringir repositórios, branches e ambientes.
- Aplica permissões de Service Principals e IAM Roles.
- Melhora a segurança da automação.

### Break-Glass Access

Acesso emergencial utilizado quando mecanismos normais de autenticação ou automação estão indisponíveis.

Deve ser:

- Independente.
- Documentado.
- Protegido.
- Auditado.
- Monitorado.

Alterações emergenciais devem ser reconciliadas com o código Terraform.

### Drift Detection

Comando:

    terraform plan -detailed-exitcode

| Exit Code | Significado |
|---|---|
| 0 | Nenhuma alteração |
| 1 | Erro |
| 2 | Alterações detectadas |

O código 2 pode indicar drift quando não existem mudanças planejadas.

Não aplique automaticamente alterações apenas porque uma divergência foi detectada.

---

# Módulo 3 — Networking, Segurança e Compliance

## 3.1 — Customer-Managed VPC

Uma Customer-Managed VPC fornece controle direto sobre a infraestrutura de rede utilizada pelo Classic Compute.

### Requisitos

| Configuração | Requisito |
|---|---|
| DNS Support | Habilitado |
| DNS Hostnames | Habilitado |
| Subnets | Pelo menos duas privadas |
| Availability Zones | Diferentes |
| CIDR | /17 até /26 |
| Security Groups | Comunicação interna e egress |
| Network Configuration | Específica do workspace |

### Secure Cluster Connectivity

SCC permite executar Classic Compute sem IPs públicos nos nós e sem conexões iniciadas pelo Control Plane em direção aos clusters.

A comunicação interna entre driver e workers continua necessária.

### Dimensionamento de subnets

Cada nó Classic utiliza dois endereços IP:

- Um para gerenciamento.
- Um para comunicação Spark.

A AWS reserva cinco endereços por subnet.

Fórmula:

    Total de IPs = 2^(32 - CIDR)

    Máximo de nós = floor((Total de IPs - 5) / 2)

| CIDR | IPs totais | Nós teóricos |
|---|---:|---:|
| /26 | 64 | 29 |
| /25 | 128 | 61 |
| /24 | 256 | 125 |
| /23 | 512 | 253 |
| /22 | 1024 | 509 |
| /21 | 2048 | 1021 |
| /20 | 4096 | 2045 |
| /19 | 8192 | 4093 |
| /18 | 16384 | 8189 |
| /17 | 32768 | 16381 |

Considere drivers, workers, autoscaling, outros ENIs e distribuição desigual entre Availability Zones.

### Security Groups

É necessário permitir comunicação TCP e UDP autorreferenciada, tanto em ingress quanto em egress.

Uma regra de ingress isoladamente não é suficiente quando o egress está restrito.

Sintoma clássico: cluster aparece como RUNNING, mas os executores Spark não conseguem se registrar.

### Portas importantes

| Porta | Finalidade |
|---|---|
| TCP 443 | HTTPS |
| TCP 8443 | Compute Control API |
| TCP 8444 | Unity Catalog, logging e lineage |
| TCP 8445 | Compute Control API |
| TCP 8446–8451 | Reservadas para funcionalidades futuras |
| TCP 3306 | Hive Metastore legado, quando aplicável |
| TCP 6666 | SCC Relay via PrivateLink |
| TCP 2443 | FIPS e Compliance Security Profile |
| TCP 5432 | Lakebase |
| TCP/UDP 53 | DNS customizado |

As portas necessárias dependem das funcionalidades habilitadas.

### VPC Endpoints

| Serviço | Tipo recomendado |
|---|---|
| Amazon S3 | Gateway Endpoint |
| AWS STS | Interface Endpoint |
| Amazon Kinesis | Interface Endpoint |

---

## 3.2 — Egress Control and Inspection

### NAT Gateway

Permite que recursos em subnets privadas iniciem conexões externas.

NAT Gateway sozinho não oferece controle granular dos destinos acessados.

### Hub-and-Spoke Architecture

    Development VPC
        |
    Staging VPC
        |
    Production VPC
        |
    Transit Gateway
        |
    Inspection VPC
        |
    AWS Network Firewall
        |
    NAT Gateway
        |
    Internet Gateway
        |
    Approved Destinations

A arquitetura centraliza a inspeção de tráfego de múltiplos ambientes.

### FQDN vs. IP Allow-List

Prefira regras baseadas em FQDN para endpoints Databricks, pois endereços IP regionais podem mudar.

FQDN significa Fully Qualified Domain Name.

### Direct Connect

Permite conectividade privada com ambientes on-premises.

Pode ser combinado com Transit Gateway e Direct Connect Gateway.

Direct Connect não significa que o tráfego esteja automaticamente criptografado.

### VPC Endpoint Policies

Restringem quais recursos, identidades e ações podem ser acessados por meio de um endpoint.

Uma Endpoint Policy não concede acesso independentemente das demais políticas IAM.

A política do endpoint S3 deve permitir:

- Buckets de dados do cliente.
- Buckets Databricks necessários para artefatos.
- Buckets regionais necessários ao funcionamento da plataforma.

Restringir apenas aos buckets de negócio pode impedir a inicialização de clusters.

### Defense-in-Depth

| Camada | Proteção |
|---|---|
| SCC | Reduz exposição de conexões inbound |
| Firewall | Restringe destinos externos |
| Endpoint Policies | Restringe acesso por endpoints AWS |
| Unity Catalog | Governança e autorização |
| Audit Logs | Detecção e investigação |

---

## 3.3 — AWS PrivateLink

PrivateLink fornece conectividade privada entre recursos e serviços sem depender de acesso público para os caminhos configurados.

### Pré-requisitos para Classic

- Enterprise Tier.
- Customer-Managed VPC.
- Secure Cluster Connectivity.
- VPC Interface Endpoints.
- Configuração de DNS privado.

### Front-End vs. Back-End PrivateLink

| Tipo | Comunicação |
|---|---|
| Front-End PrivateLink | Usuários para Workspace |
| Back-End PrivateLink | Classic Compute para Control Plane |

Arquitetura:

    Corporate Users
        |
    Front-End PrivateLink
        |
    Databricks Control Plane
        |
    Back-End PrivateLink
        |
    Classic Compute Plane

### Back-End PrivateLink

Exige dois endpoints:

| Endpoint | Porta |
|---|---|
| Workspace REST API | TCP 443 |
| SCC Relay | TCP 6666 |

Ambos devem ser registrados na conta Databricks e associados à Network Configuration.

### Front-End PrivateLink

Permite que usuários corporativos acessem o workspace por conectividade privada.

Pode utilizar:

- Corporate VPN.
- Direct Connect.
- Transit VPC.
- Route 53 Resolver.
- Private Hosted Zones.

### Private Access Settings

| Parâmetro | Comportamento |
|---|---|
| `public_access_enabled: true` | Permite acesso público e privado |
| `public_access_enabled: false` | Restringe ao acesso privado |
| `private_access_level: ACCOUNT` | Endpoints elegíveis registrados na conta |
| `private_access_level: ENDPOINT` | Apenas endpoints explicitamente autorizados |

Sem PAS, o workspace utiliza acesso público e não aceita o acesso privado de front-end correspondente.

Com PAS associado, o padrão de `public_access_enabled` é `false`.

### Implantação segura

1. Configurar Back-End PrivateLink.
2. Validar conectividade dos clusters.
3. Configurar Front-End PrivateLink mantendo acesso público temporariamente.
4. Validar DNS privado.
5. Validar SSO.
6. Validar acesso administrativo.
7. Desabilitar acesso público.

Desabilitar acesso público antes da validação pode bloquear todos os administradores.

### Arquitetura Private-Only

    Front-End PrivateLink
        + Back-End PrivateLink
        + public_access_enabled = false
        + private_access_level = ENDPOINT
        + Egress restrito
        + VPC Endpoints necessários

PrivateLink sozinho não garante isolamento completo de todas as dependências externas.

Back-End PrivateLink de Classic não fornece conectividade privada para Serverless Compute.

---

## 3.4 — Serverless Networking

Serverless Compute executa na infraestrutura Databricks. O cliente não controla diretamente sua VPC, Security Groups ou Route Tables.

### Principais mecanismos

| Mecanismo | Responsabilidade |
|---|---|
| NCC | Define como o Serverless se conecta aos recursos |
| Egress Network Policy | Define quais destinos podem ser acessados |

### Network Connectivity Configuration

NCC é um objeto regional configurado no nível da conta Databricks.

Pode ser compartilhado por múltiplos workspaces.

### Limites

| Recurso | Limite apresentado no curso |
|---|---:|
| Workspaces por NCC | 50 |
| NCCs por região e conta | 20 |
| S3 Private Endpoints por região | 30 |
| Customer VPC Resource Endpoints por região | 100 |

### Descontinuação dos Stable IPs

Segundo o curso, as listas legadas de Serverless Stable IPs foram descontinuadas em 25 de maio de 2026.

A substituição consiste em consumir automaticamente os IPs publicados pelo Databricks em um endpoint JSON.

    Published JSON Endpoint
        |
        Automatic Synchronization
        |
        Firewall Allow-List

Um erro HTTP 403 após essa mudança pode indicar uma lista de IPs desatualizada.

### Private Endpoint Rules

Permitem conectividade privada entre Serverless Compute e recursos AWS suportados.

Exemplos:

- Amazon S3.
- DynamoDB.
- Amazon RDS.
- Amazon Redshift.
- Serviços privados do cliente.

Segundo o curso, Private Endpoint Rules para recursos AWS gerenciados estavam em Public Preview, exigindo Enterprise e habilitação pela equipe de conta.

### Network Load Balancer Pattern

    Serverless Compute
        |
    NCC Private Endpoint Rule
        |
    AWS PrivateLink
        |
    Network Load Balancer
        |
    Private Customer Service

### S3 Private Connectivity

Bucket Policies podem restringir acesso a endpoints autorizados utilizando:

    aws:SourceVpce

A conectividade privada não substitui IAM, Bucket Policies, KMS Key Policies ou Unity Catalog Grants.

### Egress Network Policies

| Modo | Comportamento |
|---|---|
| Full Access | Sem restrição de destinos pela Network Policy |
| Restricted Access | Apenas destinos autorizados |

Restricted Access pode permitir FQDNs, destinos de armazenamento e recursos acessíveis por NCC Private Endpoints.

### Enforcement Modes

| Modo | Bloqueia tráfego? | Evento |
|---|---|---|
| DRY_RUN | Não | DRY_RUN_DENIAL |
| ENFORCED | Sim | DROP |

O modo padrão é `ENFORCED`.

Configure explicitamente `DRY_RUN` para testar uma política e confirme a configuração antes de associá-la ao workspace.

### Monitoramento

System Table:

    system.access.outbound_network

Principais colunas:

| Coluna | Finalidade |
|---|---|
| `access_type` | Tipo de bloqueio |
| `destination` | Destino |
| `destination_type` | DNS, IP ou STORAGE |
| `network_source_type` | Produto que originou o tráfego |

Consulta:

    SELECT
        destination,
        destination_type,
        network_source_type,
        COUNT(*) AS denial_count
    FROM system.access.outbound_network
    WHERE access_type = 'DRY_RUN_DENIAL'
    GROUP BY
        destination,
        destination_type,
        network_source_type
    ORDER BY denial_count DESC;

Substitua `DRY_RUN_DENIAL` por `DROP` para investigar bloqueios reais.

### Rollout seguro

1. Configurar Restricted Access.
2. Definir explicitamente DRY_RUN.
3. Validar a configuração.
4. Executar workloads representativos.
5. Investigar eventos DRY_RUN_DENIAL.
6. Autorizar dependências legítimas.
7. Alterar para ENFORCED.
8. Monitorar eventos DROP.

A tabela registra apenas denials, não conexões bem-sucedidas.

A ausência de registros não comprova que os workloads estão funcionando.

---

## 3.5 — Customer-Managed Keys

Customer-Managed Keys permitem que o cliente controle as chaves de criptografia utilizadas por recursos Databricks.

As chaves permanecem na conta AWS do cliente, dentro do AWS KMS.

### Tipos de CMK

| Tipo | Responsabilidade |
|---|---|
| Managed Services Key | Dados de serviços gerenciados |
| Workspace Storage Key | Armazenamento Classic e EBS opcional |

### Escopo da criptografia

| Recurso | Configuração |
|---|---|
| Notebooks | Managed Services Key |
| Workspace Secrets | Managed Services Key |
| SQL History | Managed Services Key |
| Dashboards | Managed Services Key |
| Genie | Managed Services Key |
| Git Credentials | Managed Services Key |
| Serverless Default Storage | Managed Services Key |
| Classic Root Bucket | Workspace Storage Key |
| Classic EBS | Workspace Storage Key opcional |
| Customer S3 Data Lake | SSE-KMS separado |
| Lakebase | CMK específico do Lakebase |

Serverless Workspace necessita apenas da Managed Services Key para a configuração de CMK no nível do workspace.

### Permissões KMS

Managed Services Key utiliza permissões documentadas como:

- `kms:Encrypt`
- `kms:Decrypt`
- `kms:GenerateDataKey*`
- `kms:DescribeKey`

Workspace Storage Key pode exigir permissões adicionais de grants para EC2 e EBS.

### Chave única vs. chaves separadas

| Característica | Chave única | Chaves separadas |
|---|---|---|
| Administração | Mais simples | Mais complexa |
| Revogação independente | Não | Sim |
| Rotação independente | Não | Sim |
| Blast Radius | Maior | Menor |
| Isolamento | Menor | Maior |

A mesma chave pode ser utilizada para os dois tipos de configuração.

### Revogação

Desabilitar a chave, remover permissões ou revogar grants pode tornar dados protegidos inacessíveis.

Excluir definitivamente a chave pode tornar os dados irrecuperáveis.

A rotação automática de material criptográfico não é equivalente à substituição do ARN da chave configurada.

### Implantação

Prefira configurar CMK durante a criação do workspace.

Segundo o curso, ao adicionar posteriormente:

- É necessário encerrar os computes em execução.
- Workspace Storage Key pode levar até 24 horas para atualização.

### Monitoramento

Utilize CloudTrail e EventBridge.

| Evento | Risco |
|---|---|
| PutKeyPolicy | Alteração de permissões |
| DisableKey | Indisponibilidade |
| ScheduleKeyDeletion | Possível perda definitiva |
| CreateGrant | Nova autorização |
| RevokeGrant | Remoção de autorização |

---

## 3.6 — Compliance Posture on AWS

### Compliance Security Profile

CSP estabelece uma configuração de segurança reforçada para workloads regulados.

| Controle | Requisito |
|---|---|
| Imagens de compute | CIS Level 1 |
| Criptografia | Módulos validados FIPS 140 |
| Instâncias | AWS Nitro |
| Comunicação | TLS 1.2 ou superior |
| Conectividade FIPS | TCP 2443 |

### Enhanced Security Monitoring

ESM fornece:

- Monitoramento adicional de segurança.
- Agentes de monitoramento.
- Telemetria de infraestrutura.
- Logs de segurança.
- Evidências para investigação.

### Automatic Cluster Update

Permite atualizações de infraestrutura de compute para manutenção e segurança.

### Comparação de controles

| Recurso | Responsabilidade |
|---|---|
| CSP | Reforçar a configuração de segurança |
| ESM | Monitorar segurança da infraestrutura |
| Automatic Cluster Update | Manter infraestrutura atualizada |
| CMK | Controlar chaves de criptografia |
| PrivateLink | Conectividade privada |
| Unity Catalog | Governança e autorização |

CSP e ESM estão associados ao Enhanced Security and Compliance add-on ou Mission Critical add-on, conforme o curso.

### Padrões de compliance

| Padrão | Aplicação |
|---|---|
| HIPAA | Saúde |
| PCI-DSS | Dados de cartões |
| FedRAMP Moderate | Governo federal dos EUA |
| FedRAMP High | Governo federal dos EUA, maior impacto |
| HITRUST | Segurança e gestão de riscos |
| IRAP | Governo australiano |
| C5 | Segurança cloud alemã |
| K-FSI | Setor financeiro sul-coreano |
| ISMAP | Governo japonês |
| TISAX | Indústria automotiva |
| CCCS Medium | Segurança cloud canadense |
| UK Cyber Essentials Plus | Segurança cibernética britânica |
| DoD IL5 | Departamento de Defesa dos EUA |

### AWS GovCloud

- CSP habilitado por padrão.
- FedRAMP High associado aos deployments GovCloud apresentados no curso.
- DoD IL5 exclusivo do Databricks for AWS GovCloud DoD.
- Região referenciada: `us-gov-west-1`.

### Irreversibilidade do CSP

CSP deve ser tratado como uma decisão arquitetural permanente.

Após processar dados regulados, não é possível remover o perfil ou seus padrões individuais, segundo o curso.

Para retornar a um ambiente sem CSP, é necessário criar outro workspace e realizar uma migração governada.

### Account-Level Defaults

Podem configurar automaticamente novos workspaces com:

- Compliance Security Profile.
- Enhanced Security Monitoring.
- Automatic Cluster Update.

Não presuma que workspaces existentes receberão automaticamente todas essas configurações.

### Impacto operacional

Antes de habilitar CSP, revise:

- Compute Policies.
- Instance Pools.
- Fleet Instance Types.
- Compatibilidade com AWS Nitro.
- Firewall e porta TCP 2443.
- Integrações PAT.
- Custos adicionais.

### Scoped Personal Access Tokens

Scoped PATs restringem quais operações de API um token pode executar.

Segundo o curso:

- GA em abril de 2026.
- Suporte anunciado para workspaces CSP.
- Automatic Scoping em Preview.

Automatic Scoping analisa as operações realizadas pelo token e reduz seus escopos.

Integrações com operações pouco frequentes devem ser avaliadas antes de restringir tokens.

Prefira OAuth temporário quando suportado.

### Evidências de compliance

| Fonte | Evidência |
|---|---|
| `system.access.audit` | Atividades Databricks |
| S3 Audit Delivery | Retenção de auditoria |
| CloudTrail | Operações AWS |
| AWS Config | Histórico de configurações |
| ESM | Telemetria de segurança |
| Terraform | Configurações declaradas |
| CSP Configuration | Evidência de habilitação |

CloudTrail identifica quem realizou uma operação AWS e quando.

AWS Config registra como os recursos estavam configurados e como essas configurações mudaram.

### Shared Responsibility

CSP não torna automaticamente uma organização compliant.

O cliente continua responsável por:

- Governança de dados.
- Controle de acesso.
- Classificação de dados.
- Configurações de rede.
- Administração de chaves.
- Procedimentos operacionais.
- Retenção de evidências.
- Obrigações regulatórias.

---

# Exam Cheat Sheet

## Arquitetura e infraestrutura

| Pergunta | Resposta |
|---|---|
| Onde executa o Control Plane? | Conta AWS do Databricks |
| Onde executa Classic Compute? | Conta AWS do cliente |
| Onde executa Serverless Compute? | Conta AWS do Databricks |
| Classic e Serverless podem coexistir? | Sim |
| Classic acessa Default Storage? | Não |
| Credential Configuration é obrigatória para Classic? | Sim |
| Storage Configuration é obrigatória para Classic? | Sim |
| Network Configuration é obrigatória? | Não |
| É possível alterar a região do workspace? | Não |
| É possível alterar o Root Bucket? | Não |
| É possível converter diretamente Managed VPC para Customer-Managed VPC? | Não |
| Quantos metastores existem por região? | Um |
| Qual a precedência de Managed Storage? | Schema > Catalog > Metastore |

## IAM e Unity Catalog

| Pergunta | Resposta |
|---|---|
| Qual política define quem assume uma role? | Trust Policy |
| Qual política define as ações permitidas? | Permissions Policy |
| Qual problema o External ID ajuda a evitar? | Confused Deputy |
| SCP concede permissões? | Não |
| Storage Credential exige Self-Assumption? | Sim |
| Qual credencial é utilizada para armazenamento? | Storage Credential |
| Qual credencial é utilizada para APIs AWS? | Service Credential |
| Instance Profile funciona em Serverless? | Não |
| O que compõe uma External Location? | Storage Credential e Storage Path |
| AWS Glue Foreign Catalog permite escrita? | Não, segundo o curso |
| IAM Policy é sempre suficiente para acessar S3 cross-account? | Não |

## Compute Economics

| Pergunta | Resposta |
|---|---|
| Qual compute possui menor tarifa DBU, Jobs ou All-Purpose? | Jobs Compute |
| Qual arquitetura utiliza Graviton? | Arm64 |
| Qual identificador indica NVMe local? | d |
| Fleet sem d exige EBS? | Sim |
| Qual tamanho mínimo de Fleet? | xlarge |
| Qual o padrão de first_on_demand na API? | 0 |
| Qual valor protege o driver com On-Demand? | 1 |
| Qual configuração permite fallback de Spot? | SPOT_WITH_FALLBACK |
| Quais tags são propagadas quando existe Instance Pool? | Pool Tags |
| Quem ativa Cost Allocation Tags? | Conta payer/management |

## Auditoria e automação

| Pergunta | Resposta |
|---|---|
| Qual tabela registra atividades Databricks? | system.access.audit |
| Qual tabela registra consumo de DBUs? | system.billing.usage |
| Qual tabela registra preços de lista? | system.billing.list_prices |
| Qual serviço registra operações AWS? | CloudTrail |
| Qual serviço registra histórico de configurações AWS? | AWS Config |
| CloudTrail registra objetos S3 automaticamente? | Não, exige Data Events |
| Qual ferramenta gerencia infraestrutura? | Terraform |
| Qual ferramenta gerencia workloads? | Automation Bundles |
| Qual mecanismo elimina credenciais permanentes no CI/CD? | OAuth Workload Identity Federation |
| Qual Exit Code Terraform indica alterações? | 2 |

## Networking

| Pergunta | Resposta |
|---|---|
| Quantas subnets privadas são necessárias? | Pelo menos duas |
| As subnets devem estar em AZs diferentes? | Sim |
| Quantos IPs cada nó Classic utiliza? | Dois |
| Quantos IPs a AWS reserva por subnet? | Cinco |
| Quantos nós teóricos cabem em uma /26? | 29 |
| Qual o tipo recomendado de endpoint S3? | Gateway Endpoint |
| Qual o tipo recomendado de endpoint STS? | Interface Endpoint |
| Qual o tipo recomendado de endpoint Kinesis? | Interface Endpoint |
| Qual PrivateLink conecta usuários ao workspace? | Front-End |
| Qual PrivateLink conecta Classic ao Control Plane? | Back-End |
| Quantos endpoints Back-End PrivateLink exige? | Dois |
| Qual a porta do SCC Relay via PrivateLink? | 6666 |
| Qual configuração restringe endpoints específicos? | private_access_level = ENDPOINT |
| Qual configuração desabilita acesso público? | public_access_enabled = false |

## Serverless Networking

| Pergunta | Resposta |
|---|---|
| Qual objeto define conectividade Serverless? | NCC |
| Qual objeto restringe destinos Serverless? | Egress Network Policy |
| Quantos workspaces podem compartilhar uma NCC? | 50 |
| Quantas NCCs por região e conta? | 20 |
| Qual o modo padrão de enforcement? | ENFORCED |
| Qual modo permite testar sem bloquear? | DRY_RUN |
| Qual evento representa bloqueio potencial? | DRY_RUN_DENIAL |
| Qual evento representa bloqueio real? | DROP |
| Qual tabela registra denials? | system.access.outbound_network |
| A tabela registra conexões permitidas? | Não |
| Classic PrivateLink atende Serverless Compute? | Não |

## Criptografia e compliance

| Pergunta | Resposta |
|---|---|
| Onde ficam as Customer-Managed Keys? | AWS KMS na conta do cliente |
| Qual chave protege notebooks e secrets? | Managed Services Key |
| Qual chave protege Classic Root Bucket? | Workspace Storage Key |
| Qual chave protege Serverless Default Storage? | Managed Services Key |
| Qual chave pode proteger Classic EBS? | Workspace Storage Key |
| CMK do workspace protege automaticamente todos os buckets externos? | Não |
| Qual perfil reforça a segurança do workspace? | CSP |
| Qual recurso fornece monitoramento adicional? | ESM |
| Qual benchmark de hardening é utilizado? | CIS Level 1 |
| Qual padrão valida módulos criptográficos? | FIPS 140 |
| Qual família de infraestrutura é exigida pelo CSP? | AWS Nitro |
| Qual versão mínima de TLS? | TLS 1.2 |
| Qual porta é necessária para FIPS? | TCP 2443 |
| CSP torna automaticamente a organização compliant? | Não |
| Qual ambiente suporta DoD IL5? | Databricks for AWS GovCloud DoD |

---

# 50 Potential Exam Traps

## Módulo 1

1. O Control Plane sempre executa na conta AWS do Databricks.
2. Classic Compute e Serverless Compute podem coexistir.
3. Classic Compute não consegue acessar Serverless Default Storage.
4. Serverless Workspace não exige IAM Role, Root Bucket ou VPC do cliente para implantação inicial.
5. Credential Configuration e Storage Configuration são obrigatórias para Classic, enquanto Network Configuration é opcional.
6. A região AWS e o Root Bucket não podem ser alterados diretamente.
7. Databricks-Managed VPC não pode ser convertida diretamente para Customer-Managed VPC.
8. Existe um metastore por região, não necessariamente um por workspace.
9. A precedência de Managed Storage é Schema > Catalog > Metastore.
10. Sem Managed Storage aplicável, a criação de objetos gerenciados falha.
11. DBFS Mounts devem ser substituídos por External Locations.
12. Fleet começa em xlarge, não em large.
13. Fleet sem o identificador d exige configuração de EBS.
14. Graviton utiliza Arm64, não x86.
15. O valor padrão de first_on_demand na API é 0, portanto configure 1 para proteger o driver.
16. Instance Pools propagam suas próprias tags para a infraestrutura AWS.
17. Cost Allocation Tags devem ser ativadas na conta payer/management.

## Módulo 2

18. Trust Policy define quem assume a role, enquanto Permissions Policy define o que a role pode executar.
19. External ID protege contra o Confused Deputy Problem.
20. SCP não concede permissões, apenas limita permissões disponíveis.
21. A Master Role do Unity Catalog é diferente da identidade de provisionamento do workspace.
22. Storage Credentials exigem Self-Assuming Roles.
23. Utilize o External ID retornado durante a criação da Storage Credential.
24. Service Credentials são destinadas a serviços AWS, não ao acesso principal de dados S3.
25. Instance Profiles não oferecem a mesma governança por usuário do Unity Catalog.
26. AWS Glue Foreign Catalog é read-only no contexto apresentado.
27. Acesso direto ao Hive Metastore legado pode contornar a governança do Unity Catalog.
28. IAM Policy isoladamente pode ser insuficiente para acesso cross-account ao S3.
29. Uma tentativa cross-account de AssumeRole negada pode não aparecer no CloudTrail da conta do cliente.
30. CloudTrail exige Data Events para registrar operações em objetos S3.
31. List Prices não representam necessariamente o faturamento contratado.
32. Terraform gerencia a plataforma, enquanto Automation Bundles gerenciam workloads.
33. Exit Code 2 do Terraform indica alterações, não erro.

## Módulo 3

34. Cada nó Classic utiliza dois endereços IP.
35. SCC não elimina a necessidade de comunicação interna entre os nós.
36. Security Groups podem exigir regras autorreferenciadas de ingress e egress.
37. S3 Endpoint Policies precisam permitir os buckets Databricks necessários ao funcionamento da plataforma.
38. Endpoint Policies restringem permissões, mas não concedem acesso independentemente.
39. Back-End PrivateLink exige endpoints REST API e SCC Relay.
40. A ausência de PAS é diferente de PAS com acesso público desabilitado.
41. Valide DNS privado, SSO e acesso administrativo antes de desabilitar acesso público.
42. Classic PrivateLink não fornece conectividade privada para Serverless Compute.
43. NCC define conectividade, enquanto Egress Network Policy define destinos permitidos.
44. Published Egress IPs não representam conectividade privada.
45. Restricted Network Policy utiliza ENFORCED por padrão.
46. A tabela system.access.outbound_network registra apenas denials.
47. Managed Services Key protege Serverless Default Storage.
48. Workspace Storage Key não protege EBS Serverless.
49. CSP restringe instâncias a Nitro e exige conectividade FIPS na porta TCP 2443.
50. Habilitar CSP não torna automaticamente a organização compliant.

---

# Comparações essenciais

| Conceito A | Conceito B | Diferença |
|---|---|---|
| Control Plane | Compute Plane | Gerenciamento vs. execução |
| Classic | Serverless | Compute no cliente vs. Databricks |
| Trust Policy | Permissions Policy | Quem assume vs. o que executa |
| Storage Credential | Service Credential | Armazenamento vs. serviços AWS |
| Storage Credential | External Location | Identidade vs. identidade e caminho |
| Service Credential | Instance Profile | Governança UC vs. identidade EC2 |
| Terraform | Bundles | Plataforma vs. workloads |
| Front-End PrivateLink | Back-End PrivateLink | Usuário vs. compute |
| NCC | Egress Network Policy | Conectividade vs. destinos permitidos |
| DRY_RUN | ENFORCED | Simulação vs. bloqueio |
| DRY_RUN_DENIAL | DROP | Bloqueio potencial vs. real |
| Managed Services Key | Workspace Storage Key | Serviços gerenciados vs. armazenamento Classic |
| CSP | ESM | Hardening vs. monitoramento |
| CloudTrail | AWS Config | Operações vs. configurações |
| RPO | RTO | Perda aceitável vs. tempo de recuperação |

---

# Números importantes

| Número | Significado |
|---|---|
| 2 | Subnets privadas mínimas em AZs diferentes |
| 2 | IPs por nó Classic |
| 5 | IPs reservados pela AWS por subnet |
| 29 | Nós teóricos em uma subnet /26 |
| 125 | Nós teóricos em uma subnet /24 |
| 1021 | Nós teóricos em uma subnet /21 |
| 16381 | Nós teóricos em uma subnet /17 |
| 50 | Workspaces por NCC |
| 20 | NCCs por região e conta |
| 30 | S3 Private Endpoints por região |
| 100 | Customer VPC Resource Endpoints por região |
| 48 horas | Tempo de ativação de Cost Allocation Tags |
| 24 horas | Possível tempo de atualização da Workspace Storage Key |
| 16.2+ | DBR com suporte completo a Service Credentials |
| 1 | Valor recomendado de first_on_demand |
| 0 | Valor padrão de first_on_demand na API |
| 443 | HTTPS e Workspace REST API |
| 6666 | SCC Relay via PrivateLink |
| 2443 | Conectividade FIPS |
| 5432 | Lakebase |

---

# System Tables importantes

| System Table | Finalidade |
|---|---|
| `system.billing.usage` | Consumo de DBUs |
| `system.billing.list_prices` | Preços de lista |
| `system.access.audit` | Auditoria Databricks |
| `system.access.outbound_network` | Denials de rede Serverless |

---

# Principais siglas

| Sigla | Significado |
|---|---|
| DBU | Databricks Unit |
| DBR | Databricks Runtime |
| UC | Unity Catalog |
| IAM | Identity and Access Management |
| STS | Security Token Service |
| SCP | Service Control Policy |
| VPC | Virtual Private Cloud |
| AZ | Availability Zone |
| SCC | Secure Cluster Connectivity |
| NCC | Network Connectivity Configuration |
| PAS | Private Access Settings |
| NLB | Network Load Balancer |
| TGW | Transit Gateway |
| FQDN | Fully Qualified Domain Name |
| CMK | Customer-Managed Key |
| KMS | Key Management Service |
| CSP | Compliance Security Profile |
| ESM | Enhanced Security Monitoring |
| CIS | Center for Internet Security |
| FIPS | Federal Information Processing Standards |
| TLS | Transport Layer Security |
| PAT | Personal Access Token |
| OIDC | OpenID Connect |
| CUR | Cost and Usage Report |
| SIEM | Security Information and Event Management |
| RPO | Recovery Point Objective |
| RTO | Recovery Time Objective |
| IaC | Infrastructure as Code |
| EDP | Enterprise Discount Program |
| GA | General Availability |

---

# Arquitetura consolidada de referência

    Databricks Account
        |
        Control Plane
        |
        Unity Catalog
        |
        |-- Catalogs
        |-- Schemas
        |-- Storage Credentials
        |-- Service Credentials
        |-- External Locations
        |
        |-- Serverless Compute
        |       |
        |       NCC
        |       Egress Network Policies
        |       Private Endpoint Rules
        |
        |-- Classic Compute
                |
                Customer AWS Account
                |
                Customer-Managed VPC
                |
                |-- Private Subnets
                |-- EC2
                |-- EBS
                |-- Security Groups
                |-- SCC
                |-- Back-End PrivateLink
                |-- Network Firewall
                |-- VPC Endpoints

    Shared Data Lake
        |
        Amazon S3
        |
        IAM Roles
        KMS
        Unity Catalog

    Security and Compliance
        |
        CSP
        ESM
        Automatic Cluster Update
        CMK
        Scoped PATs
        OAuth

    Monitoring and FinOps
        |
        Databricks System Tables
        S3 Audit Delivery
        AWS CloudTrail
        AWS Config
        AWS CUR
        EventBridge
        SIEM

    Automation
        |
        Terraform
        Declarative Automation Bundles
        GitHub Actions / GitLab CI
        OAuth Workload Identity Federation

---

# Priorização dos estudos

## Prioridade muito alta

- Cross-Account IAM.
- Trust Policies e Permissions Policies.
- Storage Credentials.
- Service Credentials.
- Self-Assuming Roles.
- Customer-Managed VPC.
- AWS PrivateLink.
- Private Access Settings.
- Serverless Networking.
- NCC.
- Egress Network Policies.
- Customer-Managed Keys.

## Prioridade alta

- Compliance Security Profile.
- Classic Workspace Configurations.
- Compute Economics.
- Fleet Instance Types.
- Spot Instances.
- Audit Integrations.
- Billing Integrations.
- Terraform.
- OAuth Workload Identity Federation.

## Prioridade média

- Account Setup.
- Unity Catalog Fundamentals.
- Disaster Recovery.
- Catalog Integrations.
- Well-Architected Framework.

---

# Regra geral para questões de arquitetura

Ao analisar uma questão, identifique:

1. Onde o processamento está sendo executado.
2. Qual identidade realiza a operação.
3. Qual política autoriza a operação.
4. Qual caminho de rede está sendo utilizado.
5. Qual mecanismo governa o acesso aos dados.
6. Qual chave protege os recursos.
7. Qual mecanismo registra evidências.
8. Qual ferramenta deve automatizar a configuração.
9. Quais custos são gerados.
10. Quais requisitos de segurança e compliance precisam ser atendidos.

A arquitetura Databricks na AWS combina infraestrutura, identidade, governança, networking, criptografia, auditoria, automação e otimização de custos.

Nenhum desses componentes substitui completamente os demais.

---

# Observações

- Este resumo consolida as 18 aulas dos módulos 1, 2 e 3.
- As datas, quotas, requisitos comerciais e status de disponibilidade foram mantidos conforme o material estudado, sem validação externa.
- As possíveis pegadinhas são interpretações para preparação, não questões oficiais da avaliação.
- A priorização dos estudos é uma recomendação, não uma distribuição oficial das questões.
- Os termos técnicos foram preservados em inglês para facilitar a identificação durante a avaliação.
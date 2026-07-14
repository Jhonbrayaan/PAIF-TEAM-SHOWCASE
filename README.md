# PAIF-TEAM-SHOWCASE
A central place showcasing everything our team built throughout the FIAP .NET Systems Architecture postgraduate program, including project documentation, architecture, diagrams, and links to all original repositories.

# FIAP Cloud Games (FCG) — Projeto PAIF Team

Documentação de portfólio do **Tech Challenge**, projeto desenvolvido ao longo da Pós-graduação em Arquitetura de Sistemas .NET da FIAP, pelo grupo **PAIF Team**. Fiz parte desse grupo durante as quatro fases do desafio e também no hackathon do curso.

Este documento é um resumo guiado; todo o código-fonte está nos repositórios da organização do grupo no GitHub:

**https://github.com/PAIFteam** — "Grupo de Arquitetura de Sistemas .NET - FIAP" (descrição da própria organização).

## O projeto: FIAP Cloud Games

Estudo de caso conduzido em 4 fases: a FIAP lança uma plataforma fictícia de venda de jogos digitais e gestão de servidores para partidas online — a FIAP Cloud Games (FCG). A cada fase, a arquitetura evolui: de um monolito .NET a uma solução cloud-native completa, com microsserviços, mensageria, serverless, cache, busca e CI/CD.

## Arquitetura (estado final, Fase 4)

```mermaid
flowchart TB
    Client([Clientes])
    APIM[API Management / Ingress Controller]

    subgraph AKS["Azure Kubernetes Service"]
        Users[Users API]
        Catalog[Catalog API]
        SalesCart[SalesCart API]
        Payments[Payments API]
        Notifications[Notifications API]
        MQ{{RabbitMQ / Kafka}}
    end

    SQL[(SQL Server)]
    Mongo[(MongoDB)]
    Redis[(Redis)]
    ES[(Elasticsearch)]

    Client --> APIM
    APIM --> Users
    APIM --> Catalog
    APIM --> SalesCart
    APIM --> Payments

    Users -- UserCreatedEvent --> MQ
    Catalog -- OrderPlacedEvent --> MQ
    Payments -- PaymentProcessedEvent --> MQ
    MQ --> Notifications

    Users --> SQL
    Payments --> SQL
    Catalog --> SQL
    Catalog --> ES
    SalesCart --> Mongo
    SalesCart --> Redis
```

Este diagrama representa o estado mais evoluído do sistema (a partir da Fase 4): entrada via API Management/Ingress, cinco microsserviços rodando no AKS, comunicação assíncrona via RabbitMQ/Kafka com os três eventos definidos na Fase 2 (`UserCreatedEvent`, `OrderPlacedEvent`, `PaymentProcessedEvent`), e persistência poliglota — SQL Server para os dados relacionais, MongoDB para o carrinho de compras, Redis como cache e Elasticsearch para a busca de jogos no catálogo.

## Repositórios (organização PAIFteam)

| Repositório | Papel no sistema |
|---|---|
| [Users-API](https://github.com/PAIFteam/Users-API) | Cadastro, autenticação (JWT) e autorização de usuários |
| [Catalog-API](https://github.com/PAIFteam/Catalog-API) | Catálogo de jogos: CRUD, busca (Elasticsearch a partir da Fase 4) e início do fluxo de compra |
| [Payments-API](https://github.com/PAIFteam/Payments-API) | Processamento (simulado) de pagamentos |
| [Notifications-API](https://github.com/PAIFteam/Notifications-API) | Envio (simulado) de e-mails de boas-vindas e confirmação de compra |
| [SalesCart-API](https://github.com/PAIFteam/SalesCart-API) | Carrinho de compras — descrito no próprio repositório como "o carrinho de Venda da Paif Games", com persistência desacoplada em MongoDB |
| [Platform-INFRA](https://github.com/PAIFteam/Platform-INFRA) | Infraestrutura e orquestração compartilhada do projeto |

Todos os repositórios de API são em C#/.NET, sob licença MIT.

## As 4 fases do Tech Challenge

### Fase 1 — MVP monolítico
API REST em .NET 8 para cadastro de usuários e biblioteca de jogos adquiridos, servindo de base para as fases seguintes. Exigências centrais: autenticação JWT com dois papéis (Usuário e Administrador), Entity Framework Core com migrations, documentação via Swagger, testes unitários com TDD/BDD em ao menos um módulo, e modelagem de domínio via Event Storming (DDD). A arquitetura era propositalmente monolítica nesta fase, para viabilizar um MVP ágil.

### Fase 2 — Microsserviços orientados a eventos
Refatoração do monolito em 4 microsserviços independentes — Usuários, Catálogo, Pagamentos e Notificações —, cada um em seu próprio repositório Git. Comunicação assíncrona via RabbitMQ/Kafka: o cadastro de usuário publica um `UserCreatedEvent` (consumido pelo serviço de notificações), e a compra de um jogo encadeia `OrderPlacedEvent` → `PaymentProcessedEvent` entre Catálogo, Pagamentos e Notificações. Cada serviço containerizado com Docker (multi-stage build) e manifests Kubernetes próprios (Deployments, ConfigMaps e Secrets). Os 4 microsserviços exigidos nesta fase (Users-API, Catalog-API, Payments-API, Notifications-API) existem hoje como repositórios distintos na organização, confirmando essa separação.

### Fase 3 — Serverless, API Gateway e observabilidade
Evolução para (ao menos) três microsserviços — Usuários, Jogos e Pagamentos —, com funções serverless (AWS Lambda/Azure Functions) para processos assíncronos, um API Gateway central, event sourcing (ou equivalente, como audit log/temporal tables) e observabilidade com rastreamento distribuído.

> **Avaliação recebida (texto original da banca):**
>
> "Parabéns pela entrega. O grupo apresentou uma solução muito bem estruturada, com arquitetura consistente de microsserviços, boa organização dos serviços e uso adequado de mensageria para desacoplamento. A presença dos diagramas de arquitetura e de fluxo de comunicação demonstra maturidade na documentação, e a execução em ambiente cloud com demonstração completa dos requisitos reforça a qualidade do trabalho. Trata-se de uma entrega excelente.
> Um ponto importante a destacar é o atendimento ao critério de event sourcing ou equivalente. A utilização de audit log para histórico de pagamentos atende bem a esse requisito, permitindo rastreabilidade das mudanças de estado e análise temporal das operações. Esse é um aspecto relevante do desafio e foi corretamente implementado pelo grupo.
> Em relação à observabilidade, há logging de aplicação, porém ainda sem evidências de centralização e correlação ponta a ponta entre serviços. A ausência de rastreamento distribuído limita a capacidade de diagnóstico em cenários mais complexos. Além disso, não foram identificados componentes serverless com execução automática por eventos, o que representa uma oportunidade de evolução.
> O vídeo atende ao objetivo, mas poderia explorar melhor os detalhes da solução. Continuem se dedicando ao longo do curso e aprofundando esses pontos para elevar ainda mais o nível técnico das entregas."

### Fase 4 — Solução cloud-native completa
Produção em Kubernetes gerenciado na nuvem, pipeline de CI/CD multi-cloud, persistência poliglota com NoSQL, cache distribuído, busca avançada com Elasticsearch e gestão de segredos sem credenciais hardcoded.

> **Avaliação recebida (texto original da banca):**
>
> "O grupo apresentou uma entrega extremamente madura e tecnicamente muito consistente, demonstrando domínio avançado dos principais conceitos de cloud-native. A apresentação foi bastante completa e trouxe evidências práticas muito relevantes da infraestrutura no AKS, do uso de Ingress Controller, API Management, pipelines centralizadas no Azure DevOps, security scan automatizado e rolling update sem downtime. Outro ponto de destaque foi a qualidade da modelagem arquitetural, especialmente no uso do MongoDB para persistência desacoplada do carrinho de compras e do Redis para cache de cupons, demonstrando preocupação real com performance, escalabilidade e desacoplamento do banco relacional. No geral, trata-se de uma entrega extremamente forte, profissional e muito próxima de um ambiente corporativo real de produção."

*(Associei cada feedback à fase cujo escopo técnico ele descreve — mensageria/event sourcing/serverless aponta para a Fase 3, e AKS/CI-CD/MongoDB/Redis para a Fase 4 — já que os textos não vieram rotulados por fase.)*

## Fase 5 (Hackathon) — Conexão Solidária

Desafio à parte dentro da mesma pós-graduação — os próprios repositórios o identificam como "Fase 5 (Hackathon)": uma plataforma para a ONG fictícia "Esperança Solidária" gerenciar doadores, campanhas de arrecadação e doações.

A solução foi dividida em dois serviços, cada um em seu repositório, seguindo Clean Architecture (camadas API / Core / Infra em ambos):

- **[OngES-Core](https://github.com/PAIFteam/OngES-Core)** — API principal: cadastro e login de usuários (JWT, RBAC com papéis **Gestor** e **Doador**, senha com hash PBKDF2-SHA256), CRUD de campanhas e registro de doações. Ao registrar uma doação, publica um evento `DonationReceivedEvent` no RabbitMQ em vez de atualizar o saldo diretamente.
- **[OngES-Worker](https://github.com/PAIFteam/OngES-Worker)** — consome esse evento de forma assíncrona e atualiza o saldo arrecadado da campanha correspondente, mantendo a API e o processamento financeiro desacoplados.

Stack: .NET 8 (Minimal APIs), SQL Server, RabbitMQ + MassTransit, Dapper, MediatR (CQRS), Swagger. Principais endpoints do OngES-Core: `POST /users/api/register` e `POST /users/api/user/login` (públicos), `POST /campaign/api/new` e `PUT /campaign/api/edit` (Gestor), `GET /campaign/api/campaigns-actives` (público) e `POST /donation/api/new` (Doador).

Pelos próprios READMEs dos repositórios, esta é a versão entregue no hackathon (MVP funcional local); Kubernetes, pipeline de CI/CD, testes automatizados e observabilidade (health checks, métricas, Grafana) estão listados como roadmap — ainda não implementados nesta fase.

## Minha participação

Fiz parte do PAIF Team ao longo de toda a pós-graduação, do MVP monolítico da Fase 1 até a Fase 5 (Hackathon). Nos repositórios OngES-Core e OngES-Worker, minha autoria aparece diretamente no histórico de commits do Git.

## Sobre o programa

Pós-graduação em Arquitetura de Sistemas .NET — FIAP. O Tech Challenge é a atividade prática que integra os conhecimentos de cada fase do curso, valendo 90% da nota de todas as disciplinas da fase, complementado por um hackathon com um desafio independente.

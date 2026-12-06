<h1 align="center">Olá, eu sou o Felipe 👋</h1>

<p align="center">
  <b>Desenvolvedor .NET Pleno</b> · APIs, integrações e mensageria · Guarulhos/SP, Brasil
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/felipeassissouza/"><img src="https://img.shields.io/badge/LinkedIn-felipeassissouza-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://epilef-azuos.github.io"><img src="https://img.shields.io/badge/Portfólio-epilef--azuos.github.io-222?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfólio"></a>
  <img src="https://img.shields.io/badge/Aberto%20a%20oportunidades-remoto-2ea44f?style=for-the-badge" alt="Aberto a oportunidades">
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,postgres,redis,rabbitmq,docker,githubactions,azure,git,js,vue&perline=11" alt="Tecnologias" />
</p>

---

## Sobre mim

Sou desenvolvedor .NET com **mais de 6 anos de experiência** construindo e sustentando sistemas corporativos em produção, em plataformas SaaS de RH (HCM).

- 🏢 **LG lugar de gente** — Web APIs e Worker Services em .NET para Admissão Digital e integrações com folha, com **EF Core e Dapper**, otimização de **SQL Server** por planos de execução e investigação de incidentes em produção com **Grafana**.
- 🏢 **UnicoRH** — .NET Framework e **ASP.NET MVC** (Razor, JavaScript, jQuery, Vue.js), stored procedures e integrações com sistemas legados de RH.
- 🤖 Uso **IA no desenvolvimento com método**: Spec-Driven Development (spec → plano → tarefas → implementação com agentes → revisão crítica do código gerado).
- 🔐 Experiência com dados sensíveis e **LGPD**.

Aqui no GitHub eu exploro o que vai além do dia a dia: **mensageria, consistência, resiliência e arquitetura**.

---

## Projetos em destaque

| Projeto | O que demonstra | Stack |
|---|---|---|
| ⭐ **[OrderEngine](https://github.com/epilef-azuos/OrderEngine-DotNet9-Docker)** | Processamento resiliente de pedidos e pagamentos: **Transactional Outbox**, **idempotência**, locks distribuídos, **DLQ** e retentativas | .NET 9 · PostgreSQL · RabbitMQ · Redis · Docker · Testcontainers · GitHub Actions |
| 🚚 **[FreightHub](https://github.com/epilef-azuos/freighthub-logtech-api)** *(em desenvolvimento)* | API de frete rodoviário em **monólito modular**, com CQRS, eventos e Outbox, entregue por fases | .NET 10 · EF Core 10 · MediatR · MassTransit · RabbitMQ · FluentValidation |
| 🧭 **[SpecDriven Users API](https://github.com/epilef-azuos/SpecDriven-UsersApi-DotNet8)** | **Spec-Driven Development** com agentes de IA, Clean Architecture e governança das instruções dos agentes | .NET 8 · CQRS (MediatR) · JWT · SQLite |
| 📊 **[Data Access Bench](https://github.com/epilef-azuos/dotnet-data-access-bench)** *(em desenvolvimento)* | Comparação de performance **EF Core × Dapper** com BenchmarkDotNet | .NET · EF Core · Dapper · BenchmarkDotNet |
| 🔗 **[NanoLink](https://github.com/epilef-azuos/NanoLink-Net9-Docker-SQL-Redis)** | Encurtador de URLs de baixa latência com cache e analytics | .NET · PostgreSQL · Redis · Docker |
| 💱 **[SmartExchange](https://github.com/epilef-azuos/SmartExchange-DotNet9-Redis-Docker)** | Regras de negócio puras de câmbio (cálculo com spread) isoladas da infraestrutura | .NET 9 · Redis · PostgreSQL · Docker |
| 📦 **[ProductCatalog CQRS](https://github.com/epilef-azuos/ProductCatalog_CQRS)** | API de catálogo com Clean Architecture e CQRS | .NET 8 · MediatR |

### Como o OrderEngine funciona

```mermaid
flowchart LR
    C["Cliente"] -->|"POST /orders + Idempotency-Key"| API["Orders API"]
    API -->|"mesma transação"| DB[("PostgreSQL<br/>Pedidos + Outbox")]
    DB --> OUT["Outbox Publisher"]
    OUT -->|"eventos"| MQ[["RabbitMQ"]]
    MQ --> W["Payment Worker"]
    W -->|"lock distribuído"| R[("Redis")]
    W -->|"falhas após retentativas"| DLQ[["Dead Letter Queue"]]
```

---

## Tecnologias

**Backend:** C# · .NET 8/9/10 · .NET Framework · ASP.NET Core Web API · ASP.NET MVC · Worker Services · EF Core · Dapper

**Dados e mensageria:** SQL Server (procedures, tuning) · PostgreSQL · Redis · RabbitMQ

**Qualidade e entrega:** xUnit · Testcontainers · Docker · GitHub Actions · Azure DevOps · Grafana

**Arquitetura:** SOLID · Design Patterns · Clean Architecture · CQRS · Monólito modular · Outbox · Idempotência

**Frontend:** JavaScript · jQuery · Razor · Vue.js

**📚 Estudando agora:** Azure (AZ-900) · AWS · Angular · Python/FastAPI

---

<p align="center"><i>Procurando um dev .NET para APIs, integrações e sistemas confiáveis? Vamos conversar pelo <a href="https://www.linkedin.com/in/felipeassissouza/">LinkedIn</a>.</i></p>

# Tickefy Backend

Tickefy is a concert ticketing platform that covers the journey from publishing a concert to scanning a ticket at the venue. This monorepo contains the API gateway, nine Spring Boot domain services, and a FastAPI service for generating concert introductions.

[Docker setup](https://github.com/software-design-138gogo/tickefy-infrastructure) · [API conventions](docs/contracts/common/api-standard.md) · [Ticket purchase flow](docs/contracts/flows/ticket-purchase-flow.md) · [Test runbook](docs/tests/README.md)

![Locally running Tickefy Auth Service Swagger UI showing user and authentication routes](docs/images/auth-swagger.jpg)

*Auth Service API documentation captured from a local run on a temporary port.*

## What the backend supports

- **Concerts and inventory:** Manage concerts, artists, venues, and ticket types. Reserve stock during checkout to prevent overselling.
- **Orders and payments:** Create and track orders, handle payment callbacks, and manage expiration and refunds. The local stack uses a mock SePay provider.
- **Tickets and admission:** Issue QR e-tickets after payment, notify customers, and support online scans and offline check-in synchronization.
- **Organizer tools:** Import VIP guest lists from CSV and generate concert introductions from uploaded reference documents. The local AI provider returns mock output.

## Tech Stack

<p align="center">
  <img alt="Java 25" src="https://img.shields.io/badge/Java%2025-305C87?style=for-the-badge&amp;logo=openjdk&amp;logoColor=white">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-386B22?style=for-the-badge&amp;logo=springboot&amp;logoColor=white">
  <img alt="Maven" src="https://img.shields.io/badge/Maven-A33255?style=for-the-badge&amp;logo=apachemaven&amp;logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-00796B?style=for-the-badge&amp;logo=fastapi&amp;logoColor=white">
  <br>
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&amp;logo=postgresql&amp;logoColor=white">
  <img alt="Flyway" src="https://img.shields.io/badge/Flyway-B52323?style=for-the-badge&amp;logo=flyway&amp;logoColor=white">
  <img alt="Redis" src="https://img.shields.io/badge/Redis-B33228?style=for-the-badge&amp;logo=redis&amp;logoColor=white">
  <img alt="RabbitMQ" src="https://img.shields.io/badge/RabbitMQ-C64F00?style=for-the-badge&amp;logo=rabbitmq&amp;logoColor=white">
  <br>
  <img alt="MinIO" src="https://img.shields.io/badge/MinIO-9D2640?style=for-the-badge&amp;logo=minio&amp;logoColor=white">
  <img alt="OpenAPI" src="https://img.shields.io/badge/OpenAPI-426626?style=for-the-badge&amp;logo=openapiinitiative&amp;logoColor=white">
  <img alt="Docker Compose" src="https://img.shields.io/badge/Docker%20Compose-1768A6?style=for-the-badge&amp;logo=docker&amp;logoColor=white">
</p>

## How a paid order becomes a ticket

The gateway routes public API calls and applies JWT checks and rate limits. Business services own their data in separate PostgreSQL schemas. RabbitMQ carries events across the purchase pipeline, Redis supports operations such as rate limiting and caching, and MinIO provides local S3-compatible storage.

```mermaid
flowchart LR
    C["Customer app"] --> G["API Gateway"]
    G --> O["Order service"]
    O -->|"Reserve tickets"| I["Inventory service"]
    O -->|"Create payment"| P["Payment service"]
    P -->|"PaymentSucceeded"| Q[["RabbitMQ"]]
    Q -->|"PaymentSucceeded"| O
    O -->|"OrderPaid via outbox"| Q
    Q -->|"Commit reservation"| I
    Q -->|"OrderPaid"| T["E-ticket service"]
    T -->|"TicketsIssued"| Q
    Q -->|"Notify customer"| N["Notification service"]
    K["Check-in app"] --> G
    G --> H["Check-in service"]
```

See the [payment-to-ticket flow](docs/contracts/flows/payment-ticket-flow.md), [event envelope](docs/contracts/common/event-envelope.md), and [C4 container model](docs/architectures/lv2-container/c4-level-2-container.dsl) for details.

## Run the complete backend locally

Use Docker with Compose v2, Bash, and free ports for the services below. Windows users can run these commands in Git Bash. Compose builds the services from source inside Docker.

```sh
git clone https://github.com/software-design-138gogo/tickefy-backend.git
git clone https://github.com/software-design-138gogo/tickefy-infrastructure.git
cd tickefy-infrastructure/local
cp .env.example .env
./scripts/up.sh dev
docker compose -f docker-compose.dev.yml ps
```

Keep both clones in the same parent directory with the names shown above. Wait for the services to become healthy, then query the seeded concert through the gateway:

```sh
curl -fsS http://localhost:8080/api/concerts/c1c1c1c1-0000-4000-8000-000000000001
```

The dev stack seeds sample accounts, concerts, and inventory. The [infrastructure README](https://github.com/software-design-138gogo/tickefy-infrastructure#readme) lists machine requirements, fixture accounts, health checks, and troubleshooting. From `tickefy-infrastructure/local`, run `./scripts/down.sh` to stop the stack while retaining its data.

## Services

Client applications use the gateway on port **8080**. The other ports are useful for local service health checks and API inspection.

| Service | Local port | Responsibility |
| --- | ---: | --- |
| [API Gateway](services/api-gateway/) | 8080 | Routing, JWT verification, CORS, and rate limiting |
| [Auth](services/auth-service/) | 8081 | Accounts, tokens, roles, and permissions |
| [Event](services/event-service/) | 8082 | Concerts, artists, venues, and publication |
| [Inventory](services/inventory-service/) | 8083 | Availability, ticket types, and reservations |
| [Order](services/order-service/) | 8084 | Checkout and order lifecycle |
| [Payment](services/payment-service/) | 8085 | Payment callbacks, idempotency, and refunds |
| [Notification](services/notification-service/) | 8086 | Customer notifications and delivery |
| [E-ticket](services/e-ticket-service/) | 8087 | Ticket issuance, QR payloads, and ticket lookup |
| [Check-in](services/checkin-service/) | 8088 | Online scans, offline snapshots, and synchronization |
| [AI Bio](services/ai-bio-service/) | 8089 | Document processing and concert introduction jobs |
| [CSV Ingestion](services/csv-ingestion-service/) | 8090 | VIP guest import jobs and row validation |

## Develop a service

The Java modules use JDK 25 and each has its own Maven Wrapper. For example, from the backend repository root:

```sh
cd services/auth-service
sh ./mvnw spotless:check
sh ./mvnw test
sh ./mvnw package
```

Use `mvnw.cmd` in Windows PowerShell. Integration tests that use Testcontainers require a running Docker daemon. To start a service on the host, export its settings from the service's `.env.example`, point it at the local dependencies it uses, and run `sh ./mvnw spring-boot:run`. Select an available port if the Compose copy of that service is already running.

Open [Auth Swagger UI](http://localhost:8081/swagger-ui/index.html) or fetch [Auth OpenAPI JSON](http://localhost:8081/v3/api-docs) with Auth running on its default port. Service configuration and routes are defined in the corresponding source directory. The AI Bio service has its own [Python setup guide](services/ai-bio-service/README.md).

## Documentation

- [Service contracts](docs/contracts/services/) and [cross-service flows](docs/contracts/flows/)
- [Architecture models](docs/architectures/) and [backend development workflow](docs/contracts/common/backend-service-workflow.md)
- [Test documentation](docs/tests/), [API smoke scripts](scripts/), and [sample data notes](data/README.md)
- Client repositories: [Customer Web](https://github.com/software-design-138gogo/tickefy-web), [Admin Web (team access)](https://github.com/software-design-138gogo/tickefy-admin-web), and [Mobile](https://github.com/software-design-138gogo/tickefy-mobile)

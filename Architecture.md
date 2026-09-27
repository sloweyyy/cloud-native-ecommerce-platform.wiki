# System Architecture

This page provides an overview of the Cloud-Native E-commerce Platform architecture.

## Architecture Overview

The platform follows a microservices architecture with clean separation of concerns. Each microservice is built using Clean Architecture principles and is deployed as a containerized application in Kubernetes.

![System Architecture](../images/system-architecture.png)

```mermaid
graph TB
    subgraph "Microfrontend Shell"
        Host["Host Shell (4200)\nRuntime federation + Auth"]
        Store["Store MFE (4201)\nProduct browse"]
        Checkout["Checkout MFE (4202)\nCart + checkout"]
        Account["Account MFE (4203)\nProfile"]
        Admin["Admin MFE (4204)\nMgmt + activity + S3 upload"]
        Shared["Shared Packages\n@.../auth-provider, app-injector, shared-layout"]
    end

    subgraph "Gateway & Services"
        Ocelot["API Gateway (8010)\nOcelot"]
        Catalog["Catalog API\nMongoDB"]
        Basket["Basket API\nRedis"]
        Discount["Discount API\nPostgreSQL\n+ gRPC"]
        Ordering["Ordering API\nSQL Server"]
        S3[("AWS S3 / LocalStack\nProduct Images")]
    end

    subgraph "Messaging"
        RabbitMQ[("RabbitMQ\nEvent Bus")]
    end

    subgraph "Service Mesh & Observability"
        Istio["Istio mTLS/Ingress"]
        Prom["Prometheus\n(+ k6 scrape)"]
        Grafana["Grafana\nk6 dashboard"]
        Jaeger["Jaeger\nTracing"]
        Kiali["Kiali\nMesh Viz"]
    end

    Host --> Ocelot
    Store --> Ocelot
    Checkout --> Ocelot
    Account --> Ocelot
    Admin --> Ocelot

    Ocelot --> Catalog
    Ocelot --> Basket
    Ocelot --> Discount
    Ocelot --> Ordering

    Catalog --> S3

    Basket --> RabbitMQ
    Ordering --> RabbitMQ

    Catalog --> Istio
    Basket --> Istio
    Discount --> Istio
    Ordering --> Istio

    Istio --> Prom
    Istio --> Grafana
    Istio --> Jaeger
    Istio --> Kiali

    Store --> Shared
    Checkout --> Shared
    Account --> Shared
    Admin --> Shared
```

## Key Components

### Client Layer

- **React Microfrontends (Nx)**: Host + remotes (store, checkout, account, admin) via runtime federation, shared auth/layout packages, TanStack Router
- **Legacy Angular Frontend**: Existing SPA (still available in `frontend/legacy-angular/`)
- **Single Page Apps**: Communicate with backend through API Gateway

### API Gateway Layer

- **Ocelot API Gateway**: Routes client requests to appropriate microservices
- **Authentication & Authorization**: Centralized security policies
- **Request Aggregation**: Combines multiple service responses
- **Rate Limiting & Load Balancing**: Traffic management

### Microservices Layer

Each microservice follows Clean Architecture with these layers:

- **API Layer**: Controllers and external interfaces
- **Application Layer**: Business workflows and application logic
- **Core/Domain Layer**: Business entities and rules
- **Infrastructure Layer**: Technical implementations and external concerns

#### Catalog Service

- **Purpose**: Product catalog management
- **Database**: MongoDB (document store)
- **Key Features**: Product CRUD, category management, search

#### Basket Service

- **Purpose**: Shopping cart management
- **Database**: Redis (in-memory)
- **Key Features**: Cart persistence, item management

#### Discount Service

- **Purpose**: Product discount management
- **Database**: PostgreSQL
- **Key Features**: Discount rules, coupon codes

#### Ordering Service

- **Purpose**: Order processing and management
- **Database**: SQL Server
- **Key Features**: Order creation, status tracking, history

### Infrastructure Services

#### Message Bus

- **RabbitMQ**: Event-driven communication between services
- **Event Types**: BasketCheckout, OrderCreated, etc.

#### Data Storage

- **MongoDB**: Document database for catalog
- **Redis**: In-memory database for basket
- **PostgreSQL**: Relational database for discounts
- **SQL Server**: Relational database for orders
- **AWS S3 / LocalStack**: Product image storage and migration workflows

#### Monitoring & Logging

- **Elasticsearch**: Log aggregation
- **Kibana**: Log visualization
- **Prometheus**: Metrics collection (includes k6 scrape)
- **Grafana**: Metrics visualization (includes k6 dashboard JSON)
- **Jaeger**: Distributed tracing
- **Kiali**: Service mesh visualization

## Communication Patterns

### Synchronous Communication

- **REST APIs**: Service-to-service direct HTTP calls
- **gRPC**: High-performance RPC for specific services

### Asynchronous Communication

- **Event-Driven**: Services publish and subscribe to events
- **Message Broker**: RabbitMQ handles message distribution

## Deployment Architecture

### Containerization

- **Docker**: All components packaged as containers
- **Docker Compose**: Local development environment

### Orchestration

- **Kubernetes**: Container orchestration platform
- **Helm Charts**: Package management for Kubernetes
- **Istio**: Service mesh for advanced networking, mTLS, ingress, and traffic policies
- **HTTPS/OIDC**: Hardened deployment scripts enabling secure ingress and identity

### CI/CD Pipeline

- **GitHub Actions**: Continuous Integration
- **Automated Tests**: Unit, integration, and end-to-end tests
- **Deployment Automation**: Automated deployment to Kubernetes

## Design Patterns

- **Clean Architecture**: Separation of concerns
- **CQRS**: Command Query Responsibility Segregation
- **Repository Pattern**: Data access abstraction
- **Mediator Pattern**: Request/response handling
- **Circuit Breaker**: Fault tolerance
- **Saga Pattern**: Distributed transactions

## Security Architecture

- **Authentication**: JWT-based authentication
- **Authorization**: Role-based access control
- **API Security**: Rate limiting, input validation
- **Network Security**: Service mesh encryption
- **Data Protection**: Encrypted storage

## Scalability Considerations

- **Horizontal Scaling**: Each microservice can scale independently
- **Stateless Design**: Services designed for horizontal scaling
- **Database Scaling**: Appropriate database choices for each service
- **Caching Strategy**: Redis for high-performance caching

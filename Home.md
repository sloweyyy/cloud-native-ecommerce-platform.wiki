# Cloud-Native E-commerce Platform Wiki

A microservices e-commerce platform on .NET 10: Clean Architecture services, CQRS, gRPC and RabbitMQ, an Ocelot gateway, and a Kubernetes / Helm / Istio / Terraform delivery stack, plus React micro-frontends.

> 📖 **The full documentation site is at [cloud-native-ecommerce-docs.vercel.app](https://cloud-native-ecommerce-docs.vercel.app).** It covers the architecture, every service, request flows with sequence diagrams, infrastructure, CI/CD, known gaps and the roadmap, all grounded in the code. This wiki keeps the operational how-to pages.

## 🧭 Repository layout

| Folder | What's in it |
|---|---|
| `src/Services/` | Catalog (MongoDB + S3), Basket (Redis, gRPC client), Discount (gRPC, PostgreSQL), Ordering (SQL Server, RabbitMQ consumer) |
| `src/ApiGateways/` | Ocelot API gateway (port 8010) |
| `src/BuildingBlocks/` | `Common.Mediator` (CQRS), `Common.Api` (RFC 7807 errors), `Common.Logging`, `EventBus.Messages` |
| `frontend/web/` | Current web app: React + Nx + Module Federation (host, store, checkout, account, admin) |
| `frontend/legacy-angular/` | Deprecated Angular SPA, kept for reference |
| `deploy/` | Kubernetes (Kustomize base, components, overlays), Helm, Istio, monitoring, Terraform, CloudFormation |
| `tests/` | `unit/`, `integration/` (Testcontainers), `load/k6/` |
| `scripts/` | Deploy, access, cleanup, debug, and the end-to-end smoke test (`scripts/smoke/e2e.sh`) |
| `website/` | The documentation site (Astro Starlight, deployed on Vercel) |

## 🚀 Quick start

```bash
cp .env.example .env
docker compose up -d --build
bash scripts/smoke/e2e.sh        # drives catalog → basket (gRPC discount) → checkout → RabbitMQ → Ordering
dotnet test Ecommerce.sln        # unit + integration tests (integration tests need Docker)
```

## 📚 Wiki sections

- [Architecture](Architecture): system architecture, design patterns, component relationships
- [Microservices](Microservices): each service and its responsibilities
- [Deployment](Deployment): Compose, Kubernetes, Helm and AWS
- [Development](Development): local setup, coding standards, workflows
- [API Documentation](API-Documentation): endpoints, request and response formats
- [Monitoring](Monitoring): logging, metrics and tracing
- [Contributing](Contributing): how to contribute
- [Troubleshooting](Troubleshooting): common issues and fixes

## 📅 Recent updates

- **Repository layout standardized**: `src/`, `frontend/`, `deploy/`, `docs/` and `tests/`. The frontends are renamed to `frontend/web` (current) and `frontend/legacy-angular` (deprecated).
- **Backend correctness**: the mediator resolves handlers per scope (every Development request used to return 500). Errors are consistent RFC 7807 problem details, missing products return 404, a new user's basket is empty, paging is clamped, and checkout is validated before publishing.
- **Data integrity**: Ordering migrations are complete, and Ordering/Discount startup retries transient errors then fails fast. Discount no longer drops coupons on restart, Catalog seeds once, and checkout consumers are idempotent.
- **Tests**: 86 unit tests and 11 Testcontainers integration tests, plus an end-to-end smoke test through the gateway.
- **Kubernetes**: a single Kustomize tree in namespace `ecommerce`. CI validates it offline with kubeconform and Helm.
- **Frontend security**: Nx 23 alignment, react-router v7, and patched SheetJS. `npm audit` reports 0 vulnerabilities.

## 🔗 Links

- [Documentation site](https://cloud-native-ecommerce-docs.vercel.app)
- [GitHub repository](https://github.com/sloweyyy/cloud-native-ecommerce-platform)
- [Issues](https://github.com/sloweyyy/cloud-native-ecommerce-platform/issues) · [Pull requests](https://github.com/sloweyyy/cloud-native-ecommerce-platform/pulls)

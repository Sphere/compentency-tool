# compentency-tool — Documentation

`compentency-tool` is a Spring Boot (Java 8) service for the Aastrika learning platform. It has two jobs:

1. **Competency award pipeline (Kafka consumer).** It listens for course-certificate issue events. For every user in an event it reads the course's competencies and records each one in the user's **passbook** through the Aastrika passbook API.
2. **Competency master-data REST API.** It provides CRUD for *designations* and *roles*, a local *passbook* store with search, and thin proxy endpoints for user read, content read and Keycloak token operations. All of these are backed by PostgreSQL.

> The two jobs start from **different entry points**, and the packaged jar runs only the first. Read [Architecture overview → Runtime entry points](architecture-overview.md#runtime-entry-points) before you deploy or debug.

## Document map

Each fact has one home. Other documents link to that home instead of repeating it.

| Document | What it is the source of truth for |
|---|---|
| [architecture-overview.md](architecture-overview.md) | System context, entry points, package and component layout, technology stack, design characteristics |
| [api-reference.md](api-reference.md) | Every inbound REST endpoint: path, method, request, response, status codes, error model |
| [kafka-events.md](kafka-events.md) | The consumed topic, consumer configuration, event envelope, processing and delivery semantics, failure modes |
| [external-integrations.md](external-integrations.md) | Every outbound HTTP call: target, headers, request and response contract, error behaviour |
| [data-model.md](data-model.md) | Entities, ER diagram, generated schema (DDL), the passbook JSON document structure, relationships |
| [data-dictionary.md](data-dictionary.md) | Field-level meaning, type and constraints for every table column, JSON field and consumed event or response field |
| [flow-diagrams.md](flow-diagrams.md) | Sequence and flow diagrams for every runtime flow |
| [configuration.md](configuration.md) | Every configuration key: how it is read, which code uses it, and how to override it |
| [build-and-deployment.md](build-and-deployment.md) | Local build and run, Docker images, Jenkins pipeline, runtime container |
| [known-issues.md](known-issues.md) | Bugs, security findings and technical debt found in the code, with suggested fixes |
| [glossary.md](glossary.md) | Domain and platform terms |

## Suggested reading order

- **New to the service:** architecture-overview → flow-diagrams → glossary.
- **Integrating with the REST API:** api-reference → data-model → data-dictionary.
- **Operating the consumer:** kafka-events → external-integrations → configuration → build-and-deployment.
- **Before changing code:** known-issues.

## Scope and accuracy

These documents describe the code on `main` at commit `740f979`. Everything here comes from reading the source and has not been tested at runtime. Where behaviour depends on framework defaults rather than explicit code, the text says so. The repository root `README.md` describes `/api/user` endpoints that do not exist in the code (see [known-issues.md](known-issues.md#m4-stale-root-readme)).

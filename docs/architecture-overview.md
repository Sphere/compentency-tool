# Architecture Overview

## Purpose

When a learner finishes a course on Aastrika, the platform issues a certificate. This service watches for those certificate events. It works out which competencies the course teaches and at which level, and records them in the learner's **competency passbook**. It also offers a small REST API for competency-related master data (designations and roles) and a local passbook store.

## System context

```mermaid
flowchart LR
    subgraph Aastrika / Sunbird platform
        LMS[Course & certificate services]
        K[(Kafka<br/>dev.issue.certificate.request)]
        HIER[Content hierarchy API<br/>/api/private/content/v3/hierarchy]
        ENT[Competency entity service<br/>/getEntityById]
        PB[User passbook API<br/>/api/user/v1/passbook]
        USR[User read API]
        CNT[Content read API]
        KC[Keycloak realm 'sunbird']
    end

    subgraph compentency-tool
        CONS[Kafka consumer loop<br/>kafkaConsumer + Api_services]
        REST[REST API<br/>/compentencytool/v1]
    end

    DB[(PostgreSQL<br/>compentency)]
    CLIENT[REST clients<br/>admin UI / scripts]

    LMS -- certificate issue event --> K
    K -- poll --> CONS
    CONS -- GET course hierarchy --> HIER
    CONS -- POST competency lookup --> ENT
    CONS -- PATCH competency --> PB

    CLIENT --> REST
    REST -- JPA --> DB
    REST -- proxy --> USR
    REST -- proxy --> CNT
    REST -- proxy --> KC
```

The consumer path never touches PostgreSQL. It writes passbook entries only through the remote passbook API. The local `passbook` table is filled only through the REST API (see [data-model.md](data-model.md#passbook)).

## Runtime entry points

The codebase has **two `@SpringBootApplication` classes**. Which one starts decides which features are live.

| Entry point | Package (component-scan root) | Started by | What runs |
|---|---|---|---|
| [`kafkaConsumer`](../src/main/java/com/sphere/compentencytool/kafka/consumer/api/kafkaConsumer.java) | `com.sphere.compentencytool.kafka.consumer.api` | The packaged jar: `spring-boot-maven-plugin` `mainClass` in [pom.xml:84](../pom.xml#L84), so `java -jar` and the Docker image | Spring context (scans only its own package), then an endless Kafka poll loop on the main thread |
| [`CompentencyToolApplication`](../src/main/java/com/sphere/compentencytool/CompentencyToolApplication.java) | `com.sphere.compentencytool` (everything) | An IDE, `mvn spring-boot:run -Dspring-boot.run.main-class=...`, and the `@SpringBootTest` | REST controllers, JPA repositories, exception handler, `AppProperties`. **No Kafka consumer.** |

Spring Boot scans components, entities and JPA repositories only under the main class's package. As a result, under the **packaged jar** (`kafkaConsumer`):

- No REST controllers are registered (`Controller` and `ServiceController` are outside the scan root). Tomcat still starts on port 8080 because `spring-boot-starter-web` is on the classpath, but it serves only Spring's default `/error`.
- No JPA repositories or entities are registered. DataSource and JPA auto-configuration still run because their starters are on the classpath.
- `AppProperties` is not a bean. The consumer reads its settings from OS environment variables instead (see [configuration.md](configuration.md#two-configuration-mechanisms)).

To run both features in one process, you need a single main class in the root package that also starts the consumer. This is tracked as [known-issues.md → C1](known-issues.md#c1-packaged-jar-does-not-expose-the-rest-api).

## Package and component map

| Package | Classes | Role |
|---|---|---|
| `com.sphere.compentencytool` | `CompentencyToolApplication` | REST-mode entry point |
| `…kafka.consumer.api` | `kafkaConsumer` | Jar entry point and Kafka poll loop |
| | `Api_services` | Consumer business logic: hierarchy fetch → competency parse → entity lookup → passbook PATCH. A plain class created with `new`, not a Spring bean. |
| | `SearchObject` | Unused DTO (`filter`, `search`, `keywordSearch`) |
| | `test` | Fully commented-out scratch code |
| `…controller` | `Controller` | REST: designations, roles, passbook, health-style test endpoint |
| `…externalservice.controller` | `ServiceController` | REST: proxy endpoints for user, content and token |
| `…external.service` / `.impl` | `ExternalService`, `ExternalServiceImpl` | `RestTemplate` calls behind the proxy endpoints |
| `…model` | `Designations`, `Roles`, `RoleDesignationMap`, `User`, `Passbook` | JPA entities |
| | `Request` | JSON value object stored in `passbook.request` |
| | `GetPassbook`, `GetPassbookBase` | Request DTO for passbook search |
| `…repository` | `DesignationsRepository`, `RolesRepository`, `RoleDesignationMapRepository`, `UserRepository`, `passbookRepository` | Spring Data JPA repositories. `passbookRepository` adds native JSON queries. |
| `…exception` | `GlobalExceptionHandler`, `ErrorDetails`, `ResourceNotFoundException` | Error-to-HTTP mapping (see [api-reference.md](api-reference.md#error-model)) |
| `…common.utils` | `AppProperties` | `@Value`-bound settings (REST mode only) |
| | `propertiesCache` | `getProperty(key)` → `System.getenv(key)` (consumer mode) |
| `…constants` | `Constants` | Empty `@Service` holding an unused `AppProperties` reference |

### Layering (REST mode)

```mermaid
flowchart TB
    C1[Controller] --> R[Spring Data repositories]
    R --> DB[(PostgreSQL)]
    C2[ServiceController] --> S[ExternalServiceImpl]
    S --> RT[RestTemplate] --> EXT[Aastrika / Keycloak HTTP APIs]
    S --> P[AppProperties]
    GEH[GlobalExceptionHandler] -. wraps .-> C1 & C2
```

There is no service layer between `Controller` and the repositories. Controllers call repositories directly.

### Layering (consumer mode)

```mermaid
flowchart TB
    KC[kafkaConsumer.main] --> PC[propertiesCache<br/>System.getenv]
    KC --> KCL[KafkaConsumer&lt;String,String&gt;]
    KC --> AS[Api_services]
    AS --> PC
    AS --> RT[RestTemplate<br/>+ Apache HttpClient for PATCH]
```

## Technology stack

| Concern | Choice | Version / source |
|---|---|---|
| Language / runtime | Java | 1.8 ([pom.xml:17](../pom.xml#L17)); Docker base `openjdk:8` |
| Framework | Spring Boot (web, data-jpa) | 2.7.4 parent |
| Persistence | Hibernate 5.6 (via Boot), PostgreSQL JDBC driver | Boot-managed |
| JSON column type | `com.vladmihalcea:hibernate-types-55` (`JsonType`) | 2.12.1 |
| Messaging | `org.apache.kafka:kafka-clients` (plain client, not Spring Kafka) | 2.4.0 |
| HTTP client | Spring `RestTemplate`; Apache `httpclient` (needed for HTTP PATCH) | httpclient 4.4.1 |
| JSON handling | `org.json` (consumer), Jackson (REST and request maps) | json 20180813 |
| Boilerplate | Lombok | 1.18.24 |
| Utilities | commons-lang3 | 3.12.0 |
| Build | Maven (wrapper included) | — |
| CI/CD | Jenkins + Docker | see [build-and-deployment.md](build-and-deployment.md) |

## Design characteristics

| Characteristic | Behaviour as implemented |
|---|---|
| Concurrency | One consumer, one thread (the JVM main thread). Messages are processed one at a time, and outbound calls are synchronous. |
| State | The consumer is stateless. All state lives in Kafka offsets and the remote passbook service. |
| Idempotency | None in this service. Replaying an event PATCHes the same competencies again, so idempotency depends on the passbook API. |
| Retries / DLQ | None. A failed event is logged to stdout and skipped (see [kafka-events.md](kafka-events.md#failure-modes)). |
| Authentication of inbound REST | None. No Spring Security; every endpoint is open. |
| Authentication of outbound calls | Static bearer API key (`Api.key`) for platform APIs, and pass-through user headers for proxy endpoints. |
| Observability | `System.out.println` only. `logback.xml` turns off Spring, Apache/Kafka and Tomcat logs. There is no Actuator and there are no metrics. |
| Schema management | Hibernate `ddl-auto=update`. No migration tool. |

Details and fixes for each weakness are in [known-issues.md](known-issues.md).

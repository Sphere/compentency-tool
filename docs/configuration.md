# Configuration

## Two configuration mechanisms

The two halves of the service read configuration in different ways. This is the most common reason the consumer appears to "ignore" `application.properties`.

| Mechanism | Code | Reads from | Used by |
|---|---|---|---|
| Spring `@Value` | [`AppProperties`](../src/main/java/com/sphere/compentencytool/common/utils/AppProperties.java) | Spring `Environment`: `application.properties`, env vars (relaxed binding), `-D` system properties, CLI `--args` | `ExternalServiceImpl` (proxy endpoints), **only in REST mode** |
| `System.getenv(key)` | [`propertiesCache`](../src/main/java/com/sphere/compentencytool/common/utils/propertiesCache.java) | **OS environment variables only**, matched by the exact name including dots | `kafkaConsumer`, `Api_services` (the consumer) |

Consequences:

- The consumer's settings must be passed as environment variables whose names are **literally** `kafka.topic`, `Api.key` and so on. Spring-style `KAFKA_TOPIC` does not work, and neither does `-Dkafka.topic=…`. If a variable is missing, `getenv` returns `null`. The consumer then fails at startup (bootstrap servers) or builds URLs such as `null<courseId>`.
- In REST mode, Spring requires every `@Value` key in `AppProperties` to resolve. The defaults in `application.properties` make sure they do.

### Setting dotted environment variables

POSIX shells cannot `export` a name that contains a dot, but Docker and Kubernetes can set one:

```bash
# Docker
docker run -e 'kafka.topic=prod.issue.certificate.request' -e 'Api.key=bearer …' …

# Shell (for local runs)
env 'kafka.bootstrapServers=localhost:9092' 'kafka.topic=dev.issue.certificate.request' \
    'kafka.groupID=competency-tool-local' 'get.hierarchy=https://…/hierarchy/' \
    'get.entityById=http://localhost:8083/getEntityById/' \
    'passbook.update.url=https://…/api/user/v1/passbook' 'Api.key=bearer …' \
    java -jar target/compentency-tool-0.0.1-SNAPSHOT.jar
```

```yaml
# Kubernetes container spec
env:
  - name: kafka.topic
    value: prod.issue.certificate.request
  - name: Api.key
    valueFrom: { secretKeyRef: { name: competency-tool, key: api-key } }
```

## Key reference

Source: [`src/main/resources/application.properties`](../src/main/resources/application.properties).

| Key | Default in `application.properties` | Read via | Consumer needs it | REST mode needs it | Purpose |
|---|---|---|---|---|---|
| `spring.datasource.url` | `jdbc:postgresql://localhost:5432/compentency` | Spring | yes¹ | yes | PostgreSQL JDBC URL |
| `spring.datasource.username` | `postgres` | Spring | yes¹ | yes | DB user |
| `spring.datasource.password` | `postgres` | Spring | yes¹ | yes | DB password (**secret**) |
| `spring.jpa.hibernate.ddl-auto` | `update` | Spring | — | yes | Schema auto-update ([data-model.md](data-model.md#schema-management)) |
| `spring.jpa.properties.hibernate.dialect` | `PostgreSQLDialect` | Spring | — | yes | — |
| `spring.jpa.properties.hibernate.jdbc.lob.non_contextual_creation` | `true` | Spring | — | yes | Suppresses the PostgreSQL LOB warning |
| `user.read.api` | stage `/api/user/v2/read/` | `@Value` | — | yes | [Integration 4](external-integrations.md#4-user-read) |
| `content.read.api` | stage `/api/content/v1/read/` | `@Value` | — | yes | [Integration 5](external-integrations.md#5-content-read) |
| `generate.token` | stage Keycloak `/token` | `@Value` | — | yes | [Integration 6](external-integrations.md#6-token-generate-keycloak) |
| `verify.token` | stage Keycloak `/userinfo` | `@Value` | — | yes | [Integration 7](external-integrations.md#7-token-verify-keycloak) |
| `kafka.bootstrapServers` | `10.1.2.138:9092` | `getenv` (consumer); `@Value` (unused) | **yes** | yes² | Kafka brokers |
| `kafka.topic` | `dev.issue.certificate.request` | `getenv`; `@Value` (unused) | **yes** | yes² | Topic ([kafka-events.md](kafka-events.md#topic)) |
| `kafka.groupID` | `dev-activity-aggregate-updater-group` | `getenv`; `@Value` (unused) | **yes** | yes² | Consumer group |
| `get.hierarchy` | **prod** `sphere.aastrika.org/.../hierarchy/` | `getenv`; `@Value` (unused) | **yes** | yes² | [Integration 1](external-integrations.md#1-content-hierarchy). Must end with `/`. |
| `get.entityById` | `http://localhost:8083/getEntityById/` | `getenv`; `@Value` (unused) | **yes** | yes² | [Integration 2](external-integrations.md#2-competency-entity-lookup). Must end with `/`. |
| `passbook.update.url` | stage `/api/user/v1/passbook` | `getenv`; `@Value` (unused) | **yes** | yes² | [Integration 3](external-integrations.md#3-passbook-update) |
| `Api.key` | committed bearer token | `getenv`; `@Value` (unused) | **yes** | yes² | Value of the `Authorization` header for platform APIs, including the `bearer ` prefix (**secret**) |

¹ In consumer mode no repository is used, but DataSource and JPA auto-configuration still run, so the database must be reachable.
² Only so that `AppProperties` can be created. The value itself is not used in REST mode.

URL keys are joined to ids by plain string concatenation, so keep the trailing `/` where the default has one.

## Spring Boot overrides

The standard Spring Boot ways to override settings apply to the Spring-read keys. For example, `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_PASSWORD` and `SERVER_PORT` can be set as environment variables. Port `8080` is the default because `server.port` is not set. The commented-out `HEALTHCHECK` in the Dockerfile mentions port `7001`, but nothing configures it.

## Logging

[`logback.xml`](../src/main/resources/logback.xml) is a single-line file. It includes Spring Boot's `base.xml` (console and file appenders at `INFO`) and then **switches logging off** for three logger trees:

| Logger | Level | What disappears |
|---|---|---|
| `org.springframework` | `OFF` | All Spring and Spring Boot logs, including the startup banner details and the failure-analysis report when startup fails |
| `org.apache` | `OFF` | Kafka client (`org.apache.kafka`), Apache HttpClient and Tomcat (`org.apache.catalina`) logs, including broker-connection and rebalance warnings |
| `kafka` | `OFF` | Any logger named `kafka.*` |

Almost all of the application's own output uses `System.out.println`, which bypasses Logback entirely, so log levels have no effect on it. The commented `logging.level.*` lines in `application.properties` are inactive. When you troubleshoot startup or Kafka connectivity, raise these loggers temporarily, for example with `-Dlogging.level.org.apache.kafka=INFO` or by editing `logback.xml`.

## Secrets

`Api.key` and the database password are committed with real-looking values. Supply them from a secret store and rotate the committed key. See [known-issues.md → S1](known-issues.md#s1-secrets-committed-to-the-repository).

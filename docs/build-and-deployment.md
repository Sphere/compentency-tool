# Build and Deployment

## Prerequisites

| Tool | Version | Notes |
|---|---|---|
| JDK | 8 | `java.version=1.8` in `pom.xml`. Newer JDKs can compile it, but the runtime image is `openjdk:8`. |
| Maven | 3.x, or the bundled `./mvnw` | — |
| PostgreSQL | 10 or later | Needs the `json` type and `->>`. The database `compentency` must exist; tables are created automatically. |
| Kafka | Brokers reachable from the service | Only for consumer mode |
| Docker | — | For images and CI |

## Build

```bash
./mvnw clean package            # runs the single @SpringBootTest (needs a reachable PostgreSQL)
./mvnw clean package -DskipTests
# → target/compentency-tool-0.0.1-SNAPSHOT.jar  (Start-Class = kafkaConsumer)
```

The only test, [`CompentencyToolApplicationTests.contextLoads`](../src/test/java/com/sphere/compentencytool/CompentencyToolApplicationTests.java), loads the full REST-mode context. It fails without a database at the configured URL, which is why CI builds with `-DskipTests=true`.

## Run locally

Choose the mode first (see [architecture-overview.md → Runtime entry points](architecture-overview.md#runtime-entry-points)).

```bash
# Local PostgreSQL
docker run -d --name pg -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=compentency -p 5432:5432 postgres:14

# REST mode (CRUD + proxy endpoints, no Kafka)
./mvnw spring-boot:run -Dspring-boot.run.main-class=com.sphere.compentencytool.CompentencyToolApplication
curl http://localhost:8080/compentencytool/v1/designations/test     # → "Api working "

# Consumer mode (as in production). Consumer settings must be dotted env vars.
env 'kafka.bootstrapServers=localhost:9092' 'kafka.topic=dev.issue.certificate.request' \
    'kafka.groupID=competency-tool-local' 'get.hierarchy=…' 'get.entityById=…' \
    'passbook.update.url=…' 'Api.key=bearer …' \
    java -jar target/compentency-tool-0.0.1-SNAPSHOT.jar
```

The full list of keys and how they are read is in [configuration.md](configuration.md).

## Docker images

| File | Purpose |
|---|---|
| [`Dockerfile.build`](../Dockerfile.build) | Build stage. Based on `openjdk:8`, installs Maven, copies the source to `/opt`, and runs `mvn clean install -DskipTests=true`. The jar ends up at `/opt/target/compentency-tool-0.0.1-SNAPSHOT.jar`. |
| [`Dockerfile`](../Dockerfile) | Runtime. Based on `openjdk:8`, installs `curl` plus X11 and font libraries (not needed by this service, apparently carried over from a template), and copies the jar to `/opt/`. |

Runtime command:

```text
java -XX:+PrintFlagsFinal -XX:+UnlockExperimentalVMOptions -XX:+UseCGroupMemoryLimitForHeap \
     -jar /opt/compentency-tool-0.0.1-SNAPSHOT.jar
```

- `-XX:+PrintFlagsFinal` prints every JVM flag (hundreds of lines) at every start.
- `-XX:+UseCGroupMemoryLimitForHeap` is an experimental JDK 8 flag that sizes the heap from the container limit. Later JDK 8 updates replace it with `-XX:+UseContainerSupport`, which is on by default, together with `-XX:MaxRAMPercentage`.
- No `EXPOSE`. Port `8080` is used only for Spring's `/error` in consumer mode.
- No `HEALTHCHECK`. The commented one targets `/actuator/health` on `7001`, but Actuator is not a dependency.

To build the images manually:

```bash
docker build -f Dockerfile.build -t ct-build .
docker create --name ct-build ct-build && docker cp ct-build:/opt/target/compentency-tool-0.0.1-SNAPSHOT.jar . && docker rm ct-build
docker build -t compentency-tool-service:local .
docker run --rm -e 'kafka.bootstrapServers=…' -e 'kafka.topic=…' -e 'kafka.groupID=…' \
  -e 'get.hierarchy=…' -e 'get.entityById=…' -e 'passbook.update.url=…' -e 'Api.key=…' \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/compentency \
  compentency-tool-service:local
```

## CI pipeline

[`Jenkinsfile`](../Jenkinsfile) uses the shared library `deploy-conf` (for `email_notify()`).

```mermaid
flowchart LR
    A[Checkout<br/>require env.hub_org] --> B[build_tag =<br/>release-tag-suffix _ shortSHA _ BUILD_NUMBER]
    B --> C[docker-pre-build<br/>Dockerfile.build → copy jar out]
    C --> D[Build<br/>build.sh → Dockerfile image<br/>write metadata.json]
    D --> E[Archive metadata.json]
    E --> F[email_notify]
```

| Input | Kind | Used for |
|---|---|---|
| `hub_org` | Jenkins env | Must be set. Only checked, not otherwise used. |
| `github_release_tag` | Job parameter | The last path segment becomes the first part of `build_tag` |
| `docker_pre_build` | Jenkins env | Name of the temporary build image and container |
| `docker_server` | Jenkins env | Image registry/org prefix, passed to `build.sh` as `org` |

[`build.sh`](../build.sh) produces:

- Image `${docker_server}/compentency-tool-service:${build_tag}`, labelled `commitHash=<short sha>`.
- `metadata.json`: `{"image_name":"compentency-tool-service","image_tag":"<build_tag>","node_name":"<jenkins node>"}`.

The pipeline **does not push** the image or deploy it. Presumably a downstream job reads `metadata.json` to push and deploy, outside this repository.

## Deployment checklist

1. Set every consumer environment variable with its dotted name ([configuration.md](configuration.md#key-reference)). Point `get.entityById` at the real entity service, and make sure `get.hierarchy` targets the right environment (its default is **prod**).
2. Use an environment-specific topic and a consumer group that **no other service uses** ([kafka-events.md](kafka-events.md#topic)).
3. Provide `SPRING_DATASOURCE_*` for a reachable database. Startup needs it even in consumer mode.
4. Supply `Api.key` and the DB password from a secret store.
5. Watch for the stdout line `kafka consumer subscribe & running`. Kafka and Spring logs are switched off ([configuration.md → Logging](configuration.md#logging)).
6. Track consumer-group lag from outside the service, because a stopped poll loop does not stop the process ([kafka-events.md → Failure modes](kafka-events.md#failure-modes)).

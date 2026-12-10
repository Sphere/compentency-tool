# Flow Diagrams

These are runtime flows. Contracts for each call are in [api-reference.md](api-reference.md) (inbound) and [external-integrations.md](external-integrations.md) (outbound). The build and deploy pipeline diagram is in [build-and-deployment.md](build-and-deployment.md#ci-pipeline).

## 1. Startup (packaged jar)

```mermaid
sequenceDiagram
    autonumber
    participant JVM as java -jar
    participant KC as kafkaConsumer.main
    participant SB as Spring Boot
    participant ENV as OS environment
    participant K as Kafka

    JVM->>KC: main(args)
    KC->>SB: SpringApplication.run(kafkaConsumer.class)
    SB->>SB: scan com.sphere.compentencytool.kafka.consumer.api only
    SB->>SB: DataSource/JPA auto-config, start Tomcat :8080 (no controllers)
    SB-->>KC: context returned
    KC->>ENV: getenv("kafka.bootstrapServers"), ("kafka.groupID"), ("kafka.topic")
    KC->>K: new KafkaConsumer(props), subscribe([topic])
    loop forever on main thread
        KC->>K: poll(100 ms)
        K-->>KC: records
        KC->>KC: process each record (flow 2)
    end
```

## 2. Competency award flow (Kafka → passbook)

```mermaid
sequenceDiagram
    autonumber
    participant K as Kafka topic
    participant C as kafkaConsumer
    participant A as Api_services
    participant H as Hierarchy API
    participant E as Entity service
    participant P as Passbook API

    K->>C: record (certificate issue event)
    alt value empty / whitespace
        C->>C: log and skip
    else
        C->>C: parse JSON, read edata.userIds, edata.courseId
        C->>A: get_hierarchy(courseId, userIds)
        A->>H: GET hierarchy/{courseId}?hierarchyType=detail
        H-->>A: result.content {name, identifier, competencies_v1}
        A->>A: parse competencies_v1 (array, or JSON string → array)
        loop each userId
            loop each competency
                A->>E: POST getEntityById/{competencyId} {"filter":{"isDetail":true}}
                E-->>A: result.response {name, levelId}
                A->>A: build passbook request (1 competency)
                A->>P: PATCH passbook (x-authenticated-userid: userId)
                P-->>A: 2xx
            end
        end
        Note over A: Any exception → caught in get_hierarchy,<br/>printed, rest of event skipped
    end
    Note over C,K: offsets auto-committed every 5 s regardless of outcome
```

### Decision logic per record

```mermaid
flowchart TD
    R[Record received] --> N{value null?}
    N -- yes --> NPE[NullPointerException<br/>poll loop dies]
    N -- no --> E{empty / blank?}
    E -- yes --> SKIP[log & skip]
    E -- no --> J{valid JSON with<br/>edata.userIds + courseId?}
    J -- no --> DIE[JSONException<br/>poll loop dies]
    J -- yes --> H{hierarchy call OK and<br/>competencies_v1 present?}
    H -- no --> DROP[log, drop event]
    H -- yes --> L[for each user × competency]
    L --> EN{entity lookup OK,<br/>name + int levelId?}
    EN -- no --> PART[log, drop remainder<br/>earlier PATCHes stay applied]
    EN -- yes --> PB{passbook PATCH 2xx?}
    PB -- no --> PART
    PB -- yes --> NEXT{more pairs?}
    NEXT -- yes --> L
    NEXT -- no --> DONE[event complete]
```

## 3. Designation / role CRUD (REST mode)

Designations and roles behave the same way.

```mermaid
sequenceDiagram
    autonumber
    actor U as Client
    participant C as Controller
    participant R as DesignationsRepository
    participant DB as PostgreSQL
    participant G as GlobalExceptionHandler

    U->>C: PUT /compentencytool/v1/designations/{id} {body}
    C->>R: findById(id)
    R->>DB: SELECT … WHERE id = ?
    alt not found
        DB-->>R: empty
        C-->>G: throw ResourceNotFoundException
        G-->>U: 404 ErrorDetails
    else found
        DB-->>R: row
        C->>C: overwrite all business fields from body
        C->>R: save(entity)
        R->>DB: UPDATE designations SET …
        C-->>U: 200 updated entity
    end
```

## 4. Local passbook write and search (REST mode)

```mermaid
sequenceDiagram
    autonumber
    actor U as Client
    participant C as Controller
    participant R as passbookRepository
    participant DB as PostgreSQL

    U->>C: PATCH /passbook {"request":{…}}
    C->>R: save(Passbook)
    R->>DB: INSERT INTO passbook(request) VALUES (?::json)
    C-->>U: 200 {id, request}

    U->>C: POST /passbook {"request":{"typeName", "userId":[…]}}
    alt typeName and userId set
        C->>R: searchByTypeNameUserId(typeName, userIds)
        Note right of R: parameter order bug (known-issues B1)
    else only typeName
        C->>R: searchByTypeName(typeName)
        R->>DB: SELECT * FROM passbook WHERE request->>'typeName' = ?
    else typeName null
        C-->>U: 200 empty body
    end
    C-->>U: 200 [Passbook…]
```

## 5. Proxy endpoints (REST mode)

```mermaid
sequenceDiagram
    autonumber
    actor U as Client
    participant S as ServiceController
    participant X as ExternalServiceImpl
    participant UP as Upstream (Aastrika / Keycloak)
    participant G as GlobalExceptionHandler

    U->>S: GET /user/read/{id} (Authorization, x-authenticated-user-token)
    S->>X: read_user(headers, id)
    X->>UP: GET {user.read.api}{id} with forwarded headers
    alt 2xx
        UP-->>X: body
        X-->>U: same status + body
    else 4xx / 5xx
        UP-->>X: error
        X-->>G: HttpStatusCodeException
        G-->>U: 500 ErrorDetails
    end
```

`/content/read`, `/generate-token` and `/verify-token` follow the same pattern. They differ only in headers and body, as listed in [external-integrations.md](external-integrations.md).

# Data Model

This document covers structure: entities, relationships, schema and document shapes. For what each field means, see [data-dictionary.md](data-dictionary.md).

## Storage overview

| Store | Owner | Written by | Read by |
|---|---|---|---|
| PostgreSQL database `compentency`, schema `public` | This service | REST API only (`CompentencyToolApplication` mode) | REST API |
| Kafka topic `dev.issue.certificate.request` | Platform (certificate pipeline) | Upstream producers | Kafka consumer ([kafka-events.md](kafka-events.md)) |
| Remote passbook (Aastrika user service) | Platform | Kafka consumer via `PATCH /api/user/v1/passbook` | Not read by this service |

## Schema management

- Tables are created and altered by Hibernate at startup: `spring.jpa.hibernate.ddl-auto=update` ([application.properties:9](../src/main/resources/application.properties#L9)). There is no Flyway or Liquibase, and `update` never drops or narrows columns.
- Spring Boot's default physical naming strategy lower-cases table names and converts camelCase to snake_case. So `@Table(name="Designations")` becomes the table `designations`, and `Roles` becomes `roles`.
- `@GeneratedValue(strategy = IDENTITY)` on a `long` maps to a PostgreSQL `bigserial` / identity column.
- Primitive fields (`long id`, `long status`) produce `NOT NULL` columns. Every `String` maps to `varchar(255)`.

## Entity–relationship diagram

```mermaid
erDiagram
    DESIGNATIONS {
        bigint id PK
        varchar designation_id "business key (not unique-constrained)"
        varchar designation_name
        varchar designation_description
        bigint status
        timestamp createdon
        varchar createdby
    }
    ROLES {
        bigint id PK
        varchar role_id "business key (not unique-constrained)"
        varchar role_name
        varchar role_description
        bigint status
        timestamp createdon
        varchar createdby
    }
    ROLEDESIGNATIONMAP {
        bigint id PK
        varchar role_id "logical ref -> roles.role_id"
        varchar designation_id "logical ref -> designations.designation_id"
    }
    USER {
        bigint id PK
        varchar name
        varchar email
        varchar phone_num
    }
    PASSBOOK {
        bigint id PK
        json request "Passbook request document"
    }

    ROLES ||--o{ ROLEDESIGNATIONMAP : "role_id (logical)"
    DESIGNATIONS ||--o{ ROLEDESIGNATIONMAP : "designation_id (logical)"
```

**Relationships are logical only.** No `@ManyToOne`, `@OneToMany` or foreign-key constraints are declared. `roledesignationmap` links roles and designations through their **business keys** (`role_id`, `designation_id`), not through the surrogate `id`. No code reads or writes `roledesignationmap` or `user`; they exist only as tables.

## Entities

### Designations

[`model/Designations.java`](../src/main/java/com/sphere/compentencytool/model/Designations.java) → table `public.designations`. A job designation, for example a health-worker cadre, that competencies can be mapped against. Managed through `/designations` endpoints.

### Roles

[`model/Roles.java`](../src/main/java/com/sphere/compentencytool/model/Roles.java) → table `public.roles`. A functional role. Same shape and lifecycle as designations. Managed through `/roles` endpoints.

### RoleDesignationMap

[`model/RoleDesignationMap.java`](../src/main/java/com/sphere/compentencytool/model/RoleDesignationMap.java) → table `public.roledesignationmap`. A many-to-many association between roles and designations. It has a repository but no endpoints.

### User

[`model/User.java`](../src/main/java/com/sphere/compentencytool/model/User.java) → table `public."user"`. A leftover from an early prototype (the root README's `/api/user` examples). Nothing uses it. `user` is a reserved word in PostgreSQL, so hand-written SQL must quote it.

### Passbook

[`model/Passbook.java`](../src/main/java/com/sphere/compentencytool/model/Passbook.java) → table `public.passbook`. Each row stores one **passbook request document** in a PostgreSQL `json` column. The [`Request`](../src/main/java/com/sphere/compentencytool/model/Request.java) object is serialised by `hibernate-types` `JsonType`. The `@Column` annotations inside `Request` are not used for mapping; Jackson serialises the fields by name. The entity uses `@DynamicUpdate`.

Search uses PostgreSQL JSON operators on the document ([`passbookRepository`](../src/main/java/com/sphere/compentencytool/repository/passbookRepository.java)):

```sql
-- searchByTypeName
SELECT * FROM passbook WHERE request->>'typeName' = ?1;
-- searchByTypeNameUserId (see known-issues B1 for its parameter-order bug)
SELECT * FROM passbook WHERE request->>'userId' IN (?1) AND request->>'typeName' = ?2;
```

These queries do a full scan because no index is declared. To add one, consider `CREATE INDEX ON passbook ((request->>'typeName'), (request->>'userId'));`.

## Generated DDL (expected)

This is what Hibernate 5.6 with `PostgreSQLDialect` is expected to generate on an empty database:

```sql
create table public.designations (
    id bigserial not null,
    createdby varchar(255),
    createdon timestamp,
    designation_description varchar(255),
    designation_id varchar(255),
    designation_name varchar(255),
    status int8 not null,
    primary key (id)
);

create table public.roles (
    id bigserial not null,
    createdby varchar(255),
    createdon timestamp,
    role_description varchar(255),
    role_id varchar(255),
    role_name varchar(255),
    status int8 not null,
    primary key (id)
);

create table public.roledesignationmap (
    id bigserial not null,
    designation_id varchar(255),
    role_id varchar(255),
    primary key (id)
);

create table public."user" (
    id bigserial not null,
    email varchar(255),
    name varchar(255),
    phone_num varchar(255),
    primary key (id)
);

create table public.passbook (
    id bigserial not null,
    request json,
    primary key (id)
);
```

## Passbook request document

The same JSON shape is used in two places:

1. As the `request` column of the local `passbook` table (sent through `PATCH /compentencytool/v1/passbook`).
2. As the body the Kafka consumer sends to the remote passbook API (built in [`Api_services.getCourseInfo_parse`](../src/main/java/com/sphere/compentencytool/kafka/consumer/api/Api_services.java#L92-L121)).

In the local table, the document is stored *without* the outer `request` wrapper, because the column itself is `request`.

```mermaid
classDiagram
    class PassbookRequest {
        String userId
        String typeName
        CompetencyDetail[] competencyDetails
    }
    class CompetencyDetail {
        String competencyId
        CompetencyAdditionalParams additionalParams
        AcquiredDetails acquiredDetails
    }
    class CompetencyAdditionalParams {
        String competencyName
    }
    class AcquiredDetails {
        String acquiredChannel
        String competencyLevelId
        AcquiredAdditionalParams additionalParams
    }
    class AcquiredAdditionalParams {
        String courseId
        String courseName
    }
    PassbookRequest "1" *-- "1..*" CompetencyDetail
    CompetencyDetail *-- CompetencyAdditionalParams
    CompetencyDetail *-- AcquiredDetails
    AcquiredDetails *-- AcquiredAdditionalParams
```

Canonical example, as the consumer emits it. There is exactly one `competencyDetails` element per PATCH.

```json
{
  "request": {
    "userId": "0eb7e0aa-481a-4f00-a8be-f5173202507c",
    "typeName": "competency",
    "competencyDetails": [
      {
        "competencyId": "50",
        "additionalParams": {
          "competencyName": "Procurement and Distribution of HCM"
        },
        "acquiredDetails": {
          "acquiredChannel": "course",
          "competencyLevelId": "2",
          "additionalParams": {
            "courseId": "do_1134170689871134721450",
            "courseName": "Normal Labour & Birth and AMTSL"
          }
        }
      }
    ]
  }
}
```

The local `Request` class types `competencyDetails` as `List<Map<String,Object>>`, so the REST API accepts any keys inside each element. Only the consumer enforces the shape above.

## Transient data structures

These are read by the consumer but never stored by this service. Their fields are listed in [data-dictionary.md](data-dictionary.md#consumed-external-data):

- The Kafka certificate event (`edata.userIds`, `edata.courseId`). See [kafka-events.md](kafka-events.md#event-envelope).
- The content hierarchy response (`result.content.{name, identifier, competencies_v1}`).
- The competency entity response (`result.response.{name, levelId}`).

# Data Dictionary

These are field-level definitions for every data element the service stores, accepts or consumes. For structure, relationships and DDL, see [data-model.md](data-model.md).

**Column legend:** *Java* = the field's Java type. *DB* = the PostgreSQL type Hibernate generates. *Null* = whether the column allows NULL. *Source* = who sets the value.

## Database tables

### Table: designations

| Column | Java | DB | Null | Source | Description |
|---|---|---|---|---|---|
| `id` | `long` | `bigserial` PK | No | DB identity | Surrogate key, used in `/designations/{id}` paths |
| `designation_id` | `String` | `varchar(255)` | Yes | Client | Business identifier of the designation. Referenced by `roledesignationmap.designation_id`. **Not** unique-constrained. |
| `designation_name` | `String` | `varchar(255)` | Yes | Client | Display name |
| `designation_description` | `String` | `varchar(255)` | Yes | Client | Free-text description (max 255 chars) |
| `status` | `long` | `int8` | No | Client (defaults to `0` if omitted) | Lifecycle flag. The code defines no values. Convention: `1` = active, `0` = inactive. |
| `createdon` | `java.sql.Timestamp` | `timestamp` (no time zone) | Yes | Client | Creation time. Supplied by the caller, not set by the server. Overwritten on PUT. |
| `createdby` | `String` | `varchar(255)` | Yes | Client | Creator identifier (user id or name) |

### Table: roles

| Column | Java | DB | Null | Source | Description |
|---|---|---|---|---|---|
| `id` | `long` | `bigserial` PK | No | DB identity | Surrogate key, used in `/roles/{id}` paths |
| `role_id` | `String` | `varchar(255)` | Yes | Client | Business identifier of the role. Referenced by `roledesignationmap.role_id`. Not unique-constrained. |
| `role_name` | `String` | `varchar(255)` | Yes | Client | Display name |
| `role_description` | `String` | `varchar(255)` | Yes | Client | Free-text description |
| `status` | `long` | `int8` | No | Client (defaults to `0`) | Lifecycle flag. Same convention as designations. |
| `createdon` | `Timestamp` | `timestamp` | Yes | Client | Creation time |
| `createdby` | `String` | `varchar(255)` | Yes | Client | Creator identifier |

### Table: roledesignationmap

| Column | Java | DB | Null | Source | Description |
|---|---|---|---|---|---|
| `id` | `long` | `bigserial` PK | No | DB identity | Surrogate key |
| `role_id` | `String` | `varchar(255)` | Yes | — (no writer) | Logical reference to `roles.role_id` |
| `designation_id` | `String` | `varchar(255)` | Yes | — (no writer) | Logical reference to `designations.designation_id` |

### Table: user

Unused by the application.

| Column | Java | DB | Null | Description |
|---|---|---|---|---|
| `id` | `long` | `bigserial` PK | No | Surrogate key |
| `name` | `String` | `varchar(255)` | Yes | Person name |
| `email` | `String` | `varchar(255)` | Yes | Email address (PII) |
| `phone_num` | `String` | `varchar(255)` | Yes | Phone number (PII) |

### Table: passbook

| Column | Java | DB | Null | Source | Description |
|---|---|---|---|---|---|
| `id` | `long` | `bigserial` PK | No | DB identity | Surrogate key |
| `request` | `Request` | `json` | Yes | Client (`PATCH /passbook`) | A passbook request document without the outer wrapper. Fields are listed in the next section. |

## Passbook request document fields

This shape is used both by the local `passbook.request` column and by the consumer's outbound PATCH body (see [data-model.md](data-model.md#passbook-request-document)). Paths are relative to `request`.

| JSON path | Type | Required (consumer output) | Value source in consumer | Description |
|---|---|---|---|---|
| `userId` | string (UUID) | Yes | Kafka `edata.userIds[i]` | Platform user who acquired the competency. Also sent as the `x-authenticated-userid` header. |
| `typeName` | string | Yes | Constant `"competency"` | Passbook entry type. `"competency"` is the only value used. |
| `competencyDetails` | array | Yes, exactly 1 element | — | Competencies being recorded |
| `competencyDetails[].competencyId` | string | Yes | Hierarchy `competencies_v1[j].competencyId`, converted with `toString()` | Competency identifier in the competency entity service. Upstream it may be an int or a string; it is always emitted as a string. |
| `competencyDetails[].additionalParams.competencyName` | string | Yes | Hierarchy `competencies_v1[j].competencyName` | Human-readable competency name, as tagged on the course |
| `competencyDetails[].acquiredDetails.acquiredChannel` | string | Yes | Constant `"course"` | How the competency was acquired |
| `competencyDetails[].acquiredDetails.competencyLevelId` | string | No | Hierarchy `competencies_v1[j].level`, converted with `String.valueOf` | Level of the competency that the course certifies. If the course gives no `level`, this key is left out of the payload. |
| `competencyDetails[].acquiredDetails.additionalParams.courseId` | string | Yes | Hierarchy `result.content.identifier` | Course content id (`do_…`) |
| `competencyDetails[].acquiredDetails.additionalParams.courseName` | string | Yes | Hierarchy `result.content.name` | Course title |

### Enumerated values

| Field | Values emitted | Notes |
|---|---|---|
| `typeName` | `competency` | The search endpoint matches this field exactly and is case-sensitive |
| `acquiredChannel` | `course` | Commit `48cde41` changed this from `Course` to lowercase `course`. Older passbook entries may still have `Course`. |

## Passbook search request (`GetPassbook`)

| JSON path | Type | Required | Description |
|---|---|---|---|
| `request.typeName` | string | Effectively yes; if absent the response is empty | Matched against `passbook.request->>'typeName'` |
| `request.userId` | array of string | No | Restricts results to these users. Currently broken (see [known-issues.md → B1](known-issues.md#b1-passbook-search-by-user-binds-parameters-in-the-wrong-order)). |

## Consumed external data

These fields are read and never stored. Any other fields in these payloads are ignored.

### Kafka certificate event

Envelope and example: [kafka-events.md → Event envelope](kafka-events.md#event-envelope).

| JSON path | Type | Required | Used for |
|---|---|---|---|
| `edata.userIds` | array of string | Yes. If missing, the poll loop throws `JSONException` and stops (see [known-issues.md → B3](known-issues.md#b3-a-malformed-event-stops-consumption)). | Users who receive the course's competencies |
| `edata.courseId` | string | Yes. If missing, same failure. | Course whose hierarchy is fetched |

### Content hierarchy response

`GET {get.hierarchy}{courseId}?hierarchyType=detail` (see [external-integrations.md](external-integrations.md#1-content-hierarchy)).

| JSON path | Type | Used for |
|---|---|---|
| `result.content.name` | string | `courseName` |
| `result.content.identifier` | string | `courseId` |
| `result.content.competencies_v1` | JSON array, or a string containing a JSON array | List of competencies tagged on the course. Both forms are accepted. If it is missing, the whole event is aborted. |
| `competencies_v1[].competencyId` | int or string | `competencyId` and the entity lookup key |
| `competencies_v1[].competencyName` | string | `competencyName` |
| `competencies_v1[].level` | int or string, optional | `competencyLevelId` (left out when absent) |

Example `competencies_v1` values. Both are accepted; the first is what the hierarchy API currently returns.

```json
[{"competencyName":"Post Partum Hemorrage","competencyId":"107"}]
```

```json
"[{\"competencyId\":\"50\",\"competencyName\":\"Procurement and Distribution of HCM\",\"level\":2}]"
```

### Competency entity response

`POST {get.entityById}{competencyId}` (see [external-integrations.md](external-integrations.md#2-competency-entity-lookup)).

| JSON path | Type | Used for |
|---|---|---|
| `result.response` | object | The entity. If it is missing, the event is aborted. |
| `result.response.name` | string | Read but **not used** in the passbook payload. If it is missing, `JSONException` aborts the event, so it acts as an existence check. |
| `result.response.levelId` | integer | Read but **not used**. If it is not an integer, `ClassCastException` aborts the event. |

## Error response (`ErrorDetails`)

| Field | Type | Description |
|---|---|---|
| `timestamp` | ISO-8601 date-time | Server time when the error was handled |
| `message` | string | Exception message |
| `details` | string | Request description, in the form `uri=/compentencytool/v1/...` |

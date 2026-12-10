# Known Issues and Technical Debt

These issues come from reading the code at commit `740f979`. They have not been reproduced at runtime. IDs are stable so other documents can link to them.

**Severity:** 🔴 high, which means a security exposure, data loss or a broken feature. 🟠 medium, which means incorrect behaviour in edge cases. 🟡 low, which covers maintainability.

## Security

### S1. Secrets committed to the repository

**Severity:** 🔴 High

- [`application.properties:22`](../src/main/resources/application.properties#L22): a platform API bearer token (`Api.key`).
- [`application.properties:2-3`](../src/main/resources/application.properties#L2-L3): database credentials.
- [`ExternalServiceImpl.java:36-37`](../src/main/java/com/sphere/compentencytool/external/service/impl/ExternalServiceImpl.java#L36-L37): commented-out API key and a full end-user Keycloak access token that contains personal data (name, username, masked email).
- [`test.java:88`](../src/main/java/com/sphere/compentencytool/kafka/consumer/api/test.java#L88) and [`Api_services.java:187`](../src/main/java/com/sphere/compentencytool/kafka/consumer/api/Api_services.java#L187): a second API key in commented code.

**Fix:** rotate the keys. Remove them from the source and from git history (for example with `git filter-repo`). Load them from a secret store. Use placeholders in `application.properties`.

### S2. Credentials and tokens written to stdout

**Severity:** 🔴 High

- [`ServiceController.java:37`](../src/main/java/com/sphere/compentencytool/externalservice/controller/ServiceController.java#L37) prints the username and **password** for `/generate-token`.
- [`ServiceController.java:50`](../src/main/java/com/sphere/compentencytool/externalservice/controller/ServiceController.java#L50), [`ExternalServiceImpl.java:30-31,87`](../src/main/java/com/sphere/compentencytool/external/service/impl/ExternalServiceImpl.java#L30-L31) print `Authorization` and user tokens.
- [`Api_services.java:30`](../src/main/java/com/sphere/compentencytool/kafka/consumer/api/Api_services.java#L30) prints `Api.key` for every event.

**Fix:** delete these statements and use SLF4J with masking.

### S3. No authentication on inbound REST

**Severity:** 🔴 High

All CRUD endpoints, including DELETE, are unauthenticated. `/generate-token` is an open relay to Keycloak's password grant. **Fix:** add Spring Security (for example a resource server that validates Keycloak JWTs) or put the service behind an authenticating gateway.

## Correctness

### C1. Packaged jar does not expose the REST API

**Severity:** 🔴 High

The jar's `Start-Class` is `kafkaConsumer` ([pom.xml:84](../pom.xml#L84)), and its component-scan root is `…kafka.consumer.api`. Controllers, repositories, entities and `AppProperties` therefore fall outside the scan. The deployed container runs the consumer only. **Fix:** keep one `@SpringBootApplication` in `com.sphere.compentencytool` and start the consumer from a bean (for example an `ApplicationRunner` or a `@KafkaListener` with Spring Kafka). Alternatively, split the service into two deployables on purpose.

### B1. Passbook search by user binds parameters in the wrong order

**Severity:** 🔴 High

[`passbookRepository.java:17-18`](../src/main/java/com/sphere/compentencytool/repository/passbookRepository.java#L17-L18):

```java
@Query("... request->>'userId' IN (?1) and request->>'typeName' = ?2", nativeQuery = true)
List<Passbook> searchByTypeNameUserId(String typeName, List<String> user_ids);
```

`?1` binds to `typeName` and `?2` binds to the list. With one user id the query returns nothing. With several, the SQL is invalid and the endpoint returns `500`. **Fix:** swap the placeholders or use named parameters (`:userIds`, `:typeName`).

### B2. Consumer configuration bypasses Spring

**Severity:** 🟠 Medium

`propertiesCache` reads only OS environment variables with dotted names, so the defaults in `application.properties` are not applied to the consumer. A missing variable produces `null` URLs or a startup failure. See [configuration.md](configuration.md#two-configuration-mechanisms). **Fix:** make `Api_services` a Spring bean that uses `AppProperties`.

### B3. A malformed event stops consumption

**Severity:** 🔴 High

[`kafkaConsumer.java:62-69`](../src/main/java/com/sphere/compentencytool/kafka/consumer/api/kafkaConsumer.java#L62-L69):

- `msg.length() != 0 & msg != null` calls `length()` before the null check, and `&` does not short-circuit, so a `null` value throws `NullPointerException`.
- JSON parsing and field extraction are outside any try/catch.

Either exception ends the `while(true)` loop. Tomcat threads keep the JVM alive, so the process stays up and consumes nothing. **Fix:** put the per-record handling in a try/catch, check for null first with `&&`, and close the consumer and exit the process if the loop ends.

### B4. Silent partial processing and no retry

**Severity:** 🟠 Medium

[`Api_services.get_hierarchy`](../src/main/java/com/sphere/compentencytool/kafka/consumer/api/Api_services.java#L35-L48) catches every exception for the whole event. One failing competency or user drops the rest. Offsets auto-commit, so the event is never retried. **Fix:** handle errors per user and per competency, retry with backoff, add a dead-letter topic, and commit manually after successful processing.

### B5. `POST /passbook` returns an empty 200

**Severity:** 🟡 Low

If `typeName` is null, the controller returns `null`, so the response is `200` with no body ([`Controller.java:152-163`](../src/main/java/com/sphere/compentencytool/controller/Controller.java#L152-L163)). **Fix:** validate the input and return `400`.

### B6. Upstream HTTP errors become 500

**Severity:** 🟠 Medium

Proxy endpoints let `HttpStatusCodeException` reach the catch-all handler, so an upstream `401` or `404` is reported as `500`. **Fix:** catch the exception and pass through the upstream status and body.

### B7. DELETE of a missing id returns 500

**Severity:** 🟡 Low

[`Controller.java:73-81, 127-135`](../src/main/java/com/sphere/compentencytool/controller/Controller.java#L73-L81) turn `EmptyResultDataAccessException` into `500`. **Fix:** return `404`, or `204` for idempotent deletes.

### B8. `AppProperties.setKafkaGroupID()` does nothing

**Severity:** 🟡 Low

[`AppProperties.java:48-50`](../src/main/java/com/sphere/compentencytool/common/utils/AppProperties.java#L48-L50) takes no parameter and assigns the field to itself.

### B9. PUT overwrites audit fields and nulls omitted fields

**Severity:** 🟡 Low

`createdon` and `createdby` are replaced on every update, and any omitted field becomes null (or `0` for `status`). **Fix:** add `updatedon`/`updatedby`, keep the creation audit fields unchanged, and support partial updates.

### B10. PATCH `/passbook` always inserts

**Severity:** 🟡 Low

The verb suggests an update, but each call without `id` adds a new row, so duplicates build up. **Fix:** upsert on (`userId`, `typeName`), or use POST to create.

### B11. No HTTP timeouts

**Severity:** 🟠 Medium

None of the `RestTemplate` instances sets connection or read timeouts. A hung upstream blocks the single consumer thread indefinitely, and after 5 minutes the group rebalances. **Fix:** configure timeouts on a shared `RestTemplate` bean.

### B12. Hierarchy default URL points to production

**Severity:** 🟠 Medium

`get.hierarchy` defaults to `sphere.aastrika.org` (prod), while every other URL defaults to stage. A stage deployment that leaves it unset reads production content.

## Efficiency

### E1. Repeated competency lookups

**Severity:** 🟡 Low

The entity lookup runs once per user and competency pair, even though the result does not depend on the user, and the result is not used anyway ([`Api_services.java:82-88`](../src/main/java/com/sphere/compentencytool/kafka/consumer/api/Api_services.java#L82-L88)). **Fix:** look up each competency once per event, or drop the lookup if existence checking is not needed.

### E2. One PATCH per competency

**Severity:** 🟡 Low

The passbook request accepts a `competencyDetails` array, but the code sends one element per call. **Fix:** send all of a course's competencies for a user in one PATCH, if the passbook API supports it.

### E3. A new HttpClient per PATCH

**Severity:** 🟡 Low

[`Api_services.java:131-134`](../src/main/java/com/sphere/compentencytool/kafka/consumer/api/Api_services.java#L131-L134) builds a new client and connection pool for every call. **Fix:** reuse a single client.

## Maintainability

### M1. Logging

**Severity:** 🟡 Low

`System.out.println` is used throughout, and `logback.xml` turns off Spring, Apache and Kafka loggers ([configuration.md → Logging](configuration.md#logging)). There is no correlation (event id, user id) in the output.

### M2. Dead and unused code

**Severity:** 🟡 Low

- `test.java` is entirely commented out.
- `SearchObject`, `Constants`, the `User` and `RoleDesignationMap` entities and their repositories, and `GetPassbook.clone`/`Passbook.clone` are unused.
- The empty `repository/impl` package.
- The variables `entity_name`, `levelId` and `course_data` in `Api_services` are assigned but never used.

### M3. Naming and conventions

**Severity:** 🟡 Low

- "compentency" is misspelt in the artifact, package and URL names. It cannot be renamed without breaking clients.
- Class names are lower-case (`kafkaConsumer`, `passbookRepository`, `propertiesCache`).
- Methods use PascalCase or snake_case.
- A comment says "ROLE-DESIGNATION-MAPPING API's" above the passbook endpoints.

### M4. Stale root README

**Severity:** 🟡 Low

The root [`README.md`](../README.md) documents `/api/user` CRUD endpoints that do not exist. Replace it with a pointer to [`docs/`](README.md).

### M5. No meaningful tests

**Severity:** 🟡 Low

The only test is a context load that needs a live database, and CI skips it. The parsing in `getCourseInfo_parse` and the repository queries (including B1) are untested. **Fix:** add unit tests with sample hierarchy JSON and `@DataJpaTest` with Testcontainers PostgreSQL.

### M6. Schema managed by `ddl-auto=update`

**Severity:** 🟡 Low

There are no versioned migrations, indexes or constraints (for example uniqueness on `designation_id` or `role_id`). **Fix:** introduce Flyway.

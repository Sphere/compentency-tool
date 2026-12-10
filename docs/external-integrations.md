# External Integrations

These are all outbound HTTP calls the service makes. Configuration keys are defined in [configuration.md](configuration.md). The fields used from each response are listed in [data-dictionary.md → Consumed external data](data-dictionary.md#consumed-external-data).

## Summary

| # | Integration | Caller | Method | URL (config key + suffix) | Auth sent |
|---|---|---|---|---|---|
| 1 | Content hierarchy | Kafka consumer | GET | `{get.hierarchy}{courseId}?hierarchyType=detail` | `Authorization: {Api.key}` |
| 2 | Competency entity lookup | Kafka consumer | POST | `{get.entityById}{competencyId}` | none |
| 3 | Passbook update | Kafka consumer | PATCH | `{passbook.update.url}` | `Authorization: {Api.key}`, `x-authenticated-userid: {userId}` |
| 4 | User read | `GET /user/read/{id}` | GET | `{user.read.api}{userId}` | Caller's `Authorization` and `x-authenticated-user-token` forwarded |
| 5 | Content read | `GET /content/read/{id}` | GET | `{content.read.api}{contentId}` | none |
| 6 | Token generate | `POST /generate-token` | POST (form) | `{generate.token}` | none (credentials in the form) |
| 7 | Token verify | `GET /verify-token` | GET | `{verify.token}` | Caller's `Authorization` forwarded |

Calls 1–3 read their URLs from OS environment variables (`propertiesCache`). Calls 4–7 read them from Spring properties (`AppProperties`).

### Common client behaviour

- Each class creates a plain `new RestTemplate()`. No connection or read timeout is set, so a hung upstream blocks the calling thread indefinitely. For the consumer, that is the only thread.
- Call 3 uses `HttpComponentsClientHttpRequestFactory`, because the JDK `HttpURLConnection` cannot send `PATCH`. A new Apache `HttpClient` is built for **every** PATCH.
- The consumer handles responses by cutting the body from the first `{` to the last `}` and then parsing it with `org.json`.
- Every call sends `Accept: application/json`.
- There are no retries or circuit breakers. Non-2xx responses throw `HttpClientErrorException` or `HttpServerErrorException`.

---

## 1. Content hierarchy

Code: [`Api_services.get_hierarchy`](../src/main/java/com/sphere/compentencytool/kafka/consumer/api/Api_services.java#L25-L52)

Fetches the full course tree so the service can read the competencies tagged on it.

```http
GET {get.hierarchy}do_1134170689871134721450?hierarchyType=detail
Accept: application/json
Authorization: bearer <Api.key>
```

The default `get.hierarchy` is `https://sphere.aastrika.org/api/private/content/v3/hierarchy/`. That is the **production** host, while every other default points to stage.

Relevant response fragment:

```json
{
  "result": {
    "content": {
      "identifier": "do_1134170689871134721450",
      "name": "Normal Labour & Birth and AMTSL",
      "competencies_v1": [{"competencyId": "107", "competencyName": "Post Partum Hemorrage"}]
    }
  }
}
```

On error, the exception is caught, printed, and the event is dropped.

## 2. Competency entity lookup

Code: [`Api_services.get_entityById`](../src/main/java/com/sphere/compentencytool/kafka/consumer/api/Api_services.java#L160-L182)

Looks up the competency in the competency entity service. The result is not used in the payload, so in practice the call checks that the competency exists and has a `name` and an integer `levelId`.

```http
POST {get.entityById}50
Accept: application/json
Content-Type: application/json

{"filter":{"isDetail":true}}
```

The default `get.entityById` is `http://localhost:8083/getEntityById/`. It assumes a co-located competency entity service, so override it in every deployed environment.

Relevant response fragment:

```json
{ "result": { "response": { "id": 50, "name": "Procurement and Distribution of HCM", "levelId": 2 } } }
```

On error, an exception propagates to `get_hierarchy`, and the remaining users and competencies of the event are skipped.

## 3. Passbook update

Code: [`Api_services.Passbook_update`](../src/main/java/com/sphere/compentencytool/kafka/consumer/api/Api_services.java#L129-L158)

Records one acquired competency for one user. The body is the [passbook request document](data-model.md#passbook-request-document) with exactly one `competencyDetails` element.

```http
PATCH {passbook.update.url}
Accept: application/json
Content-Type: application/json
Authorization: bearer <Api.key>
x-authenticated-userid: 0eb7e0aa-481a-4f00-a8be-f5173202507c

{ "request": { "userId": "…", "typeName": "competency", "competencyDetails": [ { … } ] } }
```

The default `passbook.update.url` is `https://aastrika-stage.tarento.com/api/user/v1/passbook`. The response body is parsed and printed but not checked further. Any 2xx counts as success.

## 4. User read

Code: [`ExternalServiceImpl.read_user`](../src/main/java/com/sphere/compentencytool/external/service/impl/ExternalServiceImpl.java#L28-L48). Exposed as [`GET /user/read/{user_Id}`](api-reference.md#14-get-userreaduser_id).

```http
GET {user.read.api}{userId}
Accept: application/json
Authorization: <forwarded>
x-authenticated-user-token: <forwarded>
```

The default is `https://aastrika-stage.tarento.com/api/user/v2/read/`. The response body is returned unchanged.

## 5. Content read

Code: [`ExternalServiceImpl.read_content`](../src/main/java/com/sphere/compentencytool/external/service/impl/ExternalServiceImpl.java#L50-L65). Exposed as [`GET /content/read/{Content_Id}`](api-reference.md#15-get-contentreadcontent_id).

`GET {content.read.api}{contentId}`, sent without auth headers. The default is `https://aastrika-stage.tarento.com/api/content/v1/read/`.

## 6. Token generate (Keycloak)

Code: [`ExternalServiceImpl.Generate_token`](../src/main/java/com/sphere/compentencytool/external/service/impl/ExternalServiceImpl.java#L67-L77). Exposed as [`POST /generate-token`](api-reference.md#16-post-generate-token).

```http
POST {generate.token}
Content-Type: application/x-www-form-urlencoded

username=…&password=…&client_id=…&grant_type=password
```

The default is `https://aastrika-stage.tarento.com/auth/realms/sunbird/protocol/openid-connect/token`. Keycloak's token response (`access_token`, `refresh_token`, `expires_in`, …) is returned unchanged.

## 7. Token verify (Keycloak)

Code: [`ExternalServiceImpl.Verify_token`](../src/main/java/com/sphere/compentencytool/external/service/impl/ExternalServiceImpl.java#L79-L91). Exposed as [`GET /verify-token`](api-reference.md#17-get-verify-token).

`GET {verify.token}` with the forwarded `Authorization` header. The default is `…/auth/realms/sunbird/protocol/openid-connect/userinfo`. Returns the OIDC userinfo claims (`sub`, `name`, `preferred_username`, `email`, …).

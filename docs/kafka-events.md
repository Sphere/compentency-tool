# Kafka Events

The service is a **consumer only**. It publishes nothing to Kafka. Consumer code: [`kafkaConsumer.java`](../src/main/java/com/sphere/compentencytool/kafka/consumer/api/kafkaConsumer.java). Processing: [`Api_services.java`](../src/main/java/com/sphere/compentencytool/kafka/consumer/api/Api_services.java).

## Topic

| Property | Value | Configured by |
|---|---|---|
| Topic | `dev.issue.certificate.request` (default in `application.properties`) | Env var `kafka.topic` |
| Consumer group | `dev-activity-aggregate-updater-group` | Env var `kafka.groupID` |
| Bootstrap servers | `10.1.2.138:9092` | Env var `kafka.bootstrapServers` |
| Producer | Upstream Aastrika/Sunbird course-certificate pipeline (not in this repo) | — |

> These three values are read with `System.getenv("<dotted key>")`, **not** from `application.properties`. The defaults in that file are not applied to the consumer. See [configuration.md](configuration.md#two-configuration-mechanisms).

The topic and group names start with `dev.`. Each environment must set its own values. Because the group id looks like another service's (`activity-aggregate-updater`), check that it does not collide with an existing group on the same cluster. If it does, the two services split partitions between them and each sees only part of the events.

## Consumer configuration

A plain `org.apache.kafka.clients.consumer.KafkaConsumer` from kafka-clients 2.4.0. Spring Kafka is not used.

| Setting | Value | Set explicitly? | Effect |
|---|---|---|---|
| `bootstrap.servers` | env `kafka.bootstrapServers` | Yes | — |
| `group.id` | env `kafka.groupID` | Yes | Partitions are shared among instances in the same group |
| `key.deserializer` / `value.deserializer` | `StringDeserializer` | Yes | Values are parsed as JSON with `org.json` |
| `auto.offset.reset` | `latest` | Yes | A **new** group starts at the end of the topic, so older events are never processed |
| `enable.auto.commit` | `true` | No (client default) | Offsets are committed in the background, independent of processing success |
| `auto.commit.interval.ms` | `5000` | No (default) | — |
| `max.poll.records` | `500` | No (default) | — |
| `max.poll.interval.ms` | `300000` (5 min) | No (default) | If one batch takes longer than 5 minutes (500 events × N users × M competencies × 2 HTTP calls each), the consumer is removed from the group and the partition is rebalanced |
| Poll timeout | `100 ms` | Yes (`poll(Duration.ofMillis(100))`) | — |

## Event envelope

The event follows the Sunbird **certificate issue request** (`BE_JOB_REQUEST`) format. **Only `edata.userIds` and `edata.courseId` are read.** The other fields below show the typical upstream envelope for context; they are not validated or used. Field definitions are in [data-dictionary.md → Kafka certificate event](data-dictionary.md#kafka-certificate-event).

```json
{
  "eid": "BE_JOB_REQUEST",
  "ets": 1669881600000,
  "mid": "CertificateGenerator.1669881600000.4f0c…",
  "actor": { "id": "Course Certificate Generator", "type": "System" },
  "context": { "pdata": { "id": "org.sunbird.platform", "ver": "1.0" } },
  "object": { "id": "do_1134170689871134721450_0134170…", "type": "CourseCertificateGeneration" },
  "edata": {
    "action": "issue-certificate",
    "iteration": 1,
    "trigger": "auto-issue",
    "batchId": "0134170…",
    "courseId": "do_1134170689871134721450",
    "userIds": ["0eb7e0aa-481a-4f00-a8be-f5173202507c"],
    "reIssue": false
  }
}
```

Minimum valid event for this service:

```json
{ "edata": { "courseId": "do_1134170689871134721450", "userIds": ["<user-uuid>"] } }
```

## Processing semantics

For each record (detailed sequence in [flow-diagrams.md → Competency award flow](flow-diagrams.md#2-competency-award-flow-kafka--passbook)):

1. Skip the record if the value is empty or whitespace.
2. Parse the JSON and extract `edata.userIds` and `edata.courseId`.
3. Fetch the course hierarchy **once** per event.
4. For **each user × each competency** in `competencies_v1`:
   1. Look up the competency entity (one HTTP call).
   2. PATCH the user's passbook with that single competency (one HTTP call).

### Call volume

Each event triggers `1 + 2 × U × C` HTTP calls, where `U` is the number of `userIds` and `C` is the number of competencies on the course. The entity lookup is repeated for each user even though its result does not depend on the user. Caching it per event would reduce the count to `1 + C + U × C`.

### Ordering and concurrency

Records are processed strictly in order, one at a time, on the main thread. To add parallelism, run more instances in the same group, up to the topic's partition count.

## Delivery guarantees

Effectively **at-most-once per competency, without reporting failures**:

- Offsets auto-commit no matter whether processing succeeded.
- Any exception inside `Api_services.get_hierarchy` (HTTP error, parse error, missing field) is caught, printed and dropped. The remaining users and competencies **of that event** are skipped, and the event is never retried.
- Successful PATCHes made before a failure inside the same event are not rolled back, so an event can be partly applied.
- If the process crashes after a PATCH but before the auto-commit, the event is processed again. Re-delivery is therefore possible, and whether that is safe depends on the passbook API being idempotent.

## Failure modes

| Failure | Where | Outcome |
|---|---|---|
| Empty or whitespace value | poll loop | Skipped with a log line |
| `null` value (tombstone) | poll loop null check | `NullPointerException`: `msg.length()` runs before the null check. The **poll loop stops** (see B3). |
| Invalid JSON, or missing `edata` / `userIds` / `courseId` | poll loop | `JSONException` outside any try/catch. The **poll loop stops** (see B3). |
| Hierarchy API non-2xx | `get_hierarchy` | Event skipped |
| `competencies_v1` missing, or a string that is not valid JSON | `getCourseInfo_parse` | Event skipped |
| Entity service non-2xx, or `name` / `levelId` missing | `get_entityById` | Rest of the event skipped |
| Passbook API non-2xx | `Passbook_update` | Rest of the event skipped |
| Kafka broker unreachable | `KafkaConsumer` | The client retries indefinitely. Its warnings are **silenced**, because `logback.xml` sets `org.apache` to `OFF` (see [configuration.md → Logging](configuration.md#logging)). |

When the poll loop stops, the JVM keeps running, because embedded Tomcat threads are non-daemon. The process looks healthy but consumes nothing. After `max.poll.interval.ms` the member leaves the group. On restart, the offending record may be delivered again (if its offset was never committed) and stop the loop again. Both problems are tracked as [known-issues.md → B3](known-issues.md#b3-a-malformed-event-stops-consumption).

## Operational recipes

```bash
# Check group lag
kafka-consumer-groups.sh --bootstrap-server <broker> --describe \
  --group dev-activity-aggregate-updater-group

# Replay from a point in time (stop the service first)
kafka-consumer-groups.sh --bootstrap-server <broker> --group dev-activity-aggregate-updater-group \
  --topic dev.issue.certificate.request --reset-offsets --to-datetime 2026-12-01T00:00:00.000 --execute

# Skip a poison message on partition 0 at offset 1234
kafka-consumer-groups.sh --bootstrap-server <broker> --group dev-activity-aggregate-updater-group \
  --topic dev.issue.certificate.request:0 --reset-offsets --to-offset 1235 --execute

# Produce a test event
echo '{"edata":{"courseId":"do_113…","userIds":["<uuid>"]}}' | \
  kafka-console-producer.sh --bootstrap-server <broker> --topic dev.issue.certificate.request
```

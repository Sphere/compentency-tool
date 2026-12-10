# Glossary

| Term | Meaning in this service |
|---|---|
| **Aastrika** | The learning platform this service belongs to. It is built on the Sunbird stack. Its stage host is `aastrika-stage.tarento.com` and its production host is `sphere.aastrika.org`. |
| **Sunbird** | The open-source learning platform stack (content, course, user, Keycloak auth, Kafka-based jobs) that Aastrika extends |
| **Competency** | A skill or knowledge area, identified by `competencyId` in the competency entity service. Courses are tagged with competencies. |
| **Competency level** | The proficiency level a course certifies for a competency (`level` on the course, `competencyLevelId` in the passbook) |
| **`competencies_v1`** | A course metadata field: a JSON **string** that contains an array of `{competencyId, competencyName, level}` |
| **Competency entity service** | The service behind `get.entityById` that stores the master record for each competency |
| **Passbook** | A per-user record of acquired items (here, competencies), kept by the Aastrika user service at `/api/user/v1/passbook`. This service also has a local `passbook` table with the same document shape. |
| **`typeName`** | The passbook entry category. This service uses only `competency`. |
| **`acquiredChannel`** | How a passbook entry was earned. This service uses only `course`. |
| **Content hierarchy** | The full tree of a course (modules, resources, metadata), returned by `/content/v3/hierarchy/{id}` |
| **`do_…` id** | The Sunbird content identifier format, used for `courseId` |
| **Certificate issue event** | The Kafka message (`BE_JOB_REQUEST`, `edata.action = issue-certificate`) published when users finish a course batch. This service uses it as the trigger to award competencies. |
| **Designation** | A job title or cadre (for example a health-worker grade) kept as master data in this service |
| **Role** | A functional role kept as master data in this service, which can be mapped to designations through `roledesignationmap` |
| **`Api.key`** | The static platform API bearer token sent as `Authorization` on server-to-server calls |
| **`x-authenticated-userid`** | A Sunbird gateway header that names the user a server-side call acts for |
| **`x-authenticated-user-token`** | A Sunbird gateway header that carries the end user's Keycloak access token |
| **REST mode / consumer mode** | This documentation's names for the two runtime entry points (`CompentencyToolApplication` and `kafkaConsumer`). See [architecture-overview.md](architecture-overview.md#runtime-entry-points). |

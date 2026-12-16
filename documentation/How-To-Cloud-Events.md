# Specify Cloud Events

When specifying cloud events, the aspect model editor has a few limitations (state of document is release 6.3.0), thus one needs to specify in them finally in the Turlte file (`.ttl`).

## Limitations



## Resulting Rules

Rules for modelling CloudEvents in SAMM without an extra `"event"` wrapper:

- A shared library (`io.catenax.shared.cloudevents`) compliant to the latest CX-0151 / CX-XXXX standard MUST exist and MUST NOT contain a `samm:Aspect` definition (MS2-26).
- A thin generic `io.catenax.cloudevent` Aspect references those shared properties to generate the Stage-1 generic CloudEvent JSON Schema (which permits arbitrary `data` and extension attributes).
- A domain notification Aspect places the CloudEvents properties directly on the `samm:Aspect` (no `"event"` wrapper entity) so that generated JSON payloads and schemas conform to CloudEvents v1.0 at the root object.
- Domain notifications MUST hard-pin the following properties using `samm-c:Trait` + exact `samm-c:RegularExpressionConstraint` (keeping plain `String` / `URI` in generated POJOs instead of 1-value Java enums) and `samm:payloadName`:
  - `type` — following `net.catena-x.<use case>.<Specifier>.v<major>` with a single lowercase use-case segment and no business domain (e.g. `net.catena-x.digitaltwinevents.ConnectToParentSerializedPart.v4`, omitting the `Notification` Aspect suffix)
  - `datacontenttype` — optional, RECOMMENDED to be specified whenever `data` is set; reuse `ce:jsonDataContentType` (`^application/json$`) for JSON domain events
  - `dataschema` — pointing to `https://raw.githubusercontent.com/eclipse-tractusx/sldt-semantic-models/main/<namespace>/<version>/gen/<AspectName>-schema.json` (mandatory for Digital Twin Event notifications)
- A notification MAY include `subject` (mandatory for correlation/feedback notifications such as `FeedbackNotification`, omitted when unused):
  - For correlation/feedback notifications, constrain `subject` with `ext-uuid:UuidTrait` (`io.catenax.shared.uuid:2.2.0`) carrying the original CloudEvent `id` (version-agnostic RFC 9562 UUID, e.g. `"e678a546-8bb7-4491-8765-046fa39ac76c"`).

## Transforming Legacy APIs to CloudEvents (Rules of Thumb)

When migrating an existing notification REST API (e.g. `MessageHeaderAspect` + multiple endpoints with batch arrays) to CloudEvents, do not copy the old request bodies 1:1 into `data`. Instead, reshape the model around atomic events and CloudEvents transport semantics.

### 1. Lists: Flatten Outer Batch Lists, Keep Domain-Intrinsic Lists

- **Flatten outer transport/envelope lists** (such as `listOfItems` or `listOfEvents`):
  - Model every SAMM Aspect as **one single atomic event**.
  - Use CloudEvents HTTP **batched content mode** to send multiple events in one request:
    - Single event: HTTP header `Content-Type: application/cloudevents+json` with a single JSON object body.
    - Multiple events: HTTP header `Content-Type: application/cloudevents-batch+json` with a JSON array `[ { ... }, { ... } ]` of single CloudEvents (which may even mix different `type`s).
    - Inside each event, `datacontenttype` remains `"application/json"` because it describes that event's `data` payload — **not** the HTTP batch transport.
  - Why: Each occurrence gets its own `id` (for `source + id` deduplication and idempotent retries), its own `time`, its own `type` (for routing/authorization), and clean 1:1 correlation via `subject` in feedback events.
- **Keep lists inside `data` only when they are part of a single atomic domain fact**:
  - Keep a list if splitting it would break domain semantics or atomicity (e.g. `parentItems` inside `ConnectToChildAsBuiltData` / `ConnectToChildAsPlannedData` represents the usage list of one single child digital twin from `SingleLevelUsageAsBuilt` / `SingleLevelUsageAsPlanned`).
  - **Quick test:** *Can each list element happen independently, fail independently, or be retried/acknowledged independently?* If **yes** → flatten to single events + `application/cloudevents-batch+json`. If **no** (all elements belong to the same single entity snapshot/fact) → keep the list inside `data`.

### 2. Discriminators & Polymorphic Unions: Split into Dedicated Event Types

- **Promote lifecycle/action discriminators to separate past-tense event `type`s**:
  - Instead of one generic event with an `eventType` enum (`CreateSubmodel` / `UpdateSubmodel` / `DeleteSubmodel`), define dedicated Aspects (`SubmodelCreatedNotification`, `SubmodelUpdatedNotification`, `SubmodelDeletedNotification`).
  - Consumers can route, subscribe, and enforce contract authorization (`403 Forbidden` per event type) directly on the envelope `type` without parsing `data`.
- **Split polymorphic `oneOf` item unions into strictly typed Aspects**:
  - SAMM does not support flat JSON Schema `oneOf` unions on entities. Rather than merging variants into one "bag of optional properties" where schema validation cannot enforce required fields, create one Aspect per variant (e.g. `ConnectToParentSerializedPartNotification`, `ConnectToParentBatchNotification`, `ConnectToParentJisNotification`, `ConnectToParentPartTypeNotification`, and `ConnectToChildAsBuiltNotification` vs. `ConnectToChildAsPlannedNotification`).
  - Mixed variants can still be sent together in a single HTTP call via `application/cloudevents-batch+json`.
- **Omit redundant discriminators from `data`**:
  - Once the event `type` and `dataschema` unambiguously identify the lifecycle or entity kind (e.g. `AsBuilt` = `PartInstance`, `AsPlanned` = `PartType`), drop redundant fields such as `eventType` or `digitalTwinType` from `data`.
- **When NOT to split**:
  - Do not split events for simple status values or optional fields that do not change routing, authorization, or required payload structure.
  - Keep **one generic feedback/acknowledgment event** (e.g. `FeedbackNotification` with `status: OK | ERROR` and `subject` = original event `id`) rather than duplicating identical feedback schemas per request type — only introduce domain-specific feedback events when distinct structured response payloads are needed.

### 3. Legacy API to CloudEvents Mapping Summary

| Legacy API Pattern | CloudEvents Transformation | Example (`io.catenax.digital_twin_events:4.0.0`) |
| --- | --- | --- |
| Multiple endpoints (`/connect-to-parent`, `/submodel-update`, …) | Single `POST /notifications` routed by `type` | `net.catena-x.digitaltwinevents.<Specifier>.v4` |
| `header` (`MessageHeaderAspect`) | CloudEvents envelope attributes (`id`, `source`, `sourcebpnl`, `targetbpnl`, `time`, `type`, `dataschema`) | Flat root attributes on the `samm:Aspect` |
| `header.relatedMessageId` | `subject` carrying the original event `id` (UUID) | Mandatory `subject` on `FeedbackNotification` |
| Outer `listOfItems` / `listOfEvents` | Single-item `data` + HTTP `application/cloudevents-batch+json` | Single object in `data`; array at HTTP batch level |
| Domain-intrinsic child list (e.g. `parentItems`) | Keep list inside `data` | `ext-asbuilt:parentItems` on `ConnectToChildAsBuiltData` |
| Action/lifecycle enum (`eventType`) | Separate past-tense event Aspects; drop `eventType` | `SubmodelCreated` / `SubmodelUpdated` / `SubmodelDeleted` |
| Polymorphic `oneOf` item schema | Separate strictly typed Aspects; drop redundant `digitalTwinType` | `ConnectToParentSerializedPart` / `Batch` / `Jis` / `PartType` |
| Generic async processing ACK | Single generic `FeedbackNotification` correlated via `subject` | `FeedbackNotification` (`globalAssetId?`, `status`, `statusMessage?`) |

## FAQ

### How Do I Pin `type`, `dataschema`, `datacontenttype`, and Configure `subject`?

Place the unchanged `ce:*` properties directly on the `samm:Aspect` and define local properties with `samm:payloadName` for `type`, `dataschema`, (when needed `subject`), and `data` (reusing `ce:jsonDataContentType` for JSON-only events):

```turtle
:FeedbackNotification a samm:Aspect ;
   samm:properties (
      ce:id
      ce:source
      ce:specversion
      [ samm:property :feedbackType ; samm:payloadName "type" ]
      ce:sourcebpnl
      ce:targetbpnl
      ce:time
      [ samm:property ce:jsonDataContentType ; samm:optional true ; samm:payloadName "datacontenttype" ]
      [ samm:property :feedbackDataschema ; samm:payloadName "dataschema" ]
      [ samm:property :feedbackSubject ; samm:payloadName "subject" ]
      [ samm:property :feedbackData ; samm:payloadName "data" ]
   ) ;
   samm:operations ( ) ;
   samm:events ( ) .
```

> [!NOTE]
>
> Using flat `ce:*` properties on the `samm:Aspect` avoids both the extra `"event"` JSON wrapper and the SAMM inheritance example-override limitation ([esmf-sdk#1125](https://github.com/eclipse-esmf/esmf-sdk/issues/1125)). Every domain-specific `RegularExpressionConstraint` is a strict subset of the generic `io.catenax.cloudevent` schema, enabling clean two-stage validation (Stage 1: generic `CloudEvent-schema.json`, Stage 2: domain `<Aspect>-schema.json` selected via `dataschema` / `type`).
>

### What Do I Need to Change When the Shared Aspect Changes?

ddd

### How Do I Structure the Folders?

| Approach | Explanation | Folder Structure Sample | Influence on Versioning |
| --- | --- | --- | --- |
| A - API Versioning | Consider all notifications that belong to an api as ONE version. | - io.catenax.digital_twin_events/3.0.0<br>--- ConnectToParent.ttl<br>--- ConnectToChild.ttl<br>--- SubmodelUpdate.ttl<br>--- Feedback.ttl | A change in one aspect, bumps them all. |
| B - Notification Versioning | Consider each notification that belongs to an API as a distinct version | - io.catenax.digital_twin_events.feedback/3.0.0/Feedback.ttl<br>- io.catenax.digital_twin_events/connect_to_parent/4.0.0/ConnectToParent.ttl<br>- io.catenax.digital_twin_events/connect_to_parent/4.0.0/ConnectToChild.ttl | A change in one notification, bumps only that notification. |

### How Do I Create A Common OpenApi Definition From Multiple Events?

1. Generate the different openApis (`samm aspect <aspect-dir-and-filename> to openapi -o <target-dir-and-filename>`)
2. Draft new openAPI
3. Copy schemes to ``, link them in a notifications endpoint (sample below)

```yaml
paths:
  /notifications:
    post:
      requestBody:
        required: true
        content:
          application/cloudevents+json:
            schema:
              $ref: '#/components/schemas/DigitalTwinEvent'
          application/cloudevents-batch+json:
            schema:
              type: array
              items:
                $ref: '#/components/schemas/DigitalTwinEvent'
components:
  # common aligned responses from CX-XXXX / CX-0151
  responses:
    NoContent:
      description: No Content (accepted)
    BadRequest:
      description: Bad Request
    Unauthorized:
      description: Unauthorized
    Forbidden:
      description: Forbidden
  # copy your single-event SAMM schemas to this point
  schemas:
    DigitalTwinEvent:
      oneOf:
        - $ref: '#/components/schemas/ConnectToParentSerializedPartNotification'
        - $ref: '#/components/schemas/ConnectToParentBatchNotification'
        - $ref: '#/components/schemas/ConnectToParentJisNotification'
        - $ref: '#/components/schemas/ConnectToParentPartTypeNotification'
        - $ref: '#/components/schemas/ConnectToChildAsBuiltNotification'
        - $ref: '#/components/schemas/ConnectToChildAsPlannedNotification'
        - $ref: '#/components/schemas/SubmodelCreatedNotification'
        - $ref: '#/components/schemas/SubmodelUpdatedNotification'
        - $ref: '#/components/schemas/SubmodelDeletedNotification'
        - $ref: '#/components/schemas/FeedbackNotification'
    # ... your schemas
```

## NOTICE

This work is licensed under the CC-BY-4.0

- SPDX-License-Identifier: CC-BY-4.0
- SPDX-FileCopyrightText: 2026 Fraunhofer-Gesellschaft zur Foerderung der angewandten Forschung e.V. (represented by Fraunhofer ISST)
- SPDX-FileCopyrightText: 2026 Volkswagen AG
- Source URL: [https://github.com/eclipse-tractusx/sldt-semantic-models/docsumentation/How-To-Cloud-Events.md](https://github.com/eclipse-tractusx/sldt-semantic-models/docsumentation/How-To-Cloud-Events.md)
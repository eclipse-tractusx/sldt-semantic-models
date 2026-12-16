# Changelog

All notable changes to this model will be documented in this file.

## [4.0.0] 2026-12-16

### Changed

- Migrated Digital Twin Events from `io.catenax.shared.message_header:3.0.0` to flat, single-event CloudEvents v1.0 (`io.catenax.shared.cloudevents:1.0.0`), relying on HTTP `Content-Type: application/cloudevents-batch+json` for batching instead of nested `listOfItems` / `listOfEvents` arrays.
- Split `ConnectToParent` into four strictly typed single-item notifications (`ConnectToParentSerializedPartNotification`, `ConnectToParentBatchNotification`, `ConnectToParentJisNotification`, `ConnectToParentPartTypeNotification`) and split `SubmodelUpdate` into three lifecycle-specific notifications (`SubmodelCreatedNotification`, `SubmodelUpdatedNotification`, `SubmodelDeletedNotification`), giving ten total `4.0.0` Aspects (alongside `ConnectToChildAsBuiltNotification`, `ConnectToChildAsPlannedNotification`, and `FeedbackNotification`) using `net.catena-x.digitaltwinevents.<Specifier>.v4` event types.
- Omitted redundant `digitalTwinType` from `data` across all `ConnectToParent*` and `ConnectToChild*` notifications since each notification's CloudEvents `type` and `dataschema` unambiguously identify whether it refers to a `PartInstance` or `PartType`.
- Flattened `ConnectToChildAsBuiltNotification`, `ConnectToChildAsPlannedNotification`, and `FeedbackNotification` `data` payloads to single-item events (removing outer `listOfItems` wrappers).
- Made `sourcebpnl`, `targetbpnl`, `dataschema`, and `data` mandatory on all ten notifications; omitted `subject` where unused and made `subject` mandatory (version-agnostic RFC 9562 UUID via `io.catenax.shared.uuid:2.2.0`) on `FeedbackNotification`.
- Replaced `catenaXId` with `globalAssetId` via `io.catenax.shared.industry_core.common:2.0.0` (using version-agnostic RFC 9562 `UuidUrnTrait` and shared `information`) and upgraded BPNL constraints to uppercase-only `io.catenax.shared.business_partner_number:4.0.0`.
- Upgraded `ConnectToChildAsBuiltNotification` to `io.catenax.industry_core.single_level_usage_as_built:5.0.0` and `ConnectToChildAsPlannedNotification` to `io.catenax.industry_core.single_level_usage_as_planned:4.0.0`.

### Migration from v3.0.0 (CX-0151 API) to v4.0.0 (CloudEvents)

#### 1. Endpoint and Transport

- Replace the four v3.0.0 endpoints (`POST /connect-to-parent`, `POST /connect-to-child`, `POST /submodel-update`, `POST /feedback`) with a single `POST /notifications` endpoint routed by the CloudEvents `type` attribute.
- Send a single event with HTTP `Content-Type: application/cloudevents+json` and multiple events (replacing v3 `listOfItems` / `listOfEvents` arrays) as a JSON array with HTTP `Content-Type: application/cloudevents-batch+json`. Keep `"datacontenttype": "application/json"` on each individual event.
- Expect HTTP `204 No Content` on acceptance (replacing v3 `200 OK`), `400 Bad Request` on schema/format errors, and `403 Forbidden` if an event `type` is not covered by the negotiated contract.

#### 2. Endpoint & Payload Variant to v4 Notification Mapping

| v3.0.0 Endpoint & Variant | v4.0.0 Aspect | v4.0.0 CloudEvents `type` |
| --- | --- | --- |
| `POST /connect-to-parent` (`SerializedPartItem`) | `ConnectToParentSerializedPartNotification` | `net.catena-x.digitaltwinevents.ConnectToParentSerializedPart.v4` |
| `POST /connect-to-parent` (`BatchItem`) | `ConnectToParentBatchNotification` | `net.catena-x.digitaltwinevents.ConnectToParentBatch.v4` |
| `POST /connect-to-parent` (`JISItem`) | `ConnectToParentJisNotification` | `net.catena-x.digitaltwinevents.ConnectToParentJis.v4` |
| `POST /connect-to-parent` (`PartType` / `PartItem`) | `ConnectToParentPartTypeNotification` | `net.catena-x.digitaltwinevents.ConnectToParentPartType.v4` |
| `POST /connect-to-child` (`SingleLevelUsageAsBuilt`) | `ConnectToChildAsBuiltNotification` | `net.catena-x.digitaltwinevents.ConnectToChildAsBuilt.v4` |
| `POST /connect-to-child` (`SingleLevelUsageAsPlanned`) | `ConnectToChildAsPlannedNotification` | `net.catena-x.digitaltwinevents.ConnectToChildAsPlanned.v4` |
| `POST /submodel-update` (`eventType: CreateSubmodel`) | `SubmodelCreatedNotification` | `net.catena-x.digitaltwinevents.SubmodelCreated.v4` |
| `POST /submodel-update` (`eventType: UpdateSubmodel`) | `SubmodelUpdatedNotification` | `net.catena-x.digitaltwinevents.SubmodelUpdated.v4` |
| `POST /submodel-update` (`eventType: DeleteSubmodel`) | `SubmodelDeletedNotification` | `net.catena-x.digitaltwinevents.SubmodelDeleted.v4` |
| `POST /feedback` (`FeedbackPayload`) | `FeedbackNotification` | `net.catena-x.digitaltwinevents.Feedback.v4` |

#### 3. Header (`MessageHeaderAspect`) to CloudEvents Envelope Mapping

| v3.0.0 `header.*` | v4.0.0 CloudEvents Attribute | Notes |
| --- | --- | --- |
| `header.messageId` | `id` | Any RFC 9562 UUID (not restricted to UUID v4); must be unique per `source` and reused on retries. |
| *(new)* | `source` | Required W3C DID of the emitting participant (e.g. `did:web:example.com`). |
| `header.senderBpn` | `sourcebpnl` | Prefixed as `urn:bpn:<BPNL>` with uppercase-only BPNL (`BPNL[A-Z0-9]{12}`). |
| `header.receiverBpn` | `targetbpnl` | Prefixed as `urn:bpn:<BPNL>` with uppercase-only BPNL (`BPNL[A-Z0-9]{12}`). |
| `header.sentDateTime` | `time` | RFC 3339 / ISO 8601 timestamp. |
| `header.context` / `header.version` | `type`, `dataschema`, `specversion` | `specversion` is `"1.0"`; `type` and `dataschema` are hard-pinned per notification Aspect. |
| `header.relatedMessageId` | `subject` *(on `FeedbackNotification` only)* | Mandatory on `FeedbackNotification`, carrying the original CloudEvent `id` (UUID); omitted on all other v4 notifications. |
| `header.expectedResponseBy` | *(removed)* | No CloudEvents equivalent in v4.0.0. |

#### 4. Payload (`content` to `data`) Mapping

- **Rename `content` to `data` and flatten outer arrays:** Emit one CloudEvent per element of v3 `content.listOfItems` or `content.listOfEvents` (copying optional `content.information` onto each event's `data.information` if needed).
- **Remove redundant discriminators:** Drop `digitalTwinType` (from `ConnectToParent*` and `ConnectToChild*`) and `eventType` (from `Submodel*`); both are now encoded by `type` and `dataschema`.
- **Rename `catenaXId` to `globalAssetId`:** Update all asset identifiers to `globalAssetId` (accepting any RFC 9562 UUID with optional `urn:uuid:` prefix).
- **Upgrade `ConnectToChild*` usage schemas:** Migrate `parentItems` entries to `io.catenax.industry_core.single_level_usage_as_built:5.0.0` (as-built) and `io.catenax.industry_core.single_level_usage_as_planned:4.0.0` (as-planned), including uppercase-only BPNLs.
- **Flatten `Feedback`:** Emit one `FeedbackNotification` per processed original event with `subject` set to that event's `id` and `data` containing `{ globalAssetId?, status, statusMessage? }` instead of a nested `listOfItems`.

## [3.0.0] 2026-12-14

### Added

- Initial SAMM aspect models derived from the Catena-X Digital Twin Event Notification API specification (CX-0151 v3.0.0): `ConnectToParent`, `ConnectToChildAsBuilt`, `ConnectToChildAsPlanned`, `SubmodelUpdate`, and `Feedback`.

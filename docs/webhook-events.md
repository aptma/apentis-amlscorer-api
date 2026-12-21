# Webhook events V1

AMLscorer records one immutable event for each committed business transition, independent of configured connections. HTTP delivery is outside this version of the event contract.

The envelope contains a unique string `id`, schema `version` equal to `"1"`, the technical `event` name, the UTC detection time `createdAt` in ISO 8601 and a `data` object.

Every `data` object includes `businessRelationId` (an opaque string) and the external `crmCode` (nullable). Use `GET /v1.1/business-relations-by-id/{businessRelationId}` with the same customer's token. The result uses the existing `crmId` field. External codes retain their own lookup at `GET /v1.1/business-relations/{crmCode}`.

| Event | Additional data |
| --- | --- |
| `business_relation.blocked` | `blocked` is true for both soft and hard blocks. Switching between them produces no event. |
| `business_relation.unblocked` | `blocked` is false after activation or explicit removal of a block. |
| `kyc.status_changed` | `previousStatus` and `status` use `reviewed` and `to review`. Contacts are excluded. |
| `aml.status_changed` | `previousStatus` and `status` use the latest CRM assessment's `relationAcceptanceStatus` identifiers. |
| `document.collected` | `documentId`, `documentType` and `hasPhysicalFile` identify the collected version, its type and whether AMLscorer stores the file. |

The first assessment has a null `previousStatus`. Initialization, unchanged results and transitions to a null assessment produce no status event.

Both document GET endpoints expose the same `documentId` for the same stored version. A metadata-only registration qualifies with `hasPhysicalFile` equal to false. Temporary uploads qualify upon promotion. Validation and metadata edits retain the version ID and produce no further collection event.

This page lists what the phoss AP REST API must offer so that the cockpit can work without database access
(see [[Design Decisions]], D4 and D5). It compares the needs of each phase with the API of phoss AP
0.15.0-SNAPSHOT and proposes the missing endpoints.

Phase 1 is refined in [[phoss AP API Sketch Phase 1]].
The proposals are a starting point for the work in the [phoss-ap](https://github.com/phax/phoss-ap) repository.
Paths, parameter names and response fields are not final until they are implemented there.

## What exists today

Endpoints that the cockpit can use as they are:

| Endpoint                                            | Use in the cockpit                         | Limitation                                              |
|-----------------------------------------------------|--------------------------------------------|---------------------------------------------------------|
| `GET /api/ops/inbound/history?offset&limit`         | Inbound list                               | Plain array, active table only, fixed sort, no filter    |
| `GET /api/ops/inbound/size`                         | Dashboard: total count                     | Active table only; separate call from the list          |
| `GET /api/inbound/in-processing`                    | Dashboard: in processing                   | Returns the full list, the cockpit only needs the count  |
| `GET /api/inbound/status/{sbdhInstanceID}?includeArchive` | Detail view                          | Addressed by SBDH instance ID, which is not unique       |
| `GET /api/ops/inbound/{sbdhInstanceID}/payload`     | Payload download                           | Addressed by SBDH instance ID                            |
| `GET /api/inbound/missing-c4-country-code`, `GET /api/mls/missing` | Phase 2 overviews           | Full lists, not paged                                    |
| `GET /api/ops/outbound/history`, `/size`, `GET /api/outbound/status/{id}`, `GET /api/outbound/in-transmission` | Phase 3 | Same limitations as inbound |
| `GET /api/mls/sla/mls1`, `/mls2`                    | Phase 3 MLS SLA                            | -                                                       |
| `GET /api/ops/circuit-breakers`                     | Phase 3 circuit breakers                   | -                                                       |
| `GET /management/status`                           | Phase 3 AP status page; build version       | Not authenticated; can be disabled by configuration      |

Not available at all:

* An API version (only the build version in `/management/status` and in the OpenAPI document)
* Forwarding attempts and sending attempts of a transaction
* Lookup by internal transaction `ID` (outbound has `getByIDIncludingArchive` in the manager, but no endpoint;
  inbound has neither)
* Filtering, searching and sorting of transaction lists
* Listing archived transactions
* Counts per status or per date range

The `InboundTransactionResponse` also leaves out fields that the database holds and that are useful in a detail view:
incoming ID, AS4 timestamp, document size, document hash, C1 country code, signing certificate CN, MLS type and the
MLS related transaction IDs.

## Proposed extensions

All new endpoints are `GET`, require the API token, and follow the existing controller patterns
(`@Tag`, `@SecurityRequirement`, DTO with `fromDomain` in `phoss-ap-api`).
Transactions are addressed by their internal `ID` (D10). Paged lists use the envelope of D13.

### Phase 1

| No | Endpoint | Response | Notes |
|----|----------|----------|-------|
| E1 | `GET /api/info` | `{ "apiVersionMajor": 1, "apiVersionMinor": 0, "buildVersion": "...", "buildTimestamp": "..." }` | API version as of D11. Authenticated, unlike `/management/status`, and not affected by `management.status.enabled` |
| E2 | `GET /api/ops/inbound/transactions?offset=0&limit=25` | Envelope of `InboundTransactionResponse` | Active table, newest first. Replaces `history` + `size` for the cockpit. Parameter validation answers 400 instead of 500 |
| E3 | `GET /api/ops/inbound/transactions/{ID}?includeArchive=true` | `InboundTransactionResponse` (extended, see below) | 404 if not found |
| E4 | `GET /api/ops/inbound/transactions/{ID}/forwarding-attempts?includeArchive=true` | List of `{ ID, attemptDT, attemptStatus, errorCode, errorDetails }` | Oldest first |
| E5 | `GET /api/ops/inbound/transactions/{ID}/payload` | `application/octet-stream` | Includes archived transactions, like the existing payload endpoint |
| E6 | `GET /api/ops/inbound/statistics` | `{ "totalCount": 842, "inProcessingCount": 6 }` | Counts only, no lists |

Extension of `InboundTransactionResponse` (additive, so existing clients are not affected): `incomingID`,
`AS4Timestamp`, `documentSize`, `documentHash`, `c1CountryCode`, `signingCertCN`, `mlsTo`, `mlsType`,
`mlsOutboundTransactionID`, `mlsCorrelatedOutboundTransactionID`.

Manager changes in `phoss-ap-api` / `phoss-ap-db` for Phase 1:

* `IInboundTransactionManager.getByIDIncludingArchive (String)` (as it exists for outbound)
* `IInboundForwardingAttemptManager.getByTransactionIDIncludingArchive (String)`
* `IInboundTransactionManager.getInProcessingCount ()`
* An index on `received_dt` of `inbound_transaction` and `inbound_transaction_archive`, because the default sort of the list is by reception date.
  Added to the Flyway migration `V11` of phoss AP 0.15.2 on all four databases.

### Phase 2

| No | Endpoint | Notes |
|----|----------|-------|
| E7 | `GET /api/ops/inbound/transactions` with filter and sort parameters | See the parameter table below |
| E8 | `GET /api/ops/inbound/statistics?from=...&to=...` | Adds `countPerStatus` and the count of transactions received in the given range (e.g. "today", "last 7 days") |
| E9 | Paged variants of `in-processing`, `missing-c4-country-code` and `mls/missing` | Or covered by E7 with a status filter |

Filter and sort parameters for E7 (all optional, combined with AND):

| Parameter | Meaning |
|-----------|---------|
| `status` | One or more `EInboundStatus` IDs, repeated parameter |
| `receivedFrom`, `receivedTo` | ISO-8601 date-time range on `received_dt` |
| `senderID`, `receiverID` | Participant identifier, exact match |
| `docTypeID` | Document type identifier, exact match |
| `search` | Exact match on SBDH instance ID, AS4 message ID or internal ID |
| `scope` | `active` (default), `archive` or `all` |
| `sort` | One of `receivedDT` (default), `status`, `senderID`, `receiverID`, `docTypeID` |
| `order` | `desc` (default) or `asc` |

Free text "contains" search over all columns is deliberately not proposed: it cannot use indexes and gets slow on
large tables. The DataTables search box is mapped to the exact-match `search` parameter.

Manager change: a query method taking one criteria object (filters, sort, offset, limit) and returning the page plus
the matching count, implemented once per database dialect inside `phoss-ap-db`. Additional indexes are decided
when the filters are implemented.

### Phase 3

The same set as Phase 1 and 2 for outbound (`/api/ops/outbound/transactions...`, sending attempts instead of
forwarding attempts, sort by `createdDT`). The MLS SLA, circuit breaker and status endpoints exist already.

## Read-only token

See D15 in [[Design Decisions]]: an optional, separate API token in phoss AP that only grants `GET` requests
below `/api/`. This is in the backlog and not part of Phases 1 to 3.

This page sketches the phoss AP changes for Phase 1 of the cockpit (work package WP2 in the [[Implementation Plan]]).
It refines endpoints E1 to E6 of [[Required phoss AP API Extensions]] down to classes, method signatures and SQL,
based on the phoss AP 0.15.0-SNAPSHOT sources. It is a sketch for the implementation in the
[phoss-ap](https://github.com/phax/phoss-ap) repository, not code that exists.
The changes target phoss AP 0.16.0; they are not part of 0.15.2.

Decisions applied: D10 (internal `ID`), D11 (API version), D12 (the cockpit parses JSON itself, so field names
are the contract), D13 (paged envelope). See [[Design Decisions]].

## Overview

| Area | Module | Change |
|------|--------|--------|
| API version constants | `phoss-ap-api` | `CPhossAP.API_VERSION_MAJOR`, `CPhossAP.API_VERSION_MINOR` |
| DTOs | `phoss-ap-api` | New `ApiInfoResponse`, `PagedResponse <T>`, `InboundForwardingAttemptResponse`, `InboundStatisticsResponse`; additive fields in `InboundTransactionResponse` |
| Manager interfaces | `phoss-ap-api` | 3 new methods |
| JDBC implementations | `phoss-ap-db` | Implementations of the 3 methods |
| Flyway | `phoss-ap-db` | `V9__InboundReceivedIndex.sql` for PostgreSQL, MySQL, DB2, H2 |
| Controllers | `phoss-ap-webapp` | New `InfoController`; 5 new methods in `OperationsController` |
| Docs | phoss AP wiki | API Specification, News and noteworthy |

Everything is additive. No existing endpoint, response field or manager method changes.

## E1: API version

### Constants

In `CPhossAP` (`phoss-ap-api`):

```java
/**
 * The major version of the HTTP API. Increased for incompatible changes of existing endpoints.
 *
 * @since 0.16.0
 */
public static final int API_VERSION_MAJOR = 1;

/**
 * The minor version of the HTTP API. Increased for every backwards compatible addition (endpoint, optional
 * parameter, response field, enum value). Reset to 0 when the major version increases.
 *
 * @since 0.16.0
 */
public static final int API_VERSION_MINOR = 0;
```

Rule for phoss AP contributors (to be written into the phoss AP wiki "API Specification" and its `CLAUDE.md`
if there is one by then): every change to anything below `/api/` bumps one of the two numbers in the same commit.

### Endpoint

New `InfoController` in `phoss-ap-webapp`, under the API token like all `/api/` paths:

```java
@RestController
@RequestMapping ("/api")
@Tag (name = "Info", description = "API version information for API clients.")
@SecurityRequirement (name = OpenApiConfig.SECURITY_SCHEME_NAME)
public class InfoController
{
  @GetMapping ("/info")
  @Operation (summary = "Get the API version", description = "Returns the API version and the build version of phoss AP.")
  @ApiResponses ({ @ApiResponse (responseCode = "200", description = "API information") })
  public ResponseEntity <ApiInfoResponse> getInfo ()
  {
    return ResponseEntity.ok (new ApiInfoResponse (CPhossAP.API_VERSION_MAJOR,
                                                   CPhossAP.API_VERSION_MINOR,
                                                   CPhossAPVersion.BUILD_VERSION,
                                                   CPhossAPVersion.BUILD_TIMESTAMP));
  }
}
```

Response:

```json
{
  "apiVersionMajor": 1,
  "apiVersionMinor": 0,
  "buildVersion": "0.16.0",
  "buildTimestamp": "2026-12-06T21:54:20Z"
}
```

Two integer fields instead of one `"1.0"` string, so that no client has to parse a version string.
The cockpit accepts phoss AP if `apiVersionMajor` equals its supported major and `apiVersionMinor` is at least its
required minor.

## E2: Paged list of inbound transactions

### Envelope DTO

Generic, reused for outbound in Phase 3:

```java
@Schema (description = "One page of a list result")
public class PagedResponse <T>
{
  @Schema (description = "0-based index of the first returned item")
  private long offset;
  @Schema (description = "Maximum number of items requested")
  private int limit;
  @Schema (description = "Number of items in the list, without any filter")
  private long totalCount;
  @Schema (description = "Number of items matching the filter. Equal to totalCount if no filter is applied")
  private long filteredCount;
  @Schema (description = "The items of this page")
  private List <T> items;
  // default constructor, all-args constructor, getters and setters like the other DTOs
}
```

### Endpoint

In `OperationsController`:

```java
@GetMapping ("/inbound/transactions")
public ResponseEntity <PagedResponse <InboundTransactionResponse>> getInboundTransactions (
    @RequestParam (name = "offset", defaultValue = "0") final int offset,
    @RequestParam (name = "limit", defaultValue = "25") final int limit)
{
  if (offset < 0 || limit < 1 || limit > MAX_PAGE_SIZE)
    return ResponseEntity.badRequest ().build ();

  final IInboundTransactionManager aTxMgr = APJdbcMetaManager.getInboundTransactionMgr ();
  final long nTotal = aTxMgr.getTransactionCount ();
  final var aTxs = aTxMgr.getAllTransactions (offset, limit);
  return ResponseEntity.ok (new PagedResponse <> (offset,
                                                  limit,
                                                  nTotal,
                                                  nTotal,
                                                  new ArrayList <> (aTxs.getAllMapped (InboundTransactionResponse::fromDomain))));
}
```

* `MAX_PAGE_SIZE = 1000`, a constant in the controller. The DataTables page sizes of the cockpit are at most 100.
* Uses the existing `getAllTransactions` / `getTransactionCount`. Count and page are two statements, not one
  database transaction; a transaction arriving in between makes the count off by one for one refresh. This is
  accepted for a monitoring view.
* The existing `/inbound/history` and `/inbound/size` stay unchanged.
* Phase 2 adds filter and sort parameters to the same endpoint, and a criteria based manager method.

## E3: Inbound transaction by ID

### Manager

`IInboundTransactionManager` (mirrors `IOutboundTransactionManager.getByIDIncludingArchive`):

```java
/**
 * Get the inbound transaction with the given internal ID, looking first in the active table and then in the
 * archive table.
 *
 * @param sID
 *        The internal transaction ID. May be <code>null</code>.
 * @return <code>null</code> if no such transaction exists in either table.
 * @since 0.16.0
 */
@Nullable
IInboundTransaction getByIDIncludingArchive (@Nullable String sID);
```

Implementation in `InboundTransactionManagerJdbc`: `getByID (sID)`, and if that is `null` the same `SELECT COLS ...
WHERE id=?` against `m_sTableName + "_archive"` - the same structure as the existing
`getBySbdhInstanceIDIncludingArchive`, but `id` is unique, so no "more than one row" case.

### Endpoint

```java
@GetMapping ("/inbound/transactions/{id}")
public ResponseEntity <InboundTransactionResponse> getInboundTransaction (
    @PathVariable ("id") final String sID,
    @RequestParam (name = "includeArchive", defaultValue = "false") final boolean bIncludeArchive)
```

`200` with the DTO, or `404`.

### Additive fields in `InboundTransactionResponse`

Mapped in `fromDomain` from `IInboundTransaction`; all may be `null`:

| JSON field | Getter | Type |
|------------|--------|------|
| `incomingID` | `getIncomingID` | String |
| `AS4Timestamp` | `getAS4Timestamp` | ISO-8601 String, like `receivedDT` |
| `documentSize` | `getDocumentSize` | Number |
| `documentHash` | `getDocumentHash` | String |
| `c1CountryCode` | `getC1CountryCode` | String |
| `signingCertCN` | `getSigningCertCN` | String |
| `mlsTo` | `getMlsTo` | String |
| `mlsType` | `getMlsType` | String (ID of the `EPeppolMLSType` value) |
| `mlsOutboundTransactionID` | `getMlsOutboundTransactionID` | String |
| `mlsCorrelatedOutboundTransactionID` | `getMlsCorrelatedOutboundTransactionID` | String |

`documentPath` is deliberately not exposed: it reveals the storage layout and the payload endpoint covers the need.
`InboundTransactionResponse.toJson ()` (forwarder sidecar files) is not changed.

## E4: Forwarding attempts

### Manager

`IInboundForwardingAttemptManager`:

```java
/**
 * Get all forwarding attempts for the given inbound transaction, ordered by attempt date. If the active table has
 * no attempts for the transaction, the archive table is queried.
 *
 * @param sInboundTransactionID
 *        The parent inbound transaction ID. Never <code>null</code>.
 * @return A list of attempts. Never <code>null</code> but may be empty.
 * @since 0.16.0
 */
@NonNull
ICommonsList <IInboundForwardingAttempt> getByTransactionIDIncludingArchive (@NonNull String sInboundTransactionID);
```

Archiving moves a transaction and its attempts in one database transaction (`ArchivalManagerJdbc`), so the attempts
of one transaction are either all active or all archived. "Active first, then archive" is therefore correct and
needs no `UNION`.

### DTO and endpoint

```java
@Schema (description = "One forwarding attempt of an inbound transaction")
public class InboundForwardingAttemptResponse
{
  private String ID;
  private String inboundTransactionID;
  private String attemptDT;      // ISO-8601
  private String attemptStatus;  // EAttemptStatus ID: "success" or "failed"
  private String errorCode;
  private String errorDetails;
  public static InboundForwardingAttemptResponse fromDomain (@NonNull final IInboundForwardingAttempt a) { ... }
}
```

```java
@GetMapping ("/inbound/transactions/{id}/forwarding-attempts")
public ResponseEntity <List <InboundForwardingAttemptResponse>> getInboundForwardingAttempts (
    @PathVariable ("id") final String sID,
    @RequestParam (name = "includeArchive", defaultValue = "false") final boolean bIncludeArchive)
```

`404` if the transaction itself does not exist (checked with `getByID` / `getByIDIncludingArchive`), otherwise
`200` with a possibly empty list. A plain list is fine here: the number of attempts per transaction is small and
bounded by the retry configuration.

## E5: Payload by ID

```java
@GetMapping (value = "/inbound/transactions/{id}/payload", produces = MediaType.APPLICATION_OCTET_STREAM_VALUE)
public ResponseEntity <byte []> getInboundPayloadByID (@PathVariable ("id") final String sID)
```

Same logic as the existing `/inbound/{sbdhInstanceID}/payload` (which also falls back to the archive), but resolving
the transaction with `getByIDIncludingArchive`. The shared part (read document from the storage backend, 404 if
missing) is moved into a private helper used by both methods.

Phase 1 keeps `byte []` like the existing endpoint. Streaming large payloads is a separate improvement for both
endpoints.

## E6: Statistics

### Manager

`IInboundTransactionManager`:

```java
/**
 * @return The number of active inbound transactions that are still being processed, i.e. the number of entries
 *         {@link #getAllInProcessing()} would return.
 * @since 0.16.0
 */
@Nonnegative
long getInProcessingCount ();
```

Implementation: `SELECT COUNT(*) FROM inbound_transaction WHERE status IN (?,?,?,?,?,?)` with the same six statuses
as `getAllInProcessing` (`received`, `verification_deferred`, `forwarding`, `forward_failed`, `recovering`,
`receive_recovering`). The status list moves into one private constant used by both methods, so they cannot drift
apart. Covered by the existing `idx_inbound_status` index.

### DTO and endpoint

```java
@GetMapping ("/inbound/statistics")
public ResponseEntity <InboundStatisticsResponse> getInboundStatistics ()
```

```json
{
  "totalCount": 842,
  "inProcessingCount": 6
}
```

Phase 2 adds `countPerStatus` and range counts as further fields - additive, so a minor API version bump.

## Flyway migration V12

New index for the default sort order of E2, one file per database.
V9 to V11 are already used (`V9__Claim`, `V10__TableCharset`, `V11__AdditionalIndexes`), so V12 is the next free version at the time of writing; check it again when WP2 starts.

```sql
-- V12__InboundReceivedIndex.sql (same statement for PostgreSQL, MySQL, DB2 and H2)
CREATE INDEX idx_inbound_received_dt ON inbound_transaction (received_dt);
```

The archive table gets an index on `received_dt` only in Phase 2, together with archive browsing.

## Tests

| Test | Covers |
|------|--------|
| `JdbcManagerIntegrationTest` (`phoss-ap-db`, extend) | `getByIDIncludingArchive` for active, archived and unknown IDs; `getInProcessingCount` equals `getAllInProcessing ().size ()`; `getByTransactionIDIncludingArchive` before and after archiving; the V9 migration runs as part of the test database setup |
| `OperationsControllerTest` (`phoss-ap-webapp`, extend) | 400 for invalid `offset`/`limit`, 404 for unknown IDs, envelope counts |
| New `InfoControllerTest` | Response fields; 401 without token (or covered by `ApiTokenFilterTest`) |
| `InboundTransactionResponseTest` (`phoss-ap-api`, extend) | Mapping of the additive fields |

## Documentation in phoss AP

* `API-Specification.md`: new section for `/api/info` with the versioning rule; the five new operations endpoints;
  the additive response fields.
* `News-and-noteworthy.md`: entry under the upcoming version.
* `Database-Design-Notes.md`: the new index.

## Open points

* Whether `/api/info` should also carry the most relevant parts of `/management/status` (Peppol stage, seat ID).
  The cockpit would show them in its header. Proposal: not in Phase 1; the AP status page in Phase 3 decides.

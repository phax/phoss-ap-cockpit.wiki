This page sketches the phoss AP changes for Phase 1 of the cockpit (work package WP2 in the [implementation plan](https://github.com/phax/phoss-ap-cockpit/blob/main/docs/plan.md)).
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
| Shared libraries (prerequisite) | ph-commons, ph-db | S1 to S3, see [Shared building blocks](#shared-building-blocks-prerequisite) |
| DTOs | `phoss-ap-api` | New `ApiInfoResponse`, `PagedResponse <T>`, `InboundForwardingAttemptResponse`, `InboundStatisticsResponse`; additive fields in `InboundTransactionResponse` |
| Filter | `phoss-ap-api` | New `InboundTransactionFilter` |
| Manager interfaces | `phoss-ap-api` | 5 new methods |
| Column enum and JDBC implementations | `phoss-ap-db` | New `EInboundTransactionColumn`; implementations of the 5 methods |
| Database indices | `phoss-ap-db` | Already in `V11__AdditionalIndexes` of phoss AP 0.15.2, see [Database indices](#database-indices) |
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

## Shared building blocks (prerequisite)

phoss SMP already has server side paging, sorting and free text search for DataTables in ON_DEMAND mode.
E2 reuses it instead of building a second variant.
What exists today:

| Building block | Location | Used by |
|----------------|----------|---------|
| `IPagingSpec`, `PagingSpec`, `SortField` | ph-commons `ph-collection`, `com.helger.collection.paging` | SMP managers, ph-oton DataTables |
| `DBPagingHelper`, `IDBColumnNameResolver` | ph-db `ph-db-api`, `com.helger.db.api.paging` (since 8.4.2) | SMP SQL backend |
| `ITableColumn`, `TableColumnHelper`, `SortColumn` | ph-commons `ph-collection`, `com.helger.collection.paging` (since 12.9.5, before in ph-oton-core) | SMP column enums (`ESMPServiceGroupColumn` etc.) |
| `IDBTableColumn`, `DBTableColumnHelper`, `DBSearchCondition` | ph-db `ph-db-api`, `com.helger.db.api.paging` (since 8.5.6, before in `SMPJDBCQueryHelper` of phoss SMP) | SMP SQL backend |
| `DataTablesOnDemandRequest` / `...Result` / `IDataTablesOnDemandDataProvider` | ph-oton `ph-oton-datatables` | SMP pages, later the cockpit |

phoss AP could not use the column types while they were in `ph-oton-core` (phoss AP does not depend on it) and in `SMPJDBCQueryHelper` (SMP internal).
They were therefore extracted (done, not yet released):

* **S1 (ph-commons 12.9.5)**: moved `ITableColumn`, `SortColumn` and `TableColumnHelper` from `ph-oton-core` to `ph-collection` (`com.helger.collection.paging`), next to `IPagingSpec`.
  They only use ph-commons types.
  The ph-oton types stay as deprecated subtypes respectively delegates for one release.
* **S2 (ph-db 8.5.6)**: moved the database independent parts of `SMPJDBCQueryHelper` to `ph-db-api` (`com.helger.db.api.paging`):
  * `IDBTableColumn <DATATYPE> extends ITableColumn <DATATYPE>` with `getAllSQLColumnNames ()` - the SQL part of `ISMPTableColumn`, which then extends it and only adds the MongoDB field names.
  * `DBTableColumnHelper` with `LIKE_ESCAPE_CHAR`, `getLikePattern (String)`, `DBSearchCondition` / `createSearchCondition (IDBTableColumn [], String)`, `createColumnNameResolver (IDBTableColumn [])` and `getOrderByAndPagingClause (EDatabaseSystemType, IDBTableColumn [], IPagingSpec)` (the latter using `DBPagingHelper` with the default sort fields of the columns).
  * `SMPJDBCQueryHelper` delegates to it; the LOB, "exists any row" and string concatenation helpers can move along, but nothing in phoss AP needs them.
* **S3 (ph-commons 12.9.5)**: `ESortOrder` has the IDs `asc` and `desc` (`getID ()`, `getFromIDOrNull (String)`), and `SortField` has a string form for HTTP parameters (`receiveddt:desc`) with `getAsString ()` and `parseOrNull (String)`, so that the cockpit client and the phoss AP controller use the same format.
  The sort order is optional when parsing (`receiveddt` means ascending).

phoss AP 0.16.0 therefore needs at least ph-commons 12.9.5 and ph-db 8.5.6, and does not need ph-oton-core.
ph-oton 10.11.1 deprecates its old types for removal; phoss SMP 8.9.0 already uses the new ones.

## E2: Paged, filtered and searchable list of inbound transactions

One endpoint serves both lists of the cockpit ("Active" and "Archive"), with paging, sorting, a free text search and the filters by status and reception date.

### Column enum

In `phoss-ap-db` (it carries SQL column names, so it does not belong to `phoss-ap-api`), modelled on `ESMPServiceGroupColumn`.
The IDs are part of the API contract (sort field names) and are documented in the phoss AP API specification.

```java
public enum EInboundTransactionColumn implements IDBTableColumn <IInboundTransaction>
{
  RECEIVED_DT ("receiveddt", "received_dt", true, false, ESortOrder.DESCENDING, x -> x.getReceivedDT ().toString ()),
  SBDH_INSTANCE_ID ("sbdhinstanceid", "sbdh_instance_id", false, true, null, IInboundTransaction::getSbdhInstanceID),
  AS4_MESSAGE_ID ("as4messageid", "as4_message_id", false, true, null, IInboundTransaction::getAS4MessageID),
  SENDER_ID ("senderid", "sender_id", false, true, null, IInboundTransaction::getSenderID),
  RECEIVER_ID ("receiverid", "receiver_id", false, true, null, IInboundTransaction::getReceiverID),
  DOC_TYPE_ID ("doctypeid", "doc_type_id", false, true, null, IInboundTransaction::getDocTypeID);

  // fields, constructor and getters exactly like ESMPServiceGroupColumn
}
```

* Searchable: SBDH instance ID, AS4 message ID, sender, receiver, document type - matched as "contains, ignoring case".
* Sortable in Phase 1: only the reception date (default order: newest first), because it is the only indexed one.
  More sortable columns are a flag in the enum plus an index (Phase 2).
* The value providers use the existing getters of `IInboundTransaction`; they are only needed for in-memory sorting and searching (`TableColumnHelper`), the SQL backend uses the column names.

### Filter

In `phoss-ap-api`, immutable, everything optional except the table:

```java
@Immutable
public final class InboundTransactionFilter
{
  private final boolean m_bArchive;
  private final ICommonsSet <EInboundStatus> m_aStatuses;   // empty = all
  private final OffsetDateTime m_aReceivedFrom;             // inclusive, may be null
  private final OffsetDateTime m_aReceivedTo;               // exclusive, may be null
  // constructor, getters

  // No status, date or search restriction - used for the total count
  public static InboundTransactionFilter allOf (final boolean bArchive) { ... }
}
```

### Manager

`IInboundTransactionManager`, the same shape as `ISMPServiceGroupManager.getAllSMPServiceGroups (eFilter, aPagingSpec, sSearchText)`:

```java
/**
 * Get one page of the inbound transactions matching the filter and the search text.
 *
 * @param aFilter
 *        The filter, including the choice between the active and the archive table. May not be <code>null</code>.
 * @param aPagingSpec
 *        The paging specification. Sort fields are resolved via EInboundTransactionColumn - unknown or non-sortable
 *        field names are ignored, because they come from a client. May not be <code>null</code>.
 * @param sSearchText
 *        The free text to search for in all searchable columns, ignoring case. May be <code>null</code> or empty.
 * @return Never <code>null</code> but maybe empty.
 * @since 0.16.0
 */
@NonNull
@ReturnsMutableCopy
ICommonsList <IInboundTransaction> getAllTransactions (@NonNull InboundTransactionFilter aFilter,
                                                       @NonNull IPagingSpec aPagingSpec,
                                                       @Nullable String sSearchText);

/**
 * @return The number of inbound transactions matching the filter and the search text.
 * @since 0.16.0
 */
@Nonnegative
long getTransactionCount (@NonNull InboundTransactionFilter aFilter, @Nullable String sSearchText);
```

Implementation in `InboundTransactionManagerJdbc` (the database type is already passed to its constructor):

```java
final ICommonsList <Object> aParams = new CommonsArrayList <> ();
final String sWhere = _getWhereClause (aFilter, sSearchText, aParams);   // status IN (...), received_dt range,
                                                                         // DBTableColumnHelper.createSearchCondition
final String sSQL = "SELECT " +
                    COLS +
                    " FROM " +
                    (aFilter.isArchive () ? m_sTableName + "_archive" : m_sTableName) +
                    sWhere +
                    DBTableColumnHelper.getOrderByAndPagingClause (m_eDBType,
                                                                   EInboundTransactionColumn.values (),
                                                                   aPagingSpec);
```

* All values are prepared statement parameters; only column names from the enum and the fixed status list reach the SQL text.
* `DBPagingHelper` produces `LIMIT/OFFSET` for MySQL and `OFFSET ... FETCH` for DB2, H2 and PostgreSQL, unlike the existing `getAllTransactions (offset, limit)`, which uses `LIMIT/OFFSET` for every database.
* The search is `LOWER(col) LIKE ? ESCAPE '!'` over five columns, which uses no index.
  This is acceptable for a couple of thousand rows; the archive is bounded by the cleanup retention.
* The existing `getAllTransactions (int, int)` and `getTransactionCount ()` stay for `/inbound/history` and `/inbound/size`.

### Endpoint

In `OperationsController`:

```java
@GetMapping ("/inbound/transactions")
public ResponseEntity <PagedResponse <InboundTransactionResponse>> getInboundTransactions (
    @RequestParam (name = "archive", defaultValue = "false") final boolean bArchive,
    @RequestParam (name = "offset", defaultValue = "0") final int offset,
    @RequestParam (name = "limit", defaultValue = "25") final int limit,
    @RequestParam (name = "sort", required = false) final List <String> aSort,
    @RequestParam (name = "search", required = false) final String sSearch,
    @RequestParam (name = "status", required = false) final List <String> aStatusIDs,
    @RequestParam (name = "receivedFrom", required = false) final String sReceivedFrom,
    @RequestParam (name = "receivedTo", required = false) final String sReceivedTo)
{
  if (offset < 0 || limit < 1 || limit > MAX_PAGE_SIZE)
    return ResponseEntity.badRequest ().build ();

  // Unknown status IDs and unparsable date times -> 400; unknown sort fields are ignored by the resolver
  final InboundTransactionFilter aFilter = ...;
  final ICommonsList <SortField> aSortFields = new CommonsArrayList <> ();
  if (aSort != null)
    for (final String sSort : aSort)
    {
      // Unparsable values are ignored like unknown sort fields
      final SortField aSortField = SortField.parseOrNull (sSort);
      if (aSortField != null)
        aSortFields.add (aSortField);
    }
  final PagingSpec aPagingSpec = new PagingSpec (offset, limit, aSortFields);

  final IInboundTransactionManager aTxMgr = APJdbcMetaManager.getInboundTransactionMgr ();
  final long nTotal = aTxMgr.getTransactionCount (InboundTransactionFilter.allOf (bArchive), null);
  final long nFiltered = aTxMgr.getTransactionCount (aFilter, sSearch);
  final var aTxs = aTxMgr.getAllTransactions (aFilter, aPagingSpec, sSearch);
  return ResponseEntity.ok (new PagedResponse <> (offset,
                                                  limit,
                                                  nTotal,
                                                  nFiltered,
                                                  aTxs.getAllMapped (InboundTransactionResponse::fromDomain)));
}
```

Example: `GET /api/ops/inbound/transactions?archive=true&offset=0&limit=25&sort=receiveddt:desc&search=9915:test&status=forwarded&receivedFrom=2026-12-01T00:00:00Z`

* `sort` uses the string form of S3 (`<column ID>:asc|desc`, see `SortField.getAsString ()`), repeatable.
* `MAX_PAGE_SIZE = 1000`, a constant in the controller. The DataTables page sizes of the cockpit are at most 100.
* `totalCount` counts the chosen table without filter and search, `filteredCount` with them - exactly the two numbers of `DataTablesOnDemandResult`.
* Count and page are separate statements, not one database transaction; a transaction arriving in between makes the counts off by one for one refresh. This is accepted for a monitoring view.
* The existing `/inbound/history` and `/inbound/size` stay unchanged.

### PagedResponse envelope

Generic, reused for outbound in Phase 3:

```java
@Schema (description = "One page of a list result")
public class PagedResponse <T>
{
  @Schema (description = "0-based index of the first returned item")
  private long offset;
  @Schema (description = "Maximum number of items requested")
  private int limit;
  @Schema (description = "Number of items in the list, without filter and search")
  private long totalCount;
  @Schema (description = "Number of items matching filter and search. Equal to totalCount if neither is applied")
  private long filteredCount;
  @Schema (description = "The items of this page")
  private List <T> items;
  // default constructor, all-args constructor, getters and setters like the other DTOs
}
```

### Use in the cockpit

The cockpit's `IDataTablesOnDemandDataProvider` takes `DataTablesOnDemandRequest.getPagingSpec ()` and `getSearchText ()` as they are, reads status, date range and the active/archive choice from the request scope, and maps them 1:1 onto the query parameters.
The DataTables column names are the column IDs of `EInboundTransactionColumn`, so the sort fields pass through unchanged.
The result maps 1:1 onto `new DataTablesOnDemandResult (totalCount, filteredCount, rows)`, as in phoss SMP's `PageSecureServiceGroup`.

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
| `mlsTo` | `getMlsTo` | String |
| `mlsType` | `getMlsType` | String (ID of the `EPeppolMLSType` value) |
| `mlsCorrelatedOutboundTransactionID` | `getMlsCorrelatedOutboundTransactionID` | String |

`getSigningCertCN` and `getMlsOutboundTransactionID` are already exposed as `c2SubjectName` and `mlsOutboundTransactionID` (since 0.15.0).
The JSON names are derived from the getters of the DTO (Jackson), so a getter `getAS4Timestamp` gives `AS4Timestamp` and `getID` gives `ID`; the getters must be named so that the JSON names in this table come out.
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

## Database indices

The indices for the default sort order and the date range filter of E2, for the active and the archive table, are already part of the Flyway migration `V11__AdditionalIndexes` of phoss AP 0.15.2 (not yet released when they were added), on all four databases:

```sql
CREATE INDEX idx_inbound_received_dt       ON inbound_transaction (received_dt);
CREATE INDEX idx_inbnd_arch_received_dt    ON inbound_transaction_archive (received_dt);
```

So E2 needs no Flyway migration of its own.
The archive table needs the index already in Phase 1, because the cockpit lists the archive too (spec FR-005).
The free text search uses no index (see E2).

## Tests

| Test | Covers |
|------|--------|
| `JdbcManagerIntegrationTest` (`phoss-ap-db`, extend) | `getAllTransactions` / `getTransactionCount` with filter and search for the active and the archive table: status and date filter, search in each searchable column, `%` and `_` in the search text matched literally, paging without overlap, unknown sort field ignored; `getByIDIncludingArchive` for active, archived and unknown IDs; `getInProcessingCount` equals `getAllInProcessing ().size ()`; `getByTransactionIDIncludingArchive` before and after archiving |
| `EInboundTransactionColumnTest` (`phoss-ap-db`, new) | IDs unique; a default sort column exists; forged sort field names do not resolve (as `SMPJDBCQueryHelperTest`) |
| `OperationsControllerTest` (`phoss-ap-webapp`, extend) | 400 for invalid `offset`/`limit`, unknown status IDs and unparsable dates; 404 for unknown IDs; envelope counts with and without filter |
| New `InfoControllerTest` | Response fields; 401 without token (or covered by `ApiTokenFilterTest`) |
| `InboundTransactionResponseTest` (`phoss-ap-api`, extend) | Mapping of the additive fields |

## Documentation in phoss AP

* `API-Specification.md`: new section for `/api/info` with the versioning rule; the five new operations endpoints;
  the query parameters of `/inbound/transactions` and the column IDs usable in `sort`; the additive response fields.
* `News-and-noteworthy.md`: entry under the upcoming version.
* `Database-Design-Notes.md`: the new indices.

## Open points

* The detail view marks archived transactions (spec User Story 2), but `InboundTransactionResponse` does not say whether a transaction came from the archive.
  Proposal: an additive boolean field `archived` in the responses of E2 and E3 (set from the table that was read).
  Until then the cockpit knows it only from the list it came from.
* Whether `/api/info` should also carry the most relevant parts of `/management/status` (Peppol stage, seat ID).
  The cockpit would show them in its header. Proposal: not in Phase 1; the AP status page in Phase 3 decides.

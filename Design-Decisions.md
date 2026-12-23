This page records the architecture decisions for phoss-ap-cockpit, with their source and reasoning.
Decisions D1 to D9 come from the review in [phoss-ap discussion #104](https://github.com/phax/phoss-ap/discussions/104).
Decisions D10 to D15 come from the implementation planning. D11 to D13 were confirmed by the maintainer on
2026-12-07; D10 and D14 are cockpit internal decisions of the project owner; D15 was moved to the backlog.
Decisions D16 to D19 come from the assessment of the first version on 2026-12-22 (see [Go decision for the first version](#go-decision-for-the-first-version)).

## Overview

| ID  | Topic                         | Decision                                                      | Status    |
|-----|-------------------------------|---------------------------------------------------------------|-----------|
| D1  | Repository                    | Separate repository `phax/phoss-ap-cockpit`                   | Decided   |
| D2  | UI technology                 | Server side rendering with ph-oton and ph-oton-bootstrap5     | Decided   |
| D3  | Lists                         | DataTables in ON_DEMAND mode                                  | Decided   |
| D4  | Access to phoss AP            | REST API only, no database access                             | Decided   |
| D5  | Query capabilities            | Extend the phoss AP API; no custom SQL in the cockpit         | Decided   |
| D6  | Version coupling              | Through a versioned API, not through the DB schema            | Decided   |
| D7  | Release cadence               | Independent releases; SNAPSHOT dependencies only during initial development | Decided |
| D8  | User store                    | XML first (ph-oton default), SQL via `ph-oton-jdbc` later     | Decided   |
| D9  | Internationalisation          | Translatable texts from the start                             | Decided   |
| D10 | Identification of transactions| Internal transaction `ID`, not the SBDH instance ID           | Decided   |
| D11 | API version format            | `major.minor` API version, separate from the build version    | Decided   |
| D12 | API client                    | Own client module with its own DTOs, tolerant reader          | Decided   |
| D13 | Paged responses               | Envelope with total count and items in one response           | Decided   |
| D14 | Packaging                     | WAR plus Docker image; Jetty runner for development           | Decided   |
| D15 | API token                     | A dedicated read-only API token in phoss AP                   | Backlog   |
| D16 | Access rights                 | One writable API token; the cockpit's roles separate looking and acting | Decided |
| D17 | Inbound lists                 | Two lists, "Active" and "Archive"                             | Decided   |
| D18 | Search and filters            | Free text search and status/date filters in Phase 1, built like phoss SMP | Decided |
| D19 | Roles                         | Predefined roles only; administrators user group holds all roles | Decided |

## Decided

### D1: Separate repository

The cockpit is "a separate project, independent of the core so that it can be maintained completely separately"
with different release cycles. Repository: https://github.com/phax/phoss-ap-cockpit.

### D2: Server side rendering with ph-oton

Server side rendered UIs have quick turnaround times and depend less on browser state. ph-oton and
ph-oton-bootstrap5 bring authentication, user, user group and role management, audit and system pages out of the box,
as used by phoss SMP and the Peppol Directory. The limited set of UI controls is accepted; missing ones can be added
to ph-oton.

### D3: DataTables in ON_DEMAND mode

Only the requested page is fetched. ph-oton-datatables supports this through `DataTablesOnDemandHelper`,
`IDataTablesOnDemandDataProvider` and `DataTablesOnDemandResult`; phoss SMP's `PageSecureServiceGroup` is the
reference implementation. Nothing is kept in the HTTP session.

### D4: REST API only - supersedes the direct database access of the proposal

The [[original proposal|Requirements Proposal v0.1]] depended on `phoss-ap-db` and read the phoss AP database directly.
This was revised in the review (2026-11-11):

* An API based approach avoids that too many users act on the database.
* Direct DB access creates a deeper relationship between phoss AP and the cockpit and makes things more complex in
  the long run.
* With an API, the connection can be versioned cleanly.
* The cockpit runtime needs no DB access.

Consequences:

* No dependency on `phoss-ap-db`, no JDBC drivers, no Flyway handling in the cockpit.
* The database compatibility requirement of the proposal (PostgreSQL, MySQL, DB2, H2) no longer applies to the
  cockpit; it is phoss AP's concern.
* The payload download goes through the API, so the cockpit needs no access to the phoss AP storage backend.

### D5: Extend the phoss AP API

All list, count, filter and detail operations needed by the cockpit are added to phoss AP ("we need to heavily
extend the API for this"). The underlying manager interfaces (`IInboundTransactionManager` etc.) are extended rather
than adding custom SQL, so that the differences between database systems stay in phoss AP.
See [[Required phoss AP API Extensions]].

### D6: Version coupling through the API

The cockpit must only work with matching phoss AP versions. Instead of reading `flyway_schema_history` or a
metadata table, the cockpit checks a version exposed by the API (see D11).

### D7: Release cadence

During initial development the cockpit may depend on SNAPSHOT versions. In the long run it depends on released
versions only, and the two projects are released independently. Because the cockpit has no compile time dependency
on phoss AP (see D12), "depending on a phoss AP version" means "requiring a minimum API version at runtime".

### D8: User store

Start with the XML based user store, which is the ph-oton default (`PhotonSecurityManager` with its XML factory,
files below the configured data path). Once the data structures are solid, it can be switched to SQL using
[ph-oton-jdbc](https://github.com/phax/ph-oton/tree/master/ph-oton-jdbc), in a separate database or schema - never in
the phoss AP database.

### D9: Translatable texts

Components are designed translatable from the start, following the pattern of e.g.
[`EEN16931TaxSchemeCode`](https://github.com/phax/en16931-basics/blob/main/src/main/java/com/helger/en16931/basics/codelist/EEN16931TaxSchemeCode.java):
enums annotated with `@Translatable`, implementing `IHasDisplayText` and creating their texts with `TextHelper`.

## Planning decisions

### D10: Identify transactions by internal ID

The existing phoss AP endpoints address a transaction by its SBDH instance ID. In the database this column is
indexed but **not unique** (`V1__InitDatabase.sql`), so with duplicate detection set to anything other than
`reject` two rows may share it. The cockpit therefore addresses transactions by the internal `ID` (already part of
every response DTO). The SBDH instance ID remains a search criterion.

### D11: Explicit API version

phoss AP exposes an API version of the form `major.minor`, independent of the build version:

* `minor` is increased for every backwards compatible addition (new endpoint, new optional parameter, new response
  field, new enum value).
* `major` is increased for incompatible changes.
* A cockpit release declares the API major version it supports and the minimum minor version it needs.
* `GET /api/info` returns the two parts as separate integers (`apiVersionMajor`, `apiVersionMinor`), see
  [[phoss AP API Sketch Phase 1]].

The build version alone is not suitable: it says nothing about compatibility, and SNAPSHOT builds share one version.

### D12: Own API client module with tolerant reading

The cockpit contains a small client module that calls the phoss AP API with ph-httpclient and parses the JSON with
ph-json into its own read-only DTOs. It does not depend on `phoss-ap-api`:

* No compile time coupling, so the release cycles stay independent (D7).
* Unknown fields are ignored and unknown enum values are kept as raw strings, so a newer phoss AP within the same
  API major version does not break the cockpit.
* No Jackson, no Swagger annotations on the cockpit's classpath.

The price is a duplicated set of DTO classes (a few hundred lines).

### D13: Paged responses as an envelope

The existing `/api/ops/inbound/history` returns a plain JSON array; the total needs a second call to
`/api/ops/inbound/size`, and the two can be inconsistent. New list endpoints return one envelope:

```json
{
  "offset": 0,
  "limit": 25,
  "totalCount": 842,
  "filteredCount": 17,
  "items": [ ... ]
}
```

This maps directly to `DataTablesOnDemandResult (totalCount, filteredCount, rows)`.

### D14: Packaging

Like phoss SMP: the build produces a WAR file, a Docker image based on Tomcat is provided, and a
`RunInJetty...` class in the test sources starts the cockpit locally with `ph-oton-jetty`.
phoss AP itself is a Spring Boot application, but the cockpit follows the ph-oton deployment model, which avoids
mixing Spring with ph-oton.

### D15: Read-only API token

Today phoss AP has one shared API token (`phase4.api.requiredtoken`) which grants every `/api/` endpoint, including
outbound submission and operational actions. A read-only cockpit should not hold a token that can send documents.
Proposal: phoss AP gets an optional second token for read-only access that only grants `GET` requests below `/api/`.
Until that exists, the cockpit works with the full token, and only calls `GET` endpoints.

Status: moved to the backlog (2026-12-07) - not part of the current work.

## Decisions of the first version

### Go decision for the first version

On 2026-12-22 the idea of a read-only cockpit was assessed (problem, evidence, options) and got a **go**.

* Problem: service provider staff running phoss AP cannot see what it received - single transactions, status, forwarding history and content - without API scripting or database access.
* Demand: confirmed by the maintainer beyond discussion #104 from non-public channels; expected volumes are a couple of thousand transactions.
* Goal: a "smart database view" as the operators' primary way to look into the AP; measurement and performance stay with OpenTelemetry.
* Approach: an inbound-only, read-only slice on top of D1 to D15, with filters and search because of the volumes, within a budget of a few weeks.
* Read-only only for the initial phases, to get a usable and safe version out early and collect feedback.

The result is the Phase 1 part of the [[Specification]].

### D16: One writable token, roles inside the cockpit

The users are service provider staff, and the cockpit is an internal tool that is not exposed to the Internet.
It holds one phoss AP API token, which technically allows writing.
Looking and acting are separated by the cockpit's own roles (ph-oton-security), not by the token.
Viewing payloads is a separate role, because payloads may contain personal data.
A read-only token in phoss AP (D15) stays in the backlog.

### D17: Two inbound lists, "Active" and "Archive"

phoss AP archives successfully completed transactions shortly after completion, so most documents are only found in its archive.
The cockpit offers two lists with the same columns, search and filters: "Active" (in processing, recently received, failed and not yet closed) and "Archive".
Search and filters are kept when switching between them.
The detail view works for both.

### D18: Free text search and filters in Phase 1

With a couple of thousand transactions a list without search and filters is not usable, so both move from Phase 2 into Phase 1.
Search and paging reuse the building blocks of phoss SMP instead of new ones: `ITableColumn` and `SortField` from ph-commons, `DBTableColumnHelper` and `DBSearchCondition` from ph-db (see [[phoss AP API Sketch Phase 1]]).
Dedicated filters by sender, receiver and document type stay in Phase 2.

### D19: Predefined roles and the administrators user group

Rights are predefined roles ("view inbound transactions", "view payloads"); administrators cannot define new rights.
Users get roles only through user groups.
Administration is available to the members of the predefined administrators user group, which always holds all roles.
A change of the initial password is possible ("Change your password" page, as in phoss SMP) but not enforced; a password policy is in the backlog.

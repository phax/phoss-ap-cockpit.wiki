This page is the binding specification of phoss-ap-cockpit: what it does and why.
How it is built is described in the [implementation plan](https://github.com/phax/phoss-ap-cockpit/blob/main/docs/plan.md) in the code repository.
The reasoning behind the decisions is recorded in [[Design Decisions]], the needed additions to phoss AP in [[Required phoss AP API Extensions]].
It replaces the former "Requirements" page and is based on the [[original proposal|Requirements Proposal v0.1]] by @cacerescarlos and the review feedback in [phoss-ap discussion #104](https://github.com/phax/phoss-ap/discussions/104).

## Goal

A management user interface for phoss AP that gives the service provider's staff visibility into received (inbound) and sent (outbound) business documents, without querying the REST API by hand or looking into the database.
It is a "smart database view", not a monitoring tool: measurement and performance stay with OpenTelemetry.

The cockpit is read-only in its first phases.

## Guiding principles

* **Separate project** - phoss-ap-cockpit lives in its own repository with its own release cycle.
  It is not a module of phoss-ap.
* **API only** - the cockpit talks to phoss AP exclusively via the phoss AP REST API.
  It has no access to the phoss AP database, no dependency on `phoss-ap-db` and needs no JDBC driver at runtime.
* **Versioned contract** - the coupling between a cockpit version and a phoss AP version is expressed through an explicit API version that the cockpit checks, not through the database schema.
* **Server side rendering** - the UI is rendered on the server with ph-oton and ph-oton-bootstrap5, like phoss SMP and the Peppol Directory.
  No JavaScript framework.
* **Translatable from day one** - every UI text is defined in a translatable way, even though only English ships first.
* **Incremental delivery** - the UI shows only features that actually work.
  A feature appears once the phoss AP API supports it.

## Phases

### Phase 1: Read-only inbound cockpit (first version)

Specified in detail [below](#phase-1-specification); it needs phoss AP 0.16.0.

* Login, users, user groups and predefined roles; "Change your password"
* Connection to exactly one phoss AP instance, including a compatibility check of the API version
* Overview with the number of active inbound transactions and of those in processing
* Two inbound lists, "Active" and "Archive", paged, with free text search and filters by status and reception date range
* Detail view of one inbound transaction including its forwarding attempts
* Download of the inbound payload, guarded by its own role
* Audit of logins, user administration, detail views and payload downloads

### Phase 2: Extended inbound

* Dedicated filters by sender, receiver and document type
* Sorting by additional columns
* Overview counters per status and per date range (received today, last 7 days)
* Overview of transactions that are in processing, missing a C4 country code or missing an MLS

### Phase 3: Outbound and MLS

* Outbound transaction list, detail view and sending attempts
* MLS overview and the MLS SLA reports (`mls1`, `mls2`)
* Circuit breaker overview
* AP status page (the information of `/management/status`)

### Later (explicitly not planned yet)

* Operational actions (replay, re-verify, close, circuit breaker reset).
  These change data and need finer roles before they are added.
* Peppol Reporting (TSR/EUSR) views
* Connecting more than one phoss AP instance
* A read-only API token in phoss AP (D15)
* German translation, SQL user store, password policy for cockpit users

## Phase 1 specification

Status: draft of 2026-12-22.
The implementation lives in [phoss-ap-cockpit](https://github.com/phax/phoss-ap-cockpit); the additions to phoss AP are made in [phoss-ap](https://github.com/phax/phoss-ap) for phoss AP 0.16.0.
Decisions D1 to D19 in [[Design Decisions]] are fixed input.

### User stories

#### User Story 1 - Find received documents and their state (Priority: P1)

A member of the service provider's staff logs into the cockpit and gets a list of the documents their phoss AP received, newest first.
There are two lists: "Active" for the documents the AP is still handling (in processing, recently received, failed and not yet closed), and "Archive" for the documents the AP has completed and archived.
In either list they search for a piece of text (e.g. part of an SBDH instance identifier, an AS4 message identifier or a participant identifier), narrow the list down by status and by a reception date range, page through it, and see for each document when it was received, who sent it, to whom, which kind of document it is and in which state it is.

**Why this priority**: This answers the core question "did it arrive, and in which state is it?" without API calls or SQL.
With a couple of thousand transactions, the list is only usable together with the search and the filters.

**Independent Test**: With a phoss AP that has received documents in different states and on different days, a user filters by "forward failed" and by yesterday's date and sees exactly the matching documents with correct counts.

**Acceptance Scenarios**:

1. **Given** a logged-in user with the right to view transactions, **When** they open the inbound list, **Then** they see the received documents newest first, one page at a time, with the total number of documents.
2. **Given** the inbound list, **When** the user selects one or more statuses, **Then** only documents in these statuses are listed and the shown count is the number of matching documents.
3. **Given** the inbound list, **When** the user enters a reception date range, **Then** only documents received within that range (both ends included) are listed.
4. **Given** status and date filters, **When** both are set, **Then** only documents matching both are listed.
5. **Given** the inbound list, **When** the user enters a search text, **Then** only documents are listed whose SBDH instance identifier, AS4 message identifier, sender, receiver or document type contains that text, ignoring upper and lower case; search and filters combine with AND.
6. **Given** a search text containing characters like `%` or `_`, **When** the search runs, **Then** these characters are matched literally.
7. **Given** a document was received and successfully completed last week, **When** the user opens the "Archive" list with last week's date range, **Then** the document is listed.
8. **Given** one of the two lists with filters set, **When** the user switches to the other list, **Then** the same filters are applied there.
9. **Given** the list is shown, **When** new documents arrive in the meantime, **Then** they appear only after the user refreshes the list (no automatic update).
10. **Given** a status value that the cockpit does not know (from a newer phoss AP), **When** the list shows such a document, **Then** the raw status value is shown instead of failing.

---

#### User Story 2 - Inspect one document in detail (Priority: P1)

From the list, the user opens one document and sees all of its details: identifiers, sender, receiver, document and process type, timestamps, size, status, country code of the end user, the signing certificate's name and the message level response information.
They also see every forwarding attempt to the backend with time, result, error code and error details.

**Why this priority**: "What happened to it?" is the second half of the core question; the forwarding attempts explain why a document is stuck or failed.

**Independent Test**: For a document with two failed and one successful forwarding attempt, the detail view shows all its metadata and the three attempts in chronological order with their error details.

**Acceptance Scenarios**:

1. **Given** the inbound list, **When** the user opens a document, **Then** its detail view shows all metadata the AP provides for it and the list of forwarding attempts in chronological order.
2. **Given** a document without forwarding attempts, **When** its detail view is opened, **Then** it states that there are no attempts.
3. **Given** an archived document, **When** the user opens its detail view from the "Archive" list or from a link saved while it was still active, **Then** the details and attempts are shown, marked as archived.
4. **Given** an identifier of a document that does not exist, **When** the detail view is requested, **Then** a clear "not found" message is shown.

---

#### User Story 3 - Download the received payload (Priority: P2)

A user who has the additional right to see document content downloads the received business document from the detail view, to check its content.

**Why this priority**: Needed to clarify content questions, but it exposes business documents (possibly personal data), so it is a separate right and less frequent than the lookups in P1.

**Independent Test**: A user with the payload right downloads the document and gets byte-identical content to what the AP stored; a user without the right does not see the download option and is refused when calling it directly.

**Acceptance Scenarios**:

1. **Given** a user with the payload right, **When** they choose download in the detail view, **Then** they receive the document exactly as stored by the AP.
2. **Given** a user without the payload right, **When** they open the detail view, **Then** no download option is shown, and a direct download request is refused.
3. **Given** the stored document is missing in the AP, **When** the download is requested, **Then** a clear "content not available" message is shown.

---

#### User Story 4 - See the overall state at a glance (Priority: P2)

After login, the user lands on an overview that shows how many inbound documents are currently held by the AP and how many of them are still in processing.

**Why this priority**: A quick health impression; the details come from the list.

**Independent Test**: With a known set of documents in the AP, the overview shows the matching two numbers.

**Acceptance Scenarios**:

1. **Given** a logged-in user with the right to view transactions, **When** they open the overview, **Then** they see the number of documents held by the AP and the number still in processing.
2. **Given** the AP is not reachable, **When** the overview is opened, **Then** an understandable error is shown instead of numbers.

---

#### User Story 5 - Administer users, roles and the AP connection (Priority: P1)

An administrator manages the cockpit's users, user groups and roles, and checks the connection to the phoss AP instance: which AP it is connected to, whether it is reachable, which version it runs and whether that version is compatible with the cockpit.

**Why this priority**: Without users, rights and a working, compatible connection, none of the other stories can be used safely.
Because the cockpit holds one writable phoss AP access, its own rights are the only separation between looking and acting.

**Independent Test**: An administrator creates a user with only the right to view transactions; that user can use stories 1, 2 and 4 but not 3 or the administration. Against an incompatible AP, the connection check reports the incompatibility.

**Acceptance Scenarios**:

1. **Given** the first start of the cockpit, **When** it starts, **Then** a predefined administrator exists as member of the predefined administrators user group, which holds all roles; a change of the initial password is possible but not enforced.
2. **Given** any logged-in user, **When** they open "Change your password", **Then** they can set a new password after entering the current one.
3. **Given** an administrator, **When** they create users and assign them to user groups that hold some of the predefined roles, **Then** these users only get the functions their roles allow.
4. **Given** an administrator, **When** they disable a user, **Then** that user can no longer log in and an existing session of that user ends.
5. **Given** the configured AP is reachable and compatible, **When** the administrator opens the connection page, **Then** it shows the AP address, the AP version, the interface version and "compatible".
6. **Given** the AP is unreachable, rejects the configured access, or offers an incompatible interface version, **When** the cockpit starts or the administrator checks the connection, **Then** the cause is shown clearly, and login and administration keep working while the data pages show an error.
7. **Given** any page of the cockpit, **When** it is displayed or logged, **Then** the secret used to access the AP never appears.

---

### Edge cases

- The AP is reachable at start but becomes unreachable later: every data page shows an error for that request; the next request tries again.
- The AP is upgraded to a newer version with an interface version outside the supported range while the cockpit runs: the next connection check (at least on start and on demand) reports it.
- A filter matches no documents: an empty list with count 0 and a hint that filters are active.
- A date range with the start after the end: the user is told that the range is invalid; nothing is queried.
- A document moves to the archive while the user is paging: it disappears from the "Active" list on the next refresh and appears in the "Archive" list; its detail view still works.
- The AP deletes old archived documents after its configured retention: they disappear from the "Archive" list, and their detail view reports "not found".
- Unknown additional data fields from a newer AP are ignored.
- Very large payloads: the download does not require the whole document to be held in the cockpit's memory at once (assumption, see Assumptions).
- Session expiry during work: the user is sent to the login page and back afterwards.

### Functional requirements

- **FR-001**: The cockpit MUST only read data from phoss AP; no function of this version may change data in phoss AP or trigger processing there.
- **FR-002**: The cockpit MUST connect to exactly one configured phoss AP instance.
- **FR-003**: The cockpit MUST check on start and on administrator request whether the AP's interface version is in the range the cockpit supports, and MUST show the result (reachable, AP version, interface version, compatible or not, cause of failure).
- **FR-004**: If the AP is unreachable, rejects the access or is incompatible, login and administration MUST keep working and data pages MUST show an understandable error instead of data.
- **FR-005**: The cockpit MUST offer two inbound lists: "Active" (the transactions the AP still holds as active: in processing, recently received, failed and not yet closed) and "Archive" (the transactions the AP has moved to its archive). Each shows its transactions newest reception first, one page at a time, with the number of matching documents. The user MUST be able to switch between the two lists.
- **FR-006**: The inbound list MUST show per document: reception date and time, SBDH instance identifier, sender, receiver, document type identifier (raw), and status as a coloured label.
- **FR-007**: Users MUST be able to filter both inbound lists by one or more statuses and by a reception date range, and to search them by a free text that is matched, ignoring case, as part of the SBDH instance identifier, AS4 message identifier, sender, receiver or document type identifier. Search and filters combine with AND. Search and filters set in one list MUST be kept when switching to the other.
- **FR-008**: Paging, sorting, searching, filtering and counting MUST be done by phoss AP; the cockpit MUST NOT load complete lists to filter or count them itself.
- **FR-009**: The inbound list MUST only refresh on user request.
- **FR-010**: The detail view MUST show all metadata that phoss AP provides for one inbound transaction and all of its forwarding attempts (time, result, error code, error details) in chronological order, for active and archived transactions.
- **FR-011**: Transactions MUST be identified by the AP's internal transaction identifier, not by the SBDH instance identifier (which is not unique).
- **FR-012**: Users with the payload right MUST be able to download the received document of a transaction, byte-identical to what the AP stored; users without that right MUST neither see nor be able to use the download.
- **FR-013**: The overview MUST show the number of inbound transactions held as active by the AP and the number of those still in processing.
- **FR-014**: The cockpit MUST have its own users, user groups and roles, managed by administrators. The rights are predefined roles that administrators assign to user groups; users get roles only through their user groups. Administrators cannot define new rights. The predefined roles are: view inbound transactions; view payloads.
- **FR-014a**: Administration (users, user groups, roles, AP connection, audit, sessions, login history, system information) MUST be available exactly to the members of the predefined administrators user group, which always holds all predefined roles.
- **FR-015**: On first start, the cockpit MUST create a predefined administrator user, the predefined roles and the predefined user groups, and make the administrator a member of the administrators user group. A change of the initial password MUST NOT be enforced.
- **FR-015a**: Every logged-in user MUST have a "Change your password" page to change their own password, entering the current password first.
- **FR-015b**: Administrators MUST be able to reset the password of a user and to disable a user; a disabled user MUST NOT be able to log in.
- **FR-015c**: Repeated failed logins MUST be slowed down, and a new login of a user MUST end that user's previous session.
- **FR-016**: The cockpit MUST record an audit trail, visible to administrators, of: changes to users, user groups and roles; logins and login attempts; opening the detail view of a transaction; downloading a payload. Active sessions MUST be visible to administrators.
- **FR-017**: The secret for accessing the AP MUST be configuration only and MUST never be shown in the UI or written to logs.
- **FR-017a**: The administration MUST NOT offer user token management (the cockpit has no token based access). It MUST offer a tool to send a test HTTP request from the cockpit server, to check connectivity during initial setup.
- **FR-018**: Status values MUST be shown with a translatable display text and colour; unknown status values MUST be shown as received.
- **FR-019**: All UI texts MUST be translatable; English is the only language shipped in this version.
- **FR-020**: Unknown additional fields and unknown values from a newer compatible AP MUST NOT break any page.

### Key entities

- **Inbound transaction**: one document received by the AP. Internal identifier, SBDH instance identifier, incoming AS4 message identifier, sender, receiver, document type, process, end user country code, timestamps (AS4 timestamp, received, completed), size, hash, status, signing certificate name, message level response information, active or archived.
- **Forwarding attempt**: one try of the AP to hand a transaction to the backend. Belongs to exactly one inbound transaction; time, result (success or failed), error code, error details.
- **Payload**: the received business document of a transaction, as stored by the AP.
- **AP connection**: the one configured phoss AP instance; address, reachability, AP version, interface version, compatibility.
- **Cockpit user, user group, role**: the cockpit's own access model; predefined roles carry the rights of FR-014, user groups bundle roles, users are members of user groups; the predefined administrators user group holds all roles.

### Success criteria

- **SC-001**: A user finds a specific received document among a couple of thousand, active or archived, by search text, status and date and opens its details in under 1 minute, without API calls or SQL.
- **SC-002**: For any transaction, the detail view shows the same metadata and forwarding attempts as the AP holds (verified on a test set covering every status).
- **SC-003**: List pages, including filtered ones, are shown within 2 seconds for a couple of thousand transactions in the AP.
- **SC-004**: A user without the payload right cannot obtain document content by any means the cockpit offers (verified by test).
- **SC-005**: An incompatible or unreachable AP is reported to the administrator with its cause in 100% of the tested failure cases (unreachable, wrong access secret, too old, too new).
- **SC-006**: phoss AP behaves unchanged whether a cockpit is connected or not.
- **SC-007**: Within three months after the first release, at least one operator from the non-public demand uses the cockpit in operation and gives feedback.
- **SC-008**: The cockpit runs without any database driver or database connection.

### Assumptions

- Users are service provider staff; the cockpit is an internal tool that is not exposed to the Internet.
- The cockpit holds one phoss AP access secret that technically allows writing; the cockpit's own roles are the only separation between looking and acting (D16).
  A read-only access in phoss AP is not part of this version (D15, backlog).
- Predefined roles: "view inbound transactions" and "view payloads"; predefined user groups: administrators (all roles) and viewers ("view inbound transactions" only). Finer roles come with later phases.
- A password policy (minimum length, character classes) is not part of this version; it stays in the backlog.
- "In processing" means the statuses received, verification deferred, forwarding, forward failed, recovering and receive recovering - the same definition as phoss AP's existing in-processing list.
- The reception date range is interpreted in the cockpit server's time zone, whole days, both ends included.
- Default page size is 25, selectable up to 100.
- Payload download is streamed through the cockpit; the browser never talks to phoss AP directly.
- Users log in with login name and password; the cockpit keeps its users locally (D8).
- Out of scope for this version: dedicated filters by sender, receiver and document type (the free text search covers them partially), more sort columns than the reception date, per-status and per-date counters, outbound, MLS, circuit breakers, AP status page, operational actions, several AP instances, Peppol Reporting views, German translation, SQL user store.
- "Archive" means the archive of phoss AP: since phoss AP archives successfully completed transactions shortly after completion (and failed ones after closing or a delay), most documents are found there. The cockpit keeps no copy of its own.
- Dependency: phoss AP 0.16.0 offers the needed read functions (interface version, filtered, searchable paged list of active and of archived transactions, single transaction including archive, forwarding attempts, payload by internal identifier, counters).

## Non-functional requirements

### NFR1: Read-only

* The cockpit does not change any phoss AP data in Phases 1 to 3.
* The cockpit only calls read (`GET`) endpoints of the phoss AP API.
* Write operations are limited to the cockpit's own user store, audit log and settings.

### NFR2: Access to phoss AP

* REST API only, over HTTP(S), authenticated with the phoss AP API token (`X-Token` header).
* No database access, no shared file system access.
  Payload download also goes through the API.
* All needed list, count, search, filter and detail operations are added to the phoss AP API (see [[Required phoss AP API Extensions]]).
  Paging, searching, filtering and counting are done by phoss AP, never by loading full lists into the cockpit.
* Timeouts, proxy and TLS settings of the HTTP client are configurable.

### NFR3: Version compatibility

* The phoss AP API exposes an explicit API version.
* Each cockpit release declares the API version range it supports and checks it at runtime (FR-003).
* The cockpit tolerates additional, unknown fields and unknown status values in API responses, so that a newer phoss AP within the supported range does not break it.

### NFR4: Technology stack

* Java 21
* Jakarta EE 10 Servlet API (`jakarta.servlet`)
* ph-commons 12, ph-oton 10, ph-oton-bootstrap5, ph-oton-icon-fontawesome6
* DataTables in ON_DEMAND mode for all transaction lists
* ph-httpclient and ph-json for the API client
* ph-config for configuration (`application.properties`, `private-application.properties`, environment variables)
* Maven multi module build with `com.helger:parent-pom`
* Delivered as WAR file and as Docker image; standalone Jetty runner for development

### NFR5: Internationalisation

* All UI texts are translatable: enums annotated with `@Translatable` implementing `IHasDisplayText` (or `IHasDisplayTextWithArgs`) and created with `TextHelper`.
* English ships first; German is the natural second language.
* Status values received from phoss AP are mapped to translatable display texts.
  An unknown status value is shown as-is.

### NFR6: Security

* Session based login for browser users; the cockpit's own users are unrelated to the phoss AP API token.
* The phoss AP API token is configuration only, never shown in the UI and never logged.
* Content Security Policy with nonces, as in phoss SMP.
* Secure and SameSite session cookies.

### NFR7: Coding conventions

* The conventions of the `com.helger` projects apply (Hungarian notation, `final` parameters, JSpecify annotations, ph-commons collections, Apache 2.0 licence header).
  Contributors do not need to get every detail right - the maintainer aligns the style during review.
* `findbugs-exclude.xml` is no longer used.

## Out of scope (Phases 1 to 3)

* Modifying transaction data or triggering any processing in phoss AP
* Submitting outbound documents
* Real-time updates (polling, WebSockets)
* Inline document preview or rendering
* A REST API of the cockpit itself
* Direct database access to the phoss AP database

> **Status: historical input document.** This is the original requirements proposal by Carlos
> (@cacerescarlos), posted on 2026-10-19 in [phoss-ap discussion #104](https://github.com/phax/phoss-ap/discussions/104).
> It is kept unchanged for reference. Several decisions in it were revised in the review that followed -
> see [[Specification]] for the current, binding version and [[Design Decisions]] for what changed and why.

## Goal

A read-only management user interface for phoss Access Point, providing visibility into received and sent business documents.

## Background

phoss-ap currently offers REST APIs and direct database access for monitoring, but lacks a browser-based management interface. phoss-smp demonstrates a proven pattern with ph-oton and server-side rendering that works well for similar use cases.

This project proposes a lightweight cockpit UI following the same architectural principles: server-side rendering with ph-oton-bootstrap5, direct Java dependency on phoss-ap-db, and incremental delivery starting with the most common monitoring needs.

## Scope

### Phase 1: Inbound Documents (MVP)

The first release focuses on read-only access to inbound transactions, using the existing query methods available in `phoss-ap-db`:

* **Document list**: paginated view of received documents, ordered by reception date (newest first)
* **Dashboard**: summary counters (total documents, documents in processing)
* **User management**: authentication and authorization using ph-oton-bootstrap5 built-in pages


#### UI Design Approach

The UI is designed with **progressive enhancement**: all elements are present from Phase 1, but features requiring backend API extensions are disabled until Phase 2. This avoids redesign work and demonstrates the complete vision upfront.

[[images/MockUI-Cockpit-v0.1.png|alt=UI Mockup]]

**Phase 1 (functional now):**
- Dashboard cards: Active documents (842), In processing (6)
- Document list table with pagination
- Sorting by reception date only
- Manual refresh button
- User management and authentication

**Phase 2 (enabled when API support is added):**
- Additional dashboard cards: Received today, Last 7 days (shown grayed out in mockup)
- Search box (currently disabled)
- Advanced filtering (status, date range, sender, receiver, document type)
- Sorting by all columns (currently only "Received" is sortable)
- Document detail view (via Transaction ID links or view action)

**Visual indicators in mockup:**
- Phase 2 dashboard cards show "—" with "(Phase 2)" label
- Search box is disabled
- "Advanced filtering available in Phase 2" message
- Sort indicators on non-Received columns are grayed out
- Outbound documents menu item is disabled with "(Phase 3)" label

This approach demonstrates the complete vision while remaining honest about current capabilities. When phoss-ap-db adds filtering and search methods, the UI simply enables the existing elements without redesign.
### Phase 2: Extended Inbound (later)

Once the foundation is in place and additional query capabilities are available in phoss-ap-db:

* **Dashboard enhancements**: counts per status, per date range
* **List filters**: status, date range, sender, receiver, document type
* **Document detail view**: full metadata, status history, forwarding attempts
* **Archived transactions**: read-only access to the archive tables

### Phase 3: Outbound and MLS (later)

* Outbound transaction monitoring
* Message Level Signatures (MLS) overview

## Functional Requirements (Phase 1)

### FR1: Inbound Document List

* Display received documents in a DataTables ON_DEMAND table
* Query using `IInboundTransactionManager.getAllTransactions(offset, limit)`
* Default sort order: `received_dt DESC` (matches the manager's behavior)
* Columns (minimum viable set):
  * Document identifier (derived from `document_path` or `sbdh_instance_id`)
  * Document size (`document_size`)
  * Reception date (`received_dt`)
  * Status (`status`)
* Row action: view details (Phase 2) or download document (if file access is available)

### FR2: Dashboard

* Display total count of active inbound documents (`getTransactionCount()`)
* Display count of documents currently in processing (`getAllInProcessing().size()`)
* Visual card-based layout (Bootstrap cards)

### FR3: User Management

* Login page with username and password
* User, group and role management using `BootstrapPagesMenuConfigurator.addAllItems()`
* Pages: Users, User Groups, Roles, Change Password, Login History, Active Sessions
* The cockpit maintains its own user store, separate from the phoss-ap database

### FR4: Audit and Monitoring

* Audit log of user actions (using ph-oton's built-in audit framework)
* Session management
* Login attempt tracking

## Non-Functional Requirements

### NFR1: Read-Only Access

* The cockpit does not modify phoss-ap data (transactions, forwarding attempts, status)
* Write operations are limited to the cockpit's own user store and audit log

### NFR2: Database Connection

* The cockpit connects to an already migrated phoss-ap database
* Flyway migrations are disabled (`phossap.flyway.enabled=false`)
* Rationale: migrations remain the responsibility of the phoss-ap process

### NFR3: Technology Stack

* Java 21 (matches phoss-ap and phoss-ap-db requirements)
* Jakarta EE 10 (`jakarta.servlet`, not `javax.servlet`)
* ph-oton and ph-oton-bootstrap5 for UI rendering (server-side, no JavaScript framework)
* DataTables for interactive tables, in ON_DEMAND mode
* Maven multi-module structure

### NFR4: Database Compatibility

* Support the same databases as phoss-ap: PostgreSQL, MySQL, DB2
* H2 support limited to server mode or file-based (not in-memory, as it cannot be shared between processes)

### NFR5: Version Compatibility

* The cockpit UI version must match the phoss-ap-db schema version
* Compatibility is enforced at startup (approach to be defined after phax's metadata table design is available)
* Provisional approach: compare the last applied Flyway migration with the expected version from the cockpit's dependency

### NFR6: Coding Conventions

**Core style rules:**
* Hungarian notation with type-based prefixes (see below)
* Member fields prefixed with `m_` (e.g., `m_aList`, `m_sTxId`)
* Static fields prefixed with `s_` (e.g., `s_aCache`), except constants (all caps)
* Private methods prefixed with `_` (e.g., `_initManager`, `_createRow`)
* Space before opening parenthesis and angle bracket: `method ()`, `new ArrayList<> ()`
* `final` on parameters and local variables where possible
* No `serialVersionUID` (handled automatically by Java runtime)

**Hungarian notation prefixes:**
* `a` - objects (aList, aTransaction, aManager, aNodeList)
* `b` - boolean (bEnabled, bIsValid, bShow)
* `c` - char (cFirst, cDelimiter)
* `d` - double (dAmount, dPrice)
* `e` - enum (eStatus, eType, eColor)
* `f` - float (fSum, fRatio)
* `n` - byte/int/long/short (nIndex, nCount, nSize, nOffset)
* `s` - String (sName, sText, sPath, sTransactionId)

**Imports and dependencies:**
* Use ph-commons 12 layout: `org.jspecify.annotations`, `com.helger.annotation.*`, `com.helger.collection.commons.*`, `com.helger.base.*`
* Never use old `com.helger.commons.*` imports (pre-ph-commons 12)
* Use `ICommonsList`, `ICommonsSet`, `ICommonsMap` as return types (not as parameters)
* Parameters should use narrow types: `Collection`, `List`, `Set`, `Map`

**Annotations:**
* JSpecify: `@NonNull`, `@Nullable` on all non-primitive parameters and return values
* ph-commons: `@Nonempty` for strings/collections that cannot be empty
* `@ReturnsMutableCopy` for methods returning defensive copies of collections/arrays
* `@ReturnsMutableObject` when returning internal mutable state directly (with justification)
* `@ReturnsImmutableObject` for `Collections.unmodifiableXxx()` wrappers
* Domain model classes: `@Immutable`, `@ThreadSafe`, or `@NotThreadSafe`

**Logging:**
* All logging via SLF4J
* Logger declaration: `private static final Logger LOGGER = LoggerFactory.getLogger (ClassName.class);`
* Log messages concatenated with `+`, never use `{}` placeholders:
  ```java
  LOGGER.info ("Processing transaction '" + sTransactionId + "' for user '" + sUserId + "'");
  ```

**Documentation:**
* Apache 2.0 license header on all source files (run `mvn license:format`)
* Javadoc on all public classes, methods, and fields
* `@since` tag with version number on all public API:
  ```java
  /**
   * Get all active transactions.
   *
   * @param nOffset the start index (0-based)
   * @param nLimit the maximum number of results
   * @return list of transactions, never <code>null</code>
   * @since 1.0.0
   */
  ```
* API changes documented in README "News and Noteworthy" section

**Threading (if needed):**
* Use `com.helger.commons.concurrent.SimpleReadWriteLock` for read/write synchronization
* Never use `ReentrantReadWriteLock` directly (prefer `SimpleReadWriteLock` for lambda support)

**Project files:**
* Eclipse project files included (.project, .classpath, .settings/)
* FindBugs exclusions in `findbugs-exclude.xml` at project root

## Architecture

### Module Structure

Following the phoss-smp pattern:

```
phoss-ap-cockpit-parent-pom
├── phoss-ap-cockpit-backend   # read-only access layer, configuration
└── phoss-ap-cockpit-webapp    # UI, servlets, menu, login → WAR
```

* The `backend` module wraps `phoss-ap-db` read operations and provides cockpit-specific configuration
* The `webapp` module contains ph-oton pages, menu structure, login manager, servlets and the webapp listener
* Deployment: WAR file for Tomcat/Jetty, or standalone execution via Jetty (to be decided)

### Dependencies

**Parent POM:**
```xml
<parent>
  <groupId>com.helger</groupId>
  <artifactId>parent-pom</artifactId>
  <version>3.1.0</version>
</parent>
```

**Direct dependencies (minimum versions):**
* `com.helger.phoss:phoss-ap-db:0.13.1` (direct Java dependency)
* `com.helger.photon:ph-oton-bootstrap5-stub:1.0.0`
* `com.helger.photon:ph-oton-bootstrap5-pages:1.0.0`
* `com.helger.photon:ph-oton-icon-fontawesome6:1.0.1`
* `com.helger.photon:ph-oton-jetty:10.7.0` (if standalone execution)
* `com.helger.commons:ph-commons:12.5.1` (transitively via ph-oton)

**Runtime database drivers:**
* PostgreSQL JDBC driver
* MySQL Connector/J
* DB2 JDBC driver
* H2 database (for testing only, server mode)

### Data Access Pattern

Following the phoss-ap-webapp REST controller pattern:

* Each page or AJAX handler calls `APJdbcMetaManager.getInboundTransactionMgr()` directly
* No intermediate service layer or caching in Phase 1
* Domain objects (`IInboundTransaction`, `IInboundForwardingAttempt`) used directly in the UI layer
* Conversion to display format (date formatting, status labels) done in the page code

### Document Storage Access (if download feature is implemented)

* phoss-ap stores documents using configurable backends: `storage.mode` (filesystem, s3, or spi)
* The cockpit can read `document_path` from `IInboundTransaction` and access the configured storage
* Storage path is configured via `storage.inbound.path` (default: `${user.home}/phoss-ap/inbound`)
* Download feature (if implemented) must respect the same storage backend configuration as phoss-ap
* Security: validate that resolved paths stay within the configured storage root

### UI Structure

* **Public area**: login page
* **Secure area** (requires authentication):
  * Dashboard (landing page)
  * Inbound Documents (list)
  * Administration (users, groups, roles, audit, sessions)

Menu structure using `IMenuTree`:
* `MenuSecure.init(IMenuTree)` creates menu items with `createRootItem(new PageDashboard(...))` and `createItem(parent, page)`
* Administrative pages added via `BootstrapPagesMenuConfigurator.addAllItems(menuTree, parent, filter, locale)`

### Security

* Login managed by a class extending `BootstrapLoginManager`
* User store: file-based (XML), similar to phoss-smp's user management
* Roles: `ROLE_ADMIN` (full access), additional roles as needed
* Session-based authentication (no token-based auth in Phase 1)

## Open Design Decisions

The following points require alignment with phax before proceeding to detailed design (note: document file access is configurable via phoss-ap storage properties and does not require a decision):

### 1. Query Enhancements for Phase 2

* The current `IInboundTransactionManager` provides only `getAllTransactions(offset, limit)` and `getTransactionCount()`
* Phase 2 requires filtering (by status, date, sender, receiver, document type) and counts per status/date range
* Should these be added to phoss-ap-db, or should the cockpit implement them via custom SQL?
* Preference: extend the manager interface to avoid tight coupling to SQL internals

### 2. Version Compatibility Mechanism

* A metadata table is under investigation for version enforcement
* Until that design is finalized, the cockpit can use a provisional approach: read the last applied Flyway migration from `flyway_schema_history` and compare it with the expected version
* Is reading the Flyway table directly acceptable, or must all database access go through phoss-ap-db?

### 3. phoss-ap-db Release Cadence

* The latest release is `phoss-ap-db:0.13.1` (published with phoss-ap v0.13.1)
* Will `phoss-ap-db` continue to be released independently or synchronized with phoss-ap releases?
* Should the cockpit depend on released versions only, or is it acceptable to depend on SNAPSHOT versions between phoss-ap releases?

### 4. User Store Location

* The proposal suggests a separate user store for the cockpit (file-based XML, as in phoss-smp)
* This keeps the phoss-ap database strictly read-only from the cockpit's perspective
* Is this the preferred approach, or should cockpit users be stored in the phoss-ap database?


## Build and Development

### Prerequisites

* Java 21 (JDK 21+)
* Maven 3.9+
* Eclipse IDE (optional, project files included)

### Build Commands

```bash
# Clean build with tests
mvn clean install

# Apply license headers
mvn license:format

# Run tests only
mvn test

# Skip tests
mvn clean install -DskipTests
```

### Project Files

* Eclipse project files (.project, .classpath, .settings/) included
* FindBugs configuration (findbugs-exclude.xml) in root directory
* License template (src/etc/license-template.txt) for Apache 2.0 headers

### Configuration

* Main config: `src/main/resources/phoss-ap-cockpit.properties`
* Local overrides: `private-application.properties` (gitignored, for development)
* External config via system property: `-Dconfig.file=/path/to/config.properties`

## Testing Strategy

* Unit tests for backend wrappers and utility classes
* Integration tests against an embedded H2 database (server mode) with Flyway migrations applied
* Manual UI testing with PostgreSQL during development
* No automated UI tests in Phase 1 (ph-oton pages are pre-tested)

## Documentation

### Wiki Pages

Following phoss-smp structure:
* **Home** - project overview, quick start
* **Features** - capabilities by phase (MVP, Phase 2, Phase 3)
* **Configuration** - properties reference, database setup, user management
* **Running** - deployment guide (WAR deployment, standalone Jetty)
* **Source** - build instructions, project structure, contributing guidelines

### README.md

* Project description and goals
* Quick start guide (build, configure, run)
* Compatibility matrix:

| Cockpit Version | phoss-ap Version | phoss-ap-db Version | Java | Status  |
|-----------------|------------------|---------------------|------|---------|
| 1.0.0           | 0.13.1+          | 0.13.1+             | 21+  | Planned |

* **News and Noteworthy** section (updated per release):
  ```markdown
  ## News and Noteworthy
  
  ### v1.0.0 - 2026-xx-xx
  - Initial release
  - Inbound document list with DataTables ON_DEMAND
  - Dashboard with summary counters
  - User management with ph-oton-bootstrap5-pages
  - Read-only access to phoss-ap database
  ```

### Code Documentation

* Javadoc with `@since` tags on all public API
* Package-info.java for each package with overview
* Inline comments for complex logic (Hungarian variables are self-documenting)
* API changes documented in README News and Noteworthy

## Success Criteria

* A user can log in, see the list of received documents, and view summary counts
* The cockpit works with PostgreSQL, MySQL and DB2 without code changes (only configuration)
* The cockpit does not interfere with the running phoss-ap instance (read-only, no migration attempts)
* Code follows phax's conventions and passes `mvn license:format`

## Out of Scope (Phase 1)

* Modifying transaction status or data
* Triggering retries or forwarding
* Real-time updates (polling or websockets)
* Document content preview or inline rendering
* Two-factor authentication (TOTP)
* REST API for the cockpit itself
* Multi-language support (English only in Phase 1)

---

**Next Steps**

1. Review and refine these requirements with phax
2. Resolve the five open design decisions
3. Create the parent POM and module structure
4. Implement Phase 1 incrementally: backend → login → dashboard → document list

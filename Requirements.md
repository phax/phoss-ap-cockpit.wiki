This page holds the current, binding requirements for phoss-ap-cockpit.
It is based on the [[original proposal|Requirements Proposal v0.1]] by @cacerescarlos and incorporates the review feedback
given in [phoss-ap discussion #104](https://github.com/phax/phoss-ap/discussions/104).
The reasoning behind each change is recorded in [[Design Decisions]].

## Goal

A management user interface for phoss AP that gives operators visibility into received (inbound) and sent (outbound)
business documents, without querying the REST API by hand or looking into the database.

The cockpit is read-only in its first phases.

## Guiding principles

* **Separate project** - phoss-ap-cockpit lives in its own repository with its own release cycle.
  It is not a module of phoss-ap.
* **API only** - the cockpit talks to phoss AP exclusively via the phoss AP REST API.
  It has no database access to the phoss AP database, no dependency on `phoss-ap-db` and needs no JDBC driver at runtime.
* **Versioned contract** - the coupling between a cockpit version and a phoss AP version is expressed through an
  explicit API version that the cockpit checks, not through the database schema.
* **Server side rendering** - the UI is rendered on the server with ph-oton and ph-oton-bootstrap5, like phoss SMP and
  the Peppol Directory. No JavaScript framework.
* **Translatable from day one** - every UI text is defined in a translatable way, even though only English ships first.
* **Incremental delivery** - the UI shows only features that actually work. A feature appears once the phoss AP
  API supports it.

## Scope

### Phase 1: Foundation and inbound overview (MVP)

* Login, user, user group and role management (ph-oton built-in pages)
* Connection to exactly one phoss AP instance, including a compatibility check of the API version
* Dashboard with summary counters for inbound transactions
* Paginated list of inbound transactions
* Detail view of one inbound transaction including its forwarding attempts
* Download of the inbound payload

### Phase 2: Extended inbound

* Filtering of the inbound list by status, date range, sender, receiver and document type
* Free text search (e.g. by SBDH instance ID or AS4 message ID)
* Sorting by additional columns
* Dashboard counters per status and per date range (received today, last 7 days)
* Browsing archived inbound transactions
* Overview of transactions that are in processing, missing a C4 country code or missing an MLS

### Phase 3: Outbound and MLS

* Outbound transaction list, detail view and sending attempts
* MLS overview and the MLS SLA reports (`mls1`, `mls2`)
* Circuit breaker overview
* AP status page (the information of `/management/status`)

### Later (explicitly not planned yet)

* Operational actions (replay, re-verify, close, circuit breaker reset). These change data and need a separate
  authorisation concept before they are added.
* Peppol Reporting (TSR/EUSR) views
* Connecting more than one phoss AP instance

## Functional requirements (Phase 1)

### FR1: Inbound transaction list

* Displayed as a DataTables table in **ON_DEMAND** mode: only the requested page is fetched from phoss AP.
  No transaction data is kept in the HTTP session.
* Default sort order: reception date, newest first.
* Columns:
  * Reception date and time
  * SBDH instance ID (link to the detail view)
  * Sender participant ID
  * Receiver participant ID
  * Document type (the raw identifier; a human readable name is a later enhancement)
  * Status (with a coloured badge)
* Row action: view details
* Total count shown by the table ("Showing 1 to 25 of N entries")
* Manual refresh, no automatic polling

### FR2: Dashboard

* Number of active inbound transactions
* Number of inbound transactions currently in processing
* Visual layout with Bootstrap cards
* Only counters that phoss AP can deliver are shown (see "Incremental delivery" above)

### FR3: Inbound transaction detail

* All metadata that the API returns for one inbound transaction
* The list of forwarding attempts (time, status, error code, error details)
* Download of the received payload
* Works for active and archived transactions

### FR4: User management

* Login page with login name and password
* Users, user groups, roles, change password, login history, active sessions, using
  `BootstrapPagesMenuConfigurator`
* Predefined administrator user and user group, created on first start
* The user store is local to the cockpit and file based (XML, ph-oton default). It can later be switched to
  SQL via `ph-oton-jdbc` once the data structures are stable.

### FR5: Audit and monitoring

* Audit log of user actions (ph-oton audit framework)
* Session management and login attempt tracking (ph-oton built-in)

### FR6: Connection and compatibility check

* The cockpit is configured with the base URL of one phoss AP instance and the API token to use.
* On start and on demand (admin page) the cockpit queries the phoss AP API version and compares it with the range it
  supports.
* If phoss AP is unreachable or incompatible, the cockpit stays usable for login and administration, and shows a
  clear error message instead of the data pages.

## Non-functional requirements

### NFR1: Read-only

* The cockpit does not change any phoss AP data in Phases 1 to 3.
* The cockpit only calls read (`GET`) endpoints of the phoss AP API.
* Write operations are limited to the cockpit's own user store, audit log and settings.

### NFR2: Access to phoss AP

* REST API only, over HTTP(S), authenticated with the phoss AP API token (`X-Token` header).
* No database access, no shared file system access. Payload download also goes through the API.
* All needed list, count, filter and detail operations are added to the phoss AP API (see
  [[Required phoss AP API Extensions]]). Paging, filtering and counting are done by phoss AP, never by loading full
  lists into the cockpit.
* Timeouts, proxy and TLS settings of the HTTP client are configurable.

### NFR3: Version compatibility

* The phoss AP API exposes an explicit API version.
* Each cockpit release declares the API version range it supports and checks it at runtime (FR6).
* The cockpit tolerates additional, unknown fields and unknown status values in API responses, so that a newer
  phoss AP within the supported range does not break it.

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

* All UI texts are translatable: enums annotated with `@Translatable` implementing `IHasDisplayText` (or
  `IHasDisplayTextWithArgs`) and created with `TextHelper`.
* English ships first; German is the natural second language.
* Status values received from phoss AP are mapped to translatable display texts. An unknown status value is shown
  as-is.

### NFR6: Security

* Session based login for browser users; the cockpit's own users are unrelated to the phoss AP API token.
* The phoss AP API token is configuration only, never shown in the UI and never logged.
* Content Security Policy with nonces, as in phoss SMP.
* Secure and SameSite session cookies.

### NFR7: Coding conventions

* The conventions of the `com.helger` projects apply (Hungarian notation, `final` parameters, JSpecify annotations,
  ph-commons collections, Apache 2.0 licence header). Contributors do not need to get every detail right - the
  maintainer aligns the style during review.
* `findbugs-exclude.xml` is no longer used.

## Out of scope (Phases 1 to 3)

* Modifying transaction data or triggering any processing in phoss AP
* Submitting outbound documents
* Real-time updates (polling, WebSockets)
* Inline document preview or rendering
* A REST API of the cockpit itself
* Direct database access to the phoss AP database

## Success criteria

* A user can log in, see the dashboard and the inbound transaction list, open one transaction including its
  forwarding attempts and download its payload.
* The cockpit runs without any database driver or database connection.
* An incompatible phoss AP version is detected and reported clearly.
* phoss AP runs unchanged whether a cockpit is connected or not.

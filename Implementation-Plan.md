This page describes how phoss-ap-cockpit is built: the project structure, the main technical building blocks and
the order of the work. It implements the [[Requirements]] and follows the [[Design Decisions]].

## Project structure

| Item | Value |
|------|-------|
| Maven parent | `com.helger:parent-pom:3.2.0` |
| Group ID | `com.helger.phoss.ap` |
| Parent artifact | `phoss-ap-cockpit-parent-pom` |
| First version | `0.1.0-SNAPSHOT` |
| Java | 21 (`java.version` overridden in the parent POM, as in phoss AP) |
| Base package | `com.helger.phoss.ap.cockpit` |

```
phoss-ap-cockpit-parent-pom
+-- phoss-ap-cockpit-client    (jar) - phoss AP API client: HTTP calls, JSON parsing, read-only DTOs
+-- phoss-ap-cockpit-webapp    (war) - ph-oton UI: listener, servlets, menu, pages, login, layout
```

* `phoss-ap-cockpit-client` has no ph-oton dependency. It can be tested on its own and reused by other tools.
* `phoss-ap-cockpit-webapp` depends on the client and on ph-oton. A `RunInJettyCockpit` class in its test sources
  starts the UI locally (`ph-oton-jetty`, test scope).
* A Docker image (Tomcat based, like phoss SMP) is added with the first release.

Library versions (aligned with phoss AP and phoss SMP at the time of writing):

| BOM | Version |
|-----|---------|
| `com.helger.commons:ph-commons-bom` | 12.9.0 |
| `com.helger.web:ph-web-bom` (ph-httpclient) | 11.5.2 |
| `com.helger.photon:ph-oton-bom` | 10.9.0 |
| `com.helger.photon:ph-oton-bootstrap5-bom` | 1.0.4 |
| `com.helger.photon.icon:ph-oton-icon-bom` | 1.0.2 |

## Building blocks

### Webapp bootstrap

Modelled on phoss SMP (`SMPWebAppListener`, `SecureApplicationServlet`, `SecureLoginFilter`):

* `CockpitWebAppListener extends WebAppListenerBootstrap` - configuration driven data path, debug and production
  flags; registers locales, menu, AJAX functions, security, UI settings (DataTables defaults) and the API client.
* `web.xml` with `SecureLoginFilter` and `SecureApplicationServlet` on `/secure/*`, `PublicApplicationServlet` on
  `/public/*`, a root servlet redirecting to `/secure`, a logout servlet and the ping servlet.
* Content Security Policy with nonces, secure and SameSite session cookies.

### Security and users

* `CockpitLoginManager extends BootstrapLoginManager`.
* Predefined administrator user, user group and role, created on first start (like `SMPSecurity`).
* XML user store below the data path (ph-oton default). Switch to `ph-oton-jdbc` later (D8).
* Administration menu built with `BootstrapPagesMenuConfigurator`, restricted to administrators.

### phoss AP client

* `PhossAPClient` holds an `HttpClientManager` configured from `HttpClientSettingsConfig` with the prefix
  `phossap.api.http.` (timeouts, proxy, TLS), and sends the `X-Token` header on every call.
* Responses are parsed with ph-json into the client's own DTOs. Unknown fields are ignored; enum values are kept
  as strings and mapped to known enums where possible (D12).
* Errors (connection failure, 401, 404, 5xx, unexpected JSON) are turned into a small set of result states that
  the UI can show, instead of exceptions reaching the page.
* A global web singleton in the webapp owns the client and closes it on shutdown. It also caches the result of the
  API version check (FR6).

### Pages

| Menu item | Page | Phase |
|-----------|------|-------|
| Dashboard | Counter cards from `/api/ops/inbound/statistics` | 1 |
| Inbound transactions | DataTables ON_DEMAND list; `IDataTablesOnDemandDataProvider` calling the paged endpoint | 1 |
| (no menu item) | Inbound transaction detail with forwarding attempts and payload download | 1 |
| Administration - phoss AP connection | Configured URL, reachability, build version, API version, compatibility result | 1 |
| Administration - users, groups, roles, audit, sessions, system info | ph-oton built-in pages | 1 |
| Outbound transactions, MLS, circuit breakers, AP status | | 3 |

The payload download is served by the cockpit as a stream from the phoss AP API, so the browser never needs the
API token.

### Texts

* One `@Translatable` text enum per area (`ECockpitText`, page specific nested `EText` enums), implementing
  `IHasDisplayText` / `IHasDisplayTextWithArgs`, texts created with `TextHelper.create_DE_EN`.
* Status display enums (`EInboundStatusText` etc.) map the phoss AP status IDs to display texts and badge colours.
* English is registered as the only locale at first; German texts are filled in as they are written, so that
  enabling German later is a configuration change.

### Configuration

Loaded with ph-config (`application.properties`, `private-application.properties`, system properties, environment
variables). Initial set of properties:

| Property | Default | Meaning |
|----------|---------|---------|
| `phossap.api.url` | `http://localhost:8080` | Base URL of the phoss AP instance |
| `phossap.api.token` | - | API token for phoss AP (required) |
| `phossap.api.http.*` | ph-httpclient defaults | HTTP client settings (timeouts, proxy, TLS) |
| `global.debug`, `global.production` | `false` | ph-oton debug and production mode |
| `webapp.datapath` | `generated` | Directory for the user store, audit log and other runtime data |
| `webapp.checkfileaccess` | `false` | Check file access of the data path on start |
| `webapp.session.cookie.secure`, `webapp.session.cookie.samesite` | `auto`, `Strict` | Session cookie settings |
| `csp.enabled` | `true` | Content Security Policy |

The property names are final once they are documented on a "Configuration" wiki page with the first release.

## Work packages

The work packages are ordered by dependency. WP2 is done in the phoss-ap repository; WP1 and WP2 can run in
parallel.

### WP0: Requirements and design (this page)

* Original proposal imported, requirements revised, decisions recorded
* Decisions D10 to D14 confirmed, D15 in the backlog

### WP1: Project skeleton (cockpit) - done

* Parent POM, both modules, licence headers, `.gitignore`, GitHub Actions build
* README with "News and noteworthy", `CLAUDE.md`
* Webapp listener, servlets, login, predefined admin, layout (navbar, side menu, footer with version), menu with
  an empty dashboard and the administration pages
* Text enum infrastructure, configuration loading
* Jetty runner for development
* Result: one can start the cockpit locally, log in and manage users. No phoss AP needed.
* Status (2026-12-07): done. The dev server runs on http://localhost:8180/ (`RunInJettyCockpit`), so that it does
  not clash with a local phoss AP on port 8080. There is only a secure area, no public area. To keep the API token
  out of the UI, `application.properties` is not shown as a configuration file and the admin pages for
  environment variables and system properties are removed. CI builds with Java 21 and 25.

### WP2: phoss AP API extensions, Phase 1 (phoss-ap)

* E1 to E6 as sketched in [[phoss AP API Sketch Phase 1]], with manager methods, DTO extension and the
  `received_dt` index migration for all four databases
* Unit tests for the new manager methods, controller tests
* phoss AP wiki: API Specification, News and noteworthy
* Target version: phoss AP 0.16.0 (not 0.15.2)
* Result: a phoss AP SNAPSHOT that offers API version 1.0

### WP3: API client (cockpit)

* `PhossAPClient` with calls for E1 to E6, DTOs and enum mapping
* Unit tests against recorded JSON responses; a manual integration test against a locally running phoss AP
* Result: the client module can read everything Phase 1 needs

### WP4: Phase 1 UI (cockpit)

* phoss AP connection page and compatibility check
* Dashboard, inbound list (ON_DEMAND), inbound detail with forwarding attempts, payload download
* Error display when phoss AP is not reachable or not compatible
* Security per [[spec]] User Story 5: the predefined role "view payloads" in `CockpitSecurity`, assigned to the administrators user group; the "Change your password" page in the menu; the user token management page removed from the menu (`removeItemWithID`)
* Audit entries (`AuditHelper`) for opening a transaction's detail view and for downloading a payload
* Note: `PhotonSecurityManager` registers `UserModificationLogoutCallback` by default, so a user is logged out after changing their own password and when disabled or deleted - this is intended
* Result: the Phase 1 success criteria in [[Requirements]] are met

### WP5: First release 0.1.0

* Docker image, wiki pages "Running" and "Configuration", compatibility matrix
  (cockpit version - required phoss AP API version - first phoss AP version offering it)
* Requires a released phoss AP version containing WP2 (D7)

### Later

* WP6: phoss AP API extensions Phase 2 (filter, sort, search, statistics, archive) and the matching UI
* WP7: Outbound and MLS (Phase 3), in the same split: API first, then UI
* Backlog: read-only API token in phoss AP (D15)
* German translation, user store in SQL
* Password policy for cockpit users (password constraints)

## Test environment

* phoss AP is run locally from its own build against the PostgreSQL database (`phoss-ap` database, user
  `peppol`), with the Spring profile `private` for a usable test key store.
* phoss AP reads `phase4.api.requiredtoken` and similar keys through ph-config: set them as system property
  (`-D...`) or environment variable (`PHASE4_API_REQUIREDTOKEN`). Spring command line arguments
  (`--phase4.api.requiredtoken=...`) are not picked up for these keys (observed 2026-12-07 with
  0.15.0-SNAPSHOT).
* A local phoss AP database is empty. Test data for the list and detail pages has to be produced, e.g. by sending
  documents to the local phoss AP as described in phoss AP's "Testing Without Peppol Network" page. How exactly is
  part of WP3.

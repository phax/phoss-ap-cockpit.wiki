Welcome to the phoss-ap-cockpit wiki!

phoss-ap-cockpit is a server side rendered management UI for [phoss AP](https://github.com/phax/phoss-ap).
It shows the inbound and outbound transactions of one phoss AP instance and talks to it exclusively via the
phoss AP REST API. It is a separate project with its own release cycle.

**Status:** requirements and planning - no release yet.
The idea was started in [phoss-ap discussion #104](https://github.com/phax/phoss-ap/discussions/104).

## Table of Contents

* [Requirements](Requirements) - the current, binding requirements
* [Design Decisions](Design-Decisions) - what was decided, and why
* [Required phoss AP API Extensions](Required-phoss-AP-API-Extensions) - what phoss AP has to offer for the cockpit
  * [phoss AP API Sketch Phase 1](phoss-AP-API-Sketch-Phase-1) - class and endpoint level sketch of the Phase 1 API changes
* [Implementation Plan](Implementation-Plan) - project structure and work packages
* Specifications
  * [[001 Read-only inbound cockpit|spec]] - first version: active and archived inbound lists with filters, detail view, payload download, roles (`specs/001-inbound-cockpit/spec.md`)
* [Requirements Proposal v0.1](Requirements-Proposal-v0.1) - the original proposal, kept for reference

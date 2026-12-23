Welcome to the phoss-ap-cockpit wiki!

phoss-ap-cockpit is a server side rendered management UI for [phoss AP](https://github.com/phax/phoss-ap).
It shows the inbound and outbound transactions of one phoss AP instance and talks to it exclusively via the
phoss AP REST API. It is a separate project with its own release cycle.

**Status:** requirements and planning - no release yet.
The idea was started in [phoss-ap discussion #104](https://github.com/phax/phoss-ap/discussions/104).

## Table of Contents

The documentation is split into three parts:
what the cockpit does and why (here), how it is built (in the code repository), and how to use it (here, from the first release on).

* Specification
  * [[Specification]] - the binding specification: goal, phases, the detailed Phase 1 specification, non-functional requirements
  * [[Design Decisions]] - what was decided, and why
  * [[Required phoss AP API Extensions]] - what phoss AP has to offer for the cockpit
    * [[phoss AP API Sketch Phase 1]] - class and endpoint level sketch of the Phase 1 API changes
* Plan
  * [Implementation plan](https://github.com/phax/phoss-ap-cockpit/blob/main/docs/plan.md) - project structure and work packages, in the code repository
* User documentation
  * Follows with the first release (installation, configuration, users and roles, working with the inbound lists)
* History
  * [[Requirements Proposal v0.1]] - the original proposal, kept for reference

# Specification Quality Checklist: Read-only inbound cockpit (first version)

**Purpose**: Validate specification completeness and quality before proceeding to planning
**Created**: 2026-12-22
**Feature**: [spec.md](../spec.md)

## Content Quality

- [x] No implementation details (languages, frameworks, APIs)
- [x] Focused on user value and business needs
- [x] Written for non-technical stakeholders
- [x] All mandatory sections completed

## Requirement Completeness

- [x] No [NEEDS CLARIFICATION] markers remain
- [x] Requirements are testable and unambiguous
- [x] Success criteria are measurable
- [x] Success criteria are technology-agnostic (no implementation details)
- [x] All acceptance scenarios are defined
- [x] Edge cases are identified
- [x] Scope is clearly bounded
- [x] Dependencies and assumptions identified

## Feature Readiness

- [x] All functional requirements have clear acceptance criteria
- [x] User scenarios cover primary flows
- [x] Feature meets measurable outcomes defined in Success Criteria
- [x] No implementation details leak into specification

## Notes

- Iteration 1: removed a framework reference from the Assumptions ("ph-oton default").
  Peppol domain terms (SBDH instance identifier, AS4 message identifier) are kept, because they are the vocabulary of the users.
- Iteration 2 (2026-12-22): FR-005 resolved with option C - two lists, "Active" and "Archive", both with status and date range filters.
  Reason: phoss AP archives successfully completed inbound transactions shortly after completion, so without the archive list the first version could not answer "did document X arrive last week".
  This moves archive browsing from Phase 2 into this version; the wiki pages `Requirements.md`, `Required-phoss-AP-API-Extensions.md` and `phoss-AP-API-Sketch-Phase-1.md` must be updated accordingly.
- Iteration 3 (2026-12-22): User Story 5 aligned with ph-oton-security - rights are predefined roles (FR-014), administration through the predefined administrators user group with all roles (FR-014a), "Change your password" page without forced change (FR-015a), reset/disable users and login throttling (FR-015b, FR-015c), audit of detail views and payload downloads (FR-016), no user token management but an HTTP test tool (FR-017a). Password policy moved to the backlog.
- All items pass.
- Items marked incomplete require spec updates before `/speckit-clarify` or `/speckit-plan`.

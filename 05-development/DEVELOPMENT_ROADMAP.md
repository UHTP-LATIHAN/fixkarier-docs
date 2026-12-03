# Development Roadmap

**Version:** 0.3 (R1 contract candidate)<br>
**Status:** Proposed sequencing; R1 contract candidate prepared, joint sign-off pending<br>
**Owner:** Aprizal (Team Leader / Technical Lead)<br>
**Purpose:** Order review and delivery gates without implying implementation has started.<br>
**Requirements:** PRD/SRS requirement set.<br>
**Related:** [Decision log](DECISION_LOG.md), [Development guidelines](DEVELOPMENT_GUIDELINES.md), [QA plan](../06-quality/QA_TEST_PLAN.md).

## Milestones

| Stage | Deliverable and gate | Owner(s) | Status |
|---|---|---|---|
| R0A | Initial shared source inventory, decisions, product/technical/UI/QA documentation and draft API | Aprizal; review by full team | `R0A_SHARED_DOCUMENTATION_READY_FOR_TEAM_REVIEW` (previous milestone) |
| R0A.1 | Final documentation consistency, contract, visual asset and team handoff audit | Aprizal; sign-off by full team | `R0A_1_DOCUMENTATION_READY_FOR_TEAM_SIGNOFF` (sign-off pending) |
| Team review | Khairul reviews frontend/API handoff; Revano and Mas'ud review UI journey and QA scenarios; Aprizal resolves comments | Named owners | Not started; review not claimed |
| R0 product/API decisions | Product owner reviews open decisions (provider/data privacy/catalog/preference behavior); backend/frontend/QA review six-operation contract | Aprizal coordinates; all owners consulted | Pending review; dependent decisions remain open |
| R1 contract and dependency gate | Final joint approval of the OpenAPI candidate and proposed defaults; verify model/provider terms and permitted course catalog or retain honest empty-state behavior | Aprizal, Khairul, QA, Product Owner | Candidate prepared; final joint approval and external verification pending; no implementation authorization implied |
| R1 implementation planning | Separate backend/frontend tasks aligned to approved contract; establish agreed versions and test environments | Aprizal, Khairul | Not started |
| R1 implementation and integration | Modular monolith API, temporary session flow, real backend-fed UI, catalog behavior | Aprizal, Khairul | Not started |
| R1 quality and demo | Functional/privacy/security/accessibility/AI/recommendation checks; honest limitations and demo preparation | Revano, Mas'ud, Aprizal, Khairul | Not started |

This file does not authorize R0/R1 implementation; the current work stops at R0A. Resolve decisions before dependent work. Do not schedule against unverified dependencies.

## Release gates

- **Personal data gate:** consent, data flow, provider/subprocessor terms, deletion/expiry behavior, file limit and security controls reviewed before real CV processing.
- **Model gate:** verify both approved candidate IDs/SDK/structured outputs, privacy terms, account access, latency, cost and quotas. No silent replacement.
- **Course gate:** at least one verified, permitted, available record for a populated catalog state; otherwise implement only the honest empty state. Product feature remains in scope but catalog readiness is unverified.
- **Contract gate:** R1 OpenAPI release candidate is ready for final joint frontend/backend/QA approval; no frozen implementation contract before sign-off.
- **Visual gate:** verify current content against compact light landing/dashboard requirements; review mobile layouts, contrast, keyboard/screen reader and empty/error states.
- **Rehearsal gate:** maintain separate rehearsal and official competition repos; confirm organizer permission for knowledge transfer.

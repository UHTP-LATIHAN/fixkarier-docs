# Development Roadmap

**Version:** 0.5 (R1 contract candidate 0.3.0-rc.2)<br>
**Status:** Product Owner-approved scope; implementation not started; joint contract freeze pending<br>
**Owner:** Aprizal (Team Leader / Technical Lead)<br>
**Purpose:** Sequence implementation and review gates without implying work has been executed.<br>
**Requirements:** PRD/SRS requirement set.<br>
**Related:** [Decision log](DECISION_LOG.md), [Development guidelines](DEVELOPMENT_GUIDELINES.md), [QA plan](../06-quality/QA_TEST_PLAN.md), [Authentication architecture](../02-architecture/AUTHENTICATION_ARCHITECTURE.md).

## Milestones

| Stage | Deliverable | Owner(s) | Status |
|---|---|---|---|
| R0A | Shared source inventory, product/technical/design/QA documentation and draft API | Aprizal; team review | Complete; team sign-off not claimed |
| R0A.1 | Documentation quality gate and handoff readiness | Aprizal; team review | Complete; sign-off pending |
| R0A.2 | First local documentation release | Aprizal | Complete as historical record |
| R1 | Contract release candidate and joint frontend/backend/QA review | Aprizal, Khairul, QA | Product Owner approved `0.3.0-rc.2`; Khairul approval and joint freeze pending |
| R2.1 | PostgreSQL and career database foundation; separate `auth`/`career` schemas and migration ownership | Aprizal | Planned; runtime not run |
| R2.2 | Better Auth server and Google OAuth in `fixkarier-backend/auth-service/` | Aprizal; Khairul client integration | Planned; OAuth runtime not run |
| R2.3 | FastAPI JWT authorization, active-session ownership/revocation, logout and account-deletion integration | Aprizal; QA | Planned; JWT/JWKS runtime not run |
| R3 | Document Intelligence: PDF/DOCX validation, extraction and evidence blocks | Aprizal | Planned |
| R4 | AI Engine: exactly three bounded LLM tasks plus deterministic validation | Aprizal | Planned; provider/model verification pending |
| R5 | Skill Gap analysis and grounded CV Advisor | Aprizal; Mas'ud validation | Planned |
| R6 | Course Recommendation and verified catalog behavior | Aprizal; Mas'ud testing | Planned; catalog rights/availability pending |
| R7 | Frontend development in parallel: landing, login, dashboard, responsive states and API integration after joint contract freeze | Khairul; Revano/Mas'ud UX review | Planned; independent layout may begin |
| R8 | End-to-end integration across auth, API, CV workflow and recommendations | Aprizal, Khairul | Planned |
| R9 | QA, security and benchmark | Mas'ud, Revano, Aprizal, Khairul | Planned; no tests claimed |
| R10 | Deployment | Aprizal, Khairul | Planned; environment/origin verification required |
| R11 | Rehearsal retrospective and lessons allowed by organizers | Full team | Planned |

The roadmap does not authorize implementation by itself. R1 is not frozen until Khairul and backend/QA owners approve the candidate. Khairul may start independent layout work before R1 freeze, using the written design references; do not finalize API integration or generate clients against the candidate before joint approval. Authentication is required in rehearsal and targeted for official MVP. Preserve the five-stage CV workflow after login.

## Release gates

- **Authentication:** verify Better Auth versions, generated schema, Google callback/scopes, cookie/CSRF/trusted origins, JWT `sid`, signature/JWKS behavior, active-session checks, logout/account deletion cleanup and multi-device isolation.
- **Personal data:** internal policy is approved: no permanent CV or result storage; necessary auth records only. External AI provider terms and applicable consent remain required before real CV processing. Use synthetic CV/JD until cleared.
- **Model:** verify approved candidate IDs, SDK support, structured output, privacy terms, account access, latency, cost and quotas; no silent replacement.
- **Course:** verify metadata permissions and availability; otherwise return the honest empty state.
- **Contract:** maintain API `0.3.0-rc.2` as Product Owner-approved release candidate pending Khairul and joint freeze.
- **Visual:** preserve Swiss Light Precision; mobile and accessibility review remain pending.
- **Rehearsal:** keep rehearsal and official competition repositories separate; confirm organizer permission before transfer.

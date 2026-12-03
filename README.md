# FixKarier Shared Documentation

**Version:** 0.4 (R1 auth amendment candidate)<br>
**Status:** Product Owner approved; documentation ready for team review; frontend and joint contract sign-off pending<br>
**Owner:** Aprizal (Team Leader / Technical Lead)<br>
**Purpose:** Start here for the reviewed product and engineering knowledge base.<br>
**Requirements:** All MVP requirements in [PRD](01-product/PRD.md) and [SRS](01-product/SRS.md).<br>
**Related:** [Agent instructions](AGENTS.md), [Decision log](05-development/DECISION_LOG.md), [QA plan](06-quality/QA_TEST_PLAN.md).

FixKarier is an AI Career Assistant for Indonesian fresh graduates and entry-level job seekers. It helps users compare evidence visible in a text-based CV with a job description they provide, review skill evidence and development priorities, and make informed learning decisions. It does not guarantee employment or infer ability from missing CV evidence.

## Team quick start

Everyone: read [AGENTS.md](AGENTS.md), [PRD](01-product/PRD.md), [SRS](01-product/SRS.md), [DECISION_LOG](05-development/DECISION_LOG.md), then the [R1 API candidate](03-api/API_CONTRACT.md). Read the [authentication architecture](02-architecture/AUTHENTICATION_ARCHITECTURE.md) for the approved Google-only login gate and active-session revocation design. Product Owner approval is recorded; Khairul approval and joint contract freeze remain pending.

| Role | Read next |
|---|---|
| Aprizal — backend, AI, database, integration | [Architecture](02-architecture/SYSTEM_ARCHITECTURE.md), [authentication](02-architecture/AUTHENTICATION_ARCHITECTURE.md), [database](02-architecture/DATABASE_DESIGN.md), [AI Engine](02-architecture/AI_ENGINE_SPECIFICATION.md), [recommendations](02-architecture/RECOMMENDATION_ENGINE_SPECIFICATION.md), [development guidelines](05-development/DEVELOPMENT_GUIDELINES.md), [QA plan](06-quality/QA_TEST_PLAN.md) |
| Khairul Anuar — frontend | [Frontend handoff](04-design/FRONTEND_HANDOFF.md), [authentication](02-architecture/AUTHENTICATION_ARCHITECTURE.md), [design system](04-design/DESIGN_SYSTEM.md), [UI/UX](04-design/UIUX_SPECIFICATION.md), [API candidate](03-api/API_CONTRACT.md), [QA plan](06-quality/QA_TEST_PLAN.md) |
| Revano Rassya Islamy — UI/UX, visual QA, journey | [UI/UX](04-design/UIUX_SPECIFICATION.md), [design system](04-design/DESIGN_SYSTEM.md), [authentication](02-architecture/AUTHENTICATION_ARCHITECTURE.md), [QA plan](06-quality/QA_TEST_PLAN.md), then asset caveats below |
| Mas'ud Rifan Zamzen — functional, AI and recommendation QA | [SRS](01-product/SRS.md), [AI Engine](02-architecture/AI_ENGINE_SPECIFICATION.md), [recommendations](02-architecture/RECOMMENDATION_ENGINE_SPECIFICATION.md), [authentication](02-architecture/AUTHENTICATION_ARCHITECTURE.md), [API candidate](03-api/API_CONTRACT.md), [QA plan](06-quality/QA_TEST_PLAN.md) |

## Canonical ownership

| Subject | Canonical document |
|---|---|
| Product scope, workflow, requirements and business rules | [PRD](01-product/PRD.md), [SRS](01-product/SRS.md) |
| Component boundaries and deployment assumptions | [System architecture](02-architecture/SYSTEM_ARCHITECTURE.md) |
| Better Auth, OAuth, JWT and user/session ownership | [Authentication architecture](02-architecture/AUTHENTICATION_ARCHITECTURE.md) |
| Persistent catalog schema and temporary sessions | [Database design](02-architecture/DATABASE_DESIGN.md) |
| LLM tasks, evidence, parsing and validation | [AI Engine](02-architecture/AI_ENGINE_SPECIFICATION.md) |
| Course eligibility and ranking | [Recommendation Engine](02-architecture/RECOMMENDATION_ENGINE_SPECIFICATION.md) |
| HTTP paths, headers, schemas and errors | [API contract](03-api/API_CONTRACT.md); YAML is its machine-readable release candidate |
| Visual tokens and interaction requirements | [Design system](04-design/DESIGN_SYSTEM.md), [UI/UX specification](04-design/UIUX_SPECIFICATION.md) |
| Frontend implementation boundary | [Frontend handoff](04-design/FRONTEND_HANDOFF.md) |
| Workflow and team responsibilities | [Development guidelines](05-development/DEVELOPMENT_GUIDELINES.md) |
| Milestones and open product decisions | [Roadmap](05-development/DEVELOPMENT_ROADMAP.md), [Decision log](05-development/DECISION_LOG.md) |
| Test evidence and release gates | [QA plan](06-quality/QA_TEST_PLAN.md) |

When documents disagree, follow the latest explicit Product Owner decision in this repository's [DECISION_LOG.md](05-development/DECISION_LOG.md). The December 3, 2026 approvals include Better Auth, Google-only OAuth before upload, JWT authorization with active-session revocation, 7-day auth sessions, and the internal privacy policy. Frontend approval, joint freeze, runtime verification and external provider terms remain distinct pending gates.

## Source inventory and reconciliation

Historical workspace inspected read-only: `D:\FixKarier`. At the initial R0A inventory snapshot, the docs workspace was empty and no instruction file was found in the historical workspace; this repository's `AGENTS.md` is the canonical agent entry point created in R0A. The no-commit / missing-remote-tracking status noted at that time is historical, not current. No historical M6 folder or M6 decision record was found.

| Source family inspected | Primary artifacts | Use and limitation |
|---|---|---|
| Approved concept and final proposal | `docs/product/PRODUCT_CONCEPT.md`; `docs/proposal/01_FIXKARIER_PROPOSAL_MASTER.md`; M5.2 proposal reports | Concept, user group, SDG 8 framing and product boundaries. Proposal states needs and outcomes are not user-validated or measured. |
| Product requirements | `docs/product/m2/01_PRODUCT_REQUIREMENTS_DOCUMENT.md`, `02_FUNCTIONAL_REQUIREMENTS.md`, `04_USER_JOURNEY_AND_BUSINESS_RULES.md`, `07_REQUIREMENT_TRACEABILITY_MATRIX.md`, `09_PRODUCT_DECISION_REGISTER.md`, `12_M2_1_PRODUCT_DECISIONS.md` | Source IDs and prior decisions. Those M2 records were drafts/proposals; explicit R0A decisions supersede conflicts. |
| Architecture and contracts | `docs/architecture/ARCHITECTURE_OVERVIEW.md`, `BACKEND_BLUEPRINT.md`, `FRONTEND_BLUEPRINT.md`, `DATABASE_DESIGN.md`, `AI_ENGINE_BLUEPRINT.md`, `RECOMMENDATION_ALGORITHM.md`, `openapi.v1.yaml`, `M3_COMPLETION_REPORT.md` | Proposed modular monolith and implementation constraints; not implemented. The old OpenAPI surface differs from the six R0A operations and is not copied as current. |
| Research and data | `docs/research/m1_1` through `m1_5`, especially M1.4 course-source and M1.5 consolidation reports | Eight Saylor candidates, zero permitted course records, eight unresolved permissions, 24 seed skill entries, zero real job references. Research is conditional; no catalog is production-ready. |
| Design references | `DESIGN.md`; `docs/design/01`–`16`, M4 completion/audit reports, Stitch manifest and private project; M4.7 asset index | Swiss editorial light direction and latest available screens. Earlier audit flags UI-06/UI-13 and mobile/accessibility verification as pending. R0A content rules take precedence over conflicting screen copy. |
| Local AI skills and connected tools | Runtime catalog includes Superpowers planning/review, `frontend-design`, `anti-ui-slop`, `web-design-guidelines`, and other skills; historical `.agents/skills/ui-styling` and `ui-ux-pro-max` were read for the UI handoff. Connected MCP registry includes Stitch, Figma, Canva, GitHub and others. | Historical Stitch project was inspected read-only. Current asset lineage cannot be established from file metadata; PNGs inspected in this workspace differ from dimensions in the R0A log. No Stitch HTML or external application was modified. |

### Visual assets

- [Landing page asset](04-design/assets/landing-page-desktop.png) (1358×8888 PNG) and [dashboard asset](04-design/assets/dashboard-analysis-desktop.png) (1358×10182 PNG) are tall, narrow concept captures, despite their `desktop` filenames. They are not approved responsive screenshots.
- [Design system asset](04-design/assets/design-system.png) (1358×14898 PNG) is the latest available light-token reference. Plus Jakarta Sans is the Product Owner-approved primary font; asset/loading remains `PENDING_VERIFICATION`.

These assets are visual concepts and contain fabricated sample data. The landing capture shows the required headline, CTA and five stages, but illustrative counts, course cards and sticky CTA behavior are not approved. The dashboard contains a fictional session/profile and analysis/course records; none may be copied into the integrated product. The old R0A descriptions of a `Masuk` control and four-step landing flow are incorrect for the current PNG and are superseded by this audit. The captures are not mobile approval either. No clean, approved desktop/mobile final screenshot was located; written requirements in [UI/UX](04-design/UIUX_SPECIFICATION.md) and [design system](04-design/DESIGN_SYSTEM.md) are authoritative. Do not use Stitch HTML or dark assets as production source.

## Current limitations

- The API and OpenAPI file are Product Owner-approved R1 release candidates pending Khairul review and final joint frontend/backend/QA freeze; they are not implemented endpoints.
- Model identifiers/access, provider terms, pricing, latency, structured output and quotas are unverified.
- Course catalog readiness and metadata rights are unverified; no course should be displayed until the gate is cleared.
- Session storage is proposed in-process memory and requires a single application worker. It is not durable or horizontally shared.
- No mobile visual approval, accessibility conformance, product-owner sign-off, or team review is claimed.

## Documentation status

The shared documentation is ready for team review. Product Owner approval is recorded; Khairul approval and joint contract freeze are pending. OAuth, database and JWT/JWKS runtime checks are `NOT RUN`. Provider/model, course catalog, external AI privacy terms, mobile and accessibility checks remain pending. No application implementation is included.

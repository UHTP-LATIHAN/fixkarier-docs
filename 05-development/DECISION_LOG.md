# Decision Log

**Version:** 0.2 (R0A.1)<br>
**Status:** Active; includes explicit prompt decisions and unresolved items<br>
**Owner:** Aprizal (Technical Lead / decision recorder)<br>
**Purpose:** Record authoritative resolutions, superseded choices and open questions.<br>
**Requirements:** All requirements with cross-cutting impacts.<br>
**Related:** [PRD](../01-product/PRD.md), [SRS](../01-product/SRS.md), [Roadmap](DEVELOPMENT_ROADMAP.md).

## Status vocabulary

`APPROVED` means explicitly set by the project-owner baseline; it does not mean reviewed by the whole team or implemented. `PROPOSED` is an engineering default requiring review. `VERIFIED` is a directly checked fact. `PENDING_VERIFICATION` needs external or runtime evidence. `SUPERSEDED` must not guide new work. `PENDING_DECISION` requires an owner decision before dependent implementation.

## R0A approved decisions

The rows below are approved by the latest explicit product-owner instructions in the R0A brief. This is not team sign-off or a claim of implementation.

| ID | Decision | Consequence / source | Status |
|---|---|---|---|
| D-001 | FixKarier is an AI Career Assistant for Indonesian fresh graduates; students/fresh entry-level seekers are secondary; SDG 8 alignment is non-guarantee support. | Scope in PRD; no employment guarantee. | `APPROVED` |
| D-002 | Five user-facing stages; approved workflow and three innovations are canonical. | PRD/SRS/UIUX; no implicit workflow from older screens. | `APPROVED` |
| D-003 | MVP inclusions/exclusions in R0A are authoritative. | No account, chatbot, OCR, job search/application, permanent history, saved courses, payments, progress, gamification, prediction or unsupported ATS score. | `APPROVED` |
| D-004 | React/Vite/TypeScript + Tailwind/shadcn/TanStack Query/Lucide/Playwright/npm; Python/FastAPI/Uvicorn/Pydantic/asyncio/HTTPX/uv/Ruff/Pytest; PostgreSQL/SQLAlchemy 2.x/Alembic; pdfplumber/pypdf/python-docx; Google Gen AI/OpenAI SDK candidates. | Rust/Axum/Tokio/SQLx superseded. No LangChain/LangGraph/agents/vector DB/RAG/microservices/Redis. | `APPROVED` |
| D-005 | Exactly three core LLM tasks; deterministic logic validates and decides. | AI Engine specification. Valid source refs do not prove semantic correctness. | `APPROVED` |
| D-006 | Evidence status enum `supported`, `insufficient`, `not_found`, `uncertain`; importance `required`, `preferred`, `unspecified`; action `maintain`, `improve_cv`, `learn`, `clarify`. | SRS, AI and API. Missing CV evidence is not missing ability. | `APPROVED` |
| D-007 | Course sources Saylor University primary candidate, Microsoft Learn additional candidate; only verified, permitted, available official records. | Zero permitted historical records; catalog readiness remains unverified. | `APPROVED` |
| D-008 | Course rank heuristic weights are 50/20/15/10/5 as defined in recommendation specification. | Configurable ordering heuristic, not probabilities or measured quality. | `APPROVED` |
| D-009 | Catalog tables: `course_providers`, `courses`, `skills`, `skill_aliases`, `course_skills`; analysis data temporary. | DB design; no user/history tables. | `APPROVED` |
| D-010 | Session ID UUID plus independent secure token; one-process memory; 60-minute inactivity, 4-hour absolute lifetime, manual delete and revision tracking. | Architecture/API; in-memory limitations explicit. | `APPROVED` |
| D-011 | Six business API operations plus `/health`; YAML remains draft until R1 contract review. | API docs; no implementation claim. | `APPROVED` |
| D-012 | Design system is SWISS LIGHT PRECISION with specified tokens and compact light landing/dashboard direction. | Design docs; historic conflicting pixel copy is subordinate. | `APPROVED` |
| D-013 | Team roles and rehearsal separation are as specified in R0A prompt. | Development guidelines/AGENTS. | `APPROVED` |

## Reconciled historical conflicts

| Earlier historical position | R0A resolution | Status |
|---|---|---|
| M2.1 proposed 30-minute session timeout; specific TTL still pending | Superseded by 60-minute inactivity and four-hour absolute TTL in D-010. | `SUPERSEDED` |
| Earlier PRD treated 10 MB as a proposed file cap | Remains `PENDING_DECISION`; R0A did not approve a numeric size. | `SUPERSEDED` / `PENDING_DECISION` |
| M2/M3 provider/model deferred without named models | R0A names `gemini-3.8-flash` and `gpt-6.1-terra` candidates; operational facts remain unverified. Do not silently replace. | `SUPERSEDED` / `PENDING_VERIFICATION` |
| Old M3 OpenAPI had extra endpoints and different paths | Superseded by six R0A business operations; old spec is historical, not current. | `SUPERSEDED` |
| Historical UI includes sign-in, four-step flow, session claims, and illustrative sample metrics/course content | R0A scope and five-stage sequence override. Screens are visual references only where consistent. | `SUPERSEDED` |
| M2 occupation-reference fallback was a proposal | R0A current workflow uses a user-provided JD; no reference source is enabled without permission, verification and separate approval. | `SUPERSEDED` / `PENDING_DECISION` |
| Historical screen claims of immediate deletion, encryption or zero retention | Not product commitments. Only temporary in-memory session design and expiry are specified; operational/provider behavior requires verification. | `SUPERSEDED` / `PENDING_VERIFICATION` |

## Verified facts and proposed defaults

| Item | Evidence or consequence | Status |
|---|---|---|
| V-001 | Current PNG assets were re-inspected: all three are valid PNGs, but landing/dashboard captures are tall narrow files with synthetic content; no approved clean desktop/mobile screenshot was located. | `VERIFIED` |
| P-013 | `VITE_API_BASE_URL` should be a host-only origin, with frontend appending `/api/v1`; local development value `http://localhost:8000` is a proposal. | `PROPOSED` |
| P-014 | Discard analysis completed against stale inputs and prevent in-flight tasks from republishing deleted sessions. This is a safety invariant; exact concurrency mechanics are proposed for R1. | `PROPOSED` |
| P-015 | Draft API revision behavior (including `If-Match` on DELETE), creation ETag, mutation/idempotency semantics and stale-result invalidation require frontend/backend/QA review before R1 approval. | `PROPOSED` |

## Open items

Mark these `PENDING_DECISION` or `PENDING_VERIFICATION`; do not resolve silently.

| ID | Open item | State | Owner / when needed |
|---|---|---|---|
| P-001 | Exact upload size/resource limits and parser bomb limits | `PENDING_DECISION` | Aprizal before API review/implementation |
| P-002 | Consent wording/version, provider/subprocessor disclosure, deletion details for any temp files and launch privacy review | `PENDING_DECISION` | Product owner + Aprizal before real CV data |
| P-003 | Verify model IDs, SDK support, structured output, accounts, cost, privacy terms, quota and quality | `PENDING_VERIFICATION` | Aprizal before integration |
| P-004 | Catalog data owner, per-course permissions, metadata use/refresh rules, availability and minimum completeness | `PENDING_VERIFICATION` | Aprizal / catalog owner before any course card |
| P-005 | Whether to use any occupation reference in future; source permissions and coverage | `PENDING_DECISION` | Product owner before any non-JD source |
| P-006 | API DTO exactness, idempotency semantics, polling, errors, consent field, timeout budgets and CORS origins | `PENDING_DECISION` | Aprizal + Khairul + QA at R1 contract review |
| P-007 | Browser token storage policy and deletion of client-side cache | `PENDING_DECISION` | Aprizal + Khairul before implementation |
| P-008 | Semantic evidence rubric and confirmation threshold | `PENDING_DECISION` | Aprizal + QA before evaluation |
| P-009 | Final fallback font asset and deployed font loading | `PENDING_VERIFICATION` | Khairul before visual review |
| P-016 | Map Plus Jakarta Sans / Geist to final type roles and select one approved font scale from the current reference | `PENDING_DECISION` | Revano, Mas'ud and Khairul before visual review |
| P-010 | Mobile visual approval, accessibility conformance and integrated screenshot review | `PENDING_VERIFICATION` | Revano, Mas'ud, Khairul before release |
| P-011 | Whether/how rehearsal knowledge can transfer to official competition repositories | `PENDING_VERIFICATION` | Team; confirm organizer rules before transfer |
| P-012 | Team review and Product Owner sign-off on this documentation | `PENDING_DECISION` | All assigned reviewers; not claimed by R0A creation |

No M6 planning or sign-off artifact was found in `D:\FixKarier`. Decisions in D-001…D-013 come from the R0A brief, not from a discovered historical M6 report.

# Decision Log

**Version:** 0.3 (R1 RC1)<br>
**Status:** Active; R1 defaults are proposals pending joint approval<br>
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
| D-010 | Session ID UUID plus independent secure token; single-process memory, manual deletion and revision tracking. Exact inactivity/absolute TTL values are proposed separately for R1 sign-off. | Architecture/API; in-memory limitations explicit. | `APPROVED` |
| D-011 | Six business API operations plus `/health`; contract candidate is pending final R1 joint frontend/backend approval. | API docs; no implementation or frozen-contract claim. | `APPROVED` |
| D-012 | Design system is SWISS LIGHT PRECISION with specified tokens and compact light landing/dashboard direction. | Design docs; historic conflicting pixel copy is subordinate. | `APPROVED` |
| D-013 | Team roles and rehearsal separation are as specified in R0A prompt. | Development guidelines/AGENTS. | `APPROVED` |

## Reconciled historical conflicts

| Earlier historical position | R0A resolution | Status |
|---|---|---|
| M2.1 proposed 30-minute session timeout; later R0A baseline did not settle operational TTL | The R1 candidate proposes 60-minute inactivity and four-hour absolute TTL for joint sign-off; neither value is frozen. | `SUPERSEDED` / `PROPOSED` |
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
| P-015 | Opaque ETag/If-Match behavior, 412 precondition errors, non-idempotent session creation without automatic retry, and stale-result invalidation require joint review. | `PROPOSED` |

## R1 proposed defaults for joint sign-off

These values form the R1 contract candidate and are **not approved/frozen** until joint frontend/backend sign-off. R0A values remain historical baseline where applicable; this proposal controls the candidate:

| Topic | Candidate default | Status |
|---|---|---|
| Upload/parser bounds | Upload 10 MiB; PDF 10 pages; decompressed DOCX 50 MiB; extracted CV text 50,000 characters; JD 15,000 characters | `PROPOSED` |
| Session expiry | 60-minute inactivity and four-hour absolute lifetime; effective expiry is the earlier UTC deadline | `PROPOSED` |
| Session storage | Single-process backend memory; restart loses sessions; no multi-worker/replica deployment | `PROPOSED` |
| Browser token | JavaScript memory only; no localStorage, sessionStorage, cookies, or URL | `PROPOSED` |
| Session authorization | `Authorization: Bearer {session_token}` | `PROPOSED` |
| Concurrency | Strong opaque ETag and exact `If-Match`; failed precondition returns 412; numeric content revision remains separate | `PROPOSED` |
| Session creation retry | Non-idempotent; no automatic retry; explicit user retry may create another expiring session | `PROPOSED` |
| AI timing/fallback | 30 seconds per attempt; 90-second operation deadline; at most one provider fallback, only with applicable user consent | `PROPOSED` |
| CV persistence | No permanent raw CV storage | `PROPOSED` |
| Local ports/CORS | Frontend 5173, backend 8000; explicit origin allowlist | `PROPOSED` |
| Primary font | Plus Jakarta Sans | `PROPOSED` |

Model access/exact identifiers/provider terms and course catalog permissions remain separately `PENDING_VERIFICATION` and are not covered by these proposals.

## Open items

Mark these `PENDING_DECISION` or `PENDING_VERIFICATION`; do not resolve silently.

| ID | Open item | State | Owner / when needed |
|---|---|---|---|
| P-001 | Joint approval of proposed upload/parser limits and enforcement behavior | `PROPOSED` | Aprizal + Khairul + QA at R1 sign-off |
| P-002 | Final consent wording/version, provider/subprocessor terms, deletion details for request buffers/temp files and launch privacy review | `PENDING_DECISION` | Product Owner + Aprizal before real CV data |
| P-003 | Verify model IDs, SDK support, structured output, accounts, cost, privacy terms, quota and quality | `PENDING_VERIFICATION` | Aprizal before integration |
| P-004 | Catalog data owner, per-course permissions, metadata use/refresh rules, availability and minimum completeness | `PENDING_VERIFICATION` | Aprizal / catalog owner before any course card |
| P-005 | Whether to use any occupation reference in future; source permissions and coverage | `PENDING_DECISION` | Product owner before any non-JD source |
| P-006 | Final joint approval of API DTOs, ETag/If-Match semantics, polling and error envelope | `PENDING_DECISION` | Aprizal + Khairul + QA at R1 sign-off |
| P-007 | Approve memory-only browser token baseline and client-cache clearing behavior | `PROPOSED` | Aprizal + Khairul at R1 sign-off |
| P-008 | Semantic evidence rubric and confirmation threshold | `PENDING_DECISION` | Aprizal + QA before evaluation |
| P-009 | Plus Jakarta Sans font asset and deployed font loading | `PENDING_VERIFICATION` | Khairul before visual review |
| P-016 | Confirm Plus Jakarta Sans as primary font; actual asset/loading still requires verification | `PROPOSED` | Revano, Mas'ud and Khairul at R1/design sign-off |
| P-010 | Mobile visual approval, accessibility conformance and integrated screenshot review | `PENDING_VERIFICATION` | Revano, Mas'ud, Khairul before release |
| P-011 | Whether/how rehearsal knowledge can transfer to official competition repositories | `PENDING_VERIFICATION` | Team; confirm organizer rules before transfer |
| P-012 | Team review and Product Owner sign-off on this documentation | `PENDING_DECISION` | All assigned reviewers; not claimed by R0A creation |

No M6 planning or sign-off artifact was found in `D:\FixKarier`. Decisions in D-001…D-013 come from the R0A brief, not from a discovered historical M6 report.

# Frontend Handoff

**Version:** 0.3 (R1 RC1)<br>
**Status:** Contract candidate; frontend/backend approval pending; not frozen<br>
**Owner:** Khairul Anuar (Frontend)<br>
**Purpose:** Map the approved user workflow to frontend responsibilities and API boundaries.<br>
**Requirements:** FR-CV-001/002, FR-JOB-001, FR-SKILL-001…003, FR-CV-003, FR-COURSE-001/002, FR-SESSION-001, NFR-UX-001.<br>
**Related:** [UI/UX](UIUX_SPECIFICATION.md), [Design system](DESIGN_SYSTEM.md), [API](../03-api/API_CONTRACT.md), [SRS](../01-product/SRS.md).

## Stack and ownership

Use React, TypeScript and Vite; Tailwind CSS and shadcn/ui; TanStack Query for server state; Lucide Icons; npm; Playwright for browser QA. Khairul owns landing page, dashboard, responsive behavior and API integration. Backend response is the source of integrated analysis/catalog content.

## Product and page layout

FixKarier supports Indonesian fresh graduates, final-year students and entry-level job seekers. The five stages and non-goals are canonical in the [PRD](../01-product/PRD.md). The visual direction is SWISS LIGHT PRECISION; written tokens/specifications override the synthetic narrow captures in `assets/`.

Landing page sections, in order: navigation; hero with “Kenali potensimu. Bangun kariermu.” and “Mulai Analisis CV”; problem plus three product innovations; five-stage workflow; final CTA with SDG 8 context; footer. No sign-in, registration, profile control, fake metrics, testimonials or extra marketing sections.

Dashboard uses a white sidebar and light workspace, compact topbar, temporary-session status and end-session action, five-stage navigation, target and CV overview/confirmation, four evidence summaries, full-width skill-gap table, three-column priorities below the table on desktop, grounded CV suggestions, learning preferences and course recommendations. On narrow screens collapse sidebar to accessible navigation, stack evidence rows into labeled cards, and stack priority columns. Do not let fixed controls cover content.

Recommended component boundaries: `AppShell` (session lifecycle/navigation), `WorkflowStepper`, `SessionStatus`, `CvUploadForm`, `CvConfirmationEditor`, `CareerTargetForm`, `EvidenceSummary`, `SkillGapTable`/`EvidenceCardList`, `PriorityColumns`, `CvSuggestionList`, `LearningNeedConfirmation`, `LearningPreferenceForm`, `CourseResults`, `EmptyState`, `ErrorNotice`, and `DeleteSessionDialog`. Keep forms and presentation separate from API/query hooks. These names are guidance, not a required component library.

## API configuration and session lifecycle

Use `VITE_API_BASE_URL` as the host-only backend origin; proposed development value is `http://localhost:8000`. Frontend code constructs `/api/v1/...`; health is `/health`. Do not append `/api/v1` to this variable. Vite development origin is `http://localhost:5173`; backend CORS must explicitly allow it. Read request/response details only from the shared [R1 API release candidate](../03-api/API_CONTRACT.md) and [OpenAPI](../03-api/openapi-contract.yaml); do not create a competing API specification. The contract awaits joint approval and is not frozen.

Operation mapping: `POST /api/v1/sessions` starts a session; `GET /api/v1/sessions/{session_id}` retrieves state; both multipart upload and profile confirmation use `PUT /api/v1/sessions/{session_id}/cv`; analysis uses `POST /api/v1/sessions/{session_id}/analysis`; recommendations use `POST /api/v1/sessions/{session_id}/recommendations`; deletion uses `DELETE /api/v1/sessions/{session_id}`. Every session call uses the bearer token and session ID. Mutations use the current ETag/`If-Match` per the reviewed contract. Health is unauthenticated.

Keep the bearer token in JavaScript memory only. Never use localStorage, sessionStorage, cookies, URL parameters, logs, analytics or screenshots. A page refresh loses access to the prior temporary session; clear stale client state and offer a new session without promising recovery. On expiration/deletion, clear token and cached CV/analysis data. TanStack Query owns server state; use `Cache-Control: no-store`, retain current ETag, and on `412` refetch then ask the user to resolve. The ETag is an opaque representation validator and may change after GET refreshes `expires_at` without changing the integer content revision.

## Workflow and interaction requirements

1. Initial view creates an anonymous session, explains processing and obtains consent before file submission. Prevent duplicate create clicks while pending. Never automatically retry `POST /sessions`; on network failure tell the user an unreachable session may expire normally and offer an explicit retry that may create a new session.
2. Upload accepts PDF/DOCX (proposed limits: 10 MiB, 10 PDF pages, 50 MiB decompressed DOCX, 50,000 extracted CV characters), shows upload/parse state, and preserves reupload recovery. Consent is required boolean; block submit unless true. Explain Google primary and possible OpenAI fallback before consent. Confirmation lets users edit/remove extracted facts and confirm before target analysis.
3. Target screen collects a career target and user-provided job description. Preserve the JD as user source; keep OR alternatives grouped. Validate non-empty JD before enabling analysis.
4. Analysis shows indeterminate processing, then real requirements, validated evidence references/quotes, four statuses, rationale, priorities, grounded CV suggestions and `learning_needs`. Each need has a stable ID scoped to `analysis_revision`, related requirement, skill/OR group, evidence status, reason and confirmation state. Distinguish “not found in CV” from lack of skill.
5. Render decisions: `already_mastered` routes to CV evidence improvement; for OR groups the user identifies the mastered alternative. `willing_to_learn` enables course recommendations; `needs_clarification` asks the user; `not_selected` does not trigger courses. Submit these decisions and matching `analysis_revision` through the existing recommendations operation. Only current revision IDs are accepted. Preferences expose budget, language, time and difficulty. Show only returned eligible courses or backend empty state.
6. End session asks for confirmation, explains temporary content removal, and renders completion/error state. No permanent history or “restore session” feature.

Loading, validation, provider timeout, retry, empty catalog, no learning selected, no eligible course, session expiry, deletion and revision conflict states are required. Respect retryability and `Retry-After`. There is no `Idempotency-Key` in this contract; do not automatically replay non-idempotent POSTs. AI attempt timeout is 30 seconds, operation deadline 90 seconds, at most one fallback; fallback only when consent covers that provider. Never invent client fallback results.

## Fixtures and acceptance

Mocks may be used only for isolated frontend layout development, stored as clearly named synthetic fixtures and never described as real analysis. Do not hardcode analysis, account identity, session facts or course cards into integrated UI. All integrated workflow data must come from actual backend responses. Do not finalize generated clients or lock DTOs until this release candidate receives joint approval.

Acceptance before frontend handoff: landing structure/copy matches above; five workflow stages match throughout; dashboard layout matches the approved order and has no profile icon; upload and correction recover from validation errors; OR requirements and all four evidence labels remain understandable on desktop/mobile; learning recommendations require confirmed needs and preserve hard filters; loading/error/empty/expiry/delete states work; mobile tables become readable labeled cards; keyboard/focus/labels/status announcements are reviewed; no fabricated values appear; API base URL follows the documented convention. Trace tests to SRS and [QA plan](../06-quality/QA_TEST_PLAN.md).

## Visual references

The files called desktop screenshots are actually tall narrow captures (landing 1358×8888, dashboard 1358×10182) with fictional/sample content; they are non-normative. `design-system.png` is the latest token reference. Plus Jakarta Sans is the proposed primary font; its deployed font asset/loading remains pending verification. No clean approved desktop or mobile final screenshot was located. Follow the written requirements in [design system](DESIGN_SYSTEM.md) and [UI/UX](UIUX_SPECIFICATION.md); visual/mobile approval stays pending. No Stitch HTML is production source.

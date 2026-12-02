# Frontend Handoff

**Version:** 0.2 (R0A.1)<br>
**Status:** Layout work can start against written requirements; final API integration waits for R1 approval<br>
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

Use `VITE_API_BASE_URL` as the host-only backend origin (development proposal: `http://localhost:8000`). Frontend code constructs `/api/v1/...`; health is `/health`. Do not append `/api/v1` to this variable. Local origin, deployment URL and CORS allowlist need R1 coordination. Read request/response details only from the shared [draft API contract](../03-api/API_CONTRACT.md) and [OpenAPI](../03-api/openapi-contract.yaml); do not create a competing API specification.

Operation mapping: `POST /api/v1/sessions` starts a session; `GET /api/v1/sessions/{session_id}` retrieves state; both multipart upload and profile confirmation use `PUT /api/v1/sessions/{session_id}/cv`; analysis uses `POST /api/v1/sessions/{session_id}/analysis`; recommendations use `POST /api/v1/sessions/{session_id}/recommendations`; deletion uses `DELETE /api/v1/sessions/{session_id}`. Every session call uses the bearer token and session ID. Mutations use the current ETag/`If-Match` per the reviewed contract. Health is unauthenticated.

Keep token only in the reviewed temporary client storage policy; that choice remains `PENDING_DECISION`. Never place it in URL, logs, analytics or screenshots. On expiration, clear sensitive client cache and offer a fresh session. On deletion, clear local token/cache only after success or confirmed expiration. TanStack Query owns server state; use `Cache-Control: no-store`, invalidate/refetch on accepted mutation, and on 409 ask the user to resolve after refetch. Do not silently replay a changed request.

## Workflow and interaction requirements

1. Initial view creates an anonymous session, explains processing and obtains consent before file processing.
2. Upload accepts PDF/DOCX, shows upload/parse state, and preserves reupload recovery. Confirmation lets users edit/remove extracted facts and confirm before target analysis.
3. Target screen collects a career target and user-provided job description. Preserve the JD as user source; keep OR alternatives grouped. Validate non-empty JD before enabling analysis.
4. Analysis shows indeterminate processing, then real requirements, validated evidence references/quotes, four statuses, rationale, actions, priorities and grounded CV suggestions. Distinguish “not found in CV” from lack of skill. Keep uncertainty/conflicts visible for user confirmation.
5. Recommendations require explicit learning-need confirmation. Preferences expose budget, language, time and difficulty, including mandatory flags where the contract permits. Show only returned eligible courses or backend empty state; allow user-controlled preference changes.
6. End session asks for confirmation, explains temporary content removal, and renders completion/error state. No permanent history or “restore session” feature.

Loading, validation, provider timeout, retry, empty catalog, no eligible course, session expiry, deletion and revision conflict states are required. Respect retryability, `Retry-After` and idempotency semantics. Never invent client fallback results.

## Fixtures and acceptance

Mocks may be used only for isolated frontend layout development, stored as clearly named synthetic fixtures and never described as real analysis. Do not hardcode analysis, account identity, session facts or course cards into integrated UI. All integrated workflow data must come from actual backend responses. Do not finalize generated clients or lock DTOs against this unapproved draft.

Acceptance before frontend handoff: landing structure/copy matches above; five workflow stages match throughout; dashboard layout matches the approved order and has no profile icon; upload and correction recover from validation errors; OR requirements and all four evidence labels remain understandable on desktop/mobile; learning recommendations require confirmed needs and preserve hard filters; loading/error/empty/expiry/delete states work; mobile tables become readable labeled cards; keyboard/focus/labels/status announcements are reviewed; no fabricated values appear; API base URL follows the documented convention. Trace tests to SRS and [QA plan](../06-quality/QA_TEST_PLAN.md).

## Visual references

The files called desktop screenshots are actually tall narrow captures (landing 1358×8888, dashboard 1358×10182) with fictional/sample content; they are non-normative. `design-system.png` is the latest token reference, but its font-role mapping remains unresolved. No clean approved desktop or mobile final screenshot was located. Follow the written requirements in [design system](DESIGN_SYSTEM.md) and [UI/UX](UIUX_SPECIFICATION.md); visual/mobile approval stays pending. No Stitch HTML is production source.

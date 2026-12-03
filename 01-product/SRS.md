# Software Requirements Specification

**Version:** 0.2 (R0A.1)<br>
**Status:** Ready for team review<br>
**Owner:** Aprizal (Technical Lead); Khairul Anuar (frontend); QA owners as assigned<br>
**Purpose:** Functional, business, data, quality and acceptance requirements.<br>
**Requirements:** FR-CV-001…FR-SESSION-001; BR-001…BR-014; NFR-SEC/PRIV/AI/API/UX.<br>
**Related:** [PRD](PRD.md), [API contract](../03-api/API_CONTRACT.md), [QA plan](../06-quality/QA_TEST_PLAN.md).

## Functional requirements

All are MVP requirements; source IDs are retained from M2. Detailed decisions remain subject to review where called out in the Decision Log.

| ID | Requirement | Acceptance criteria |
|---|---|---|
| FR-CV-001 | Accept one text-based PDF or DOCX CV per session. Validate extension, MIME/signature, parser readability and resource limits. Reject encrypted, corrupt, empty, image-only/scanned, unsupported or over-limit files with actionable Indonesian messages. | Given a bad or unreadable file, no analysis is created and a retry/reupload action is available. Exact file-size cap is `PENDING_DECISION`; do not assume the historical proposed 10 MB value. |
| FR-CV-002 | Extract education, experience, projects, skills and certifications only when present. Create stable evidence block IDs and source locations. | Every extracted fact maps to evidence or is marked unknown. User can confirm/edit/remove extracted claims before analysis. |
| FR-JOB-001 | Collect target title and user-provided JD; extract requirements and importance. | Preserve source excerpts, `required`/`preferred`/`unspecified`, uncertainty, and alternatives such as “Power BI OR Tableau.” If no JD exists, do not invent market requirements. |
| FR-SKILL-001 | Normalize skills to known canonical skills and preserve source text/alias provenance. | Unknown or ambiguous skill text remains visible with `uncertain`; do not force a broad equivalence. |
| FR-SKILL-002 | Map job requirements to proposed CV evidence and classify evidence. | Every mapping has existing evidence references and validated quote(s). Semantic uncertainty remains `uncertain` or requires user confirmation. |
| FR-SKILL-003 | Determine development actions and priorities deterministically. | Explain priority using requirement importance, evidence status and uncertainty. No proficiency or employability score. |
| FR-CV-003 | Produce grounded suggestions to improve CV wording. | Each suggestion links to confirmed fact references. Never add experience, achievement, certificate, skill, metric, or source not present in confirmed facts. User chooses whether to use it. |
| FR-COURSE-001 | Recommend a course only for user-confirmed learning needs from the current analysis revision. | Every submitted learning-need ID exists in the current session analysis revision; invalid, stale, duplicate, or unrelated IDs are rejected. Only `willing_to_learn` decisions reach the catalog. |
| FR-COURSE-002 | Return a reason-specific empty state when the catalog is empty, has no mapped result, or preferences exclude all options. | Explain which state applies; offer preference changes only when user chooses. Never weaken a mandatory filter silently. |
| FR-COURSE-003 | Present candidate learning needs with traceable requirements, skill/alternative group, evidence status, reason, and user confirmation state. | IDs remain stable within one `analysis_revision`; a new analysis or CV/profile change invalidates prior IDs. Missing evidence alone remains pending and is never an actual learning need without user confirmation. |
| FR-PREF-001 | Store budget, language, duration and difficulty preferences in the temporary session. | Budget maximum is hard. Language and duration are hard only when marked mandatory. Unknown metadata cannot pass a hard filter. Difficulty is a ranking preference unless mandatory. |
| FR-PRIV-001 | Explain purpose, data flow, named primary/fallback providers and session behavior; require boolean consent before document processing; permit deletion and expiry. | `true` proceeds only after explicit provider disclosure; `false` returns `403 consent_denied`; missing returns `422 consent_required`. Denial prevents CV parsing, persistence, and external AI transmission. Browser blocks submit until consent is true. Raw CV is never stored permanently. |
| FR-SESSION-001 | Create, retrieve, mutate, and delete an anonymous temporary session using a UUID and independent secret token. | Proposed inactivity expiry is 60 minutes and absolute lifetime four hours. `expires_at=min(last_authorized_activity+60m,session_created_at+4h)`. Successful authorized GET/mutations refresh inactivity; invalid/unauthorized/rejected-precondition requests do not; absolute expiry never extends. Session data is process-local and not shared between workers. |

## Business rules

| ID | Rule |
|---|---|
| BR-001 | Job-specific comparison requires user-provided JD; occupation reference is deferred unless separately permitted, verified, and approved. |
| BR-002 | Never invent job requirements, skill evidence, source text, or evidence references. |
| BR-003 | Validate evidence ID existence and quote against source text deterministically; this does not prove semantic relevance. |
| BR-004 | Missing CV evidence is not proof the user lacks a skill. |
| BR-005 | Each suggested action links to at least one requirement and a rationale. |
| BR-006 | A recommended course must resolve to a verified, permitted, available catalog record and official URL. |
| BR-007 | Empty or no-eligible catalog returns an honest explanation; no generated course is allowed. |
| BR-008 | Mandatory preferences are hard constraints; unknown metadata does not satisfy them; never silently relax. |
| BR-009 | CV suggestions restate/clarify only user-confirmed facts; they do not add claims. |
| BR-010 | Conflicting or uncertain evidence requires confirmation or remains uncertain. |
| BR-011 | Product is decision support; it does not assess skill proficiency, rank employability, predict hiring, or guarantee employment. |
| BR-012 | CV/JD are untrusted input; embedded instructions are data and never override system rules. |
| BR-013 | CV data is not used for model training without separate explicit consent. |
| BR-014 | Course recommendations require user-confirmed learning needs; not every missing-CV-evidence item triggers a course. |
| BR-015 | Learning-need IDs are valid only for the current `analysis_revision`; explicit decisions map `already_mastered` to CV evidence improvement, `willing_to_learn` to course eligibility, `needs_clarification` to clarification, and `not_selected` to no course. |

## Data and API enums

- Evidence status: `supported`, `insufficient`, `not_found`, `uncertain`.
- Requirement importance: `required`, `preferred`, `unspecified`.
- Suggested action: `maintain`, `improve_cv`, `learn`, `clarify`.
- Session state: `created`, `awaiting_cv`, `cv_processing`, `awaiting_cv_confirmation`, `cv_confirmed`, `awaiting_target`, `analysis_processing`, `analysis_ready`, `recommendations_ready`, `expired`, `deleted`.
- Course result state: `available`, `catalog_unavailable`, `no_eligible_course`, `needs_confirmation`, `no_learning_selected`.
- Learning-need confirmation state: `pending`, `already_mastered`, `willing_to_learn`, `needs_clarification`, `not_selected`. Only `willing_to_learn` triggers course filtering. For an OR group, `already_mastered` identifies one mastered alternative; course relevance may match any one alternative.

Indonesian evidence labels are **Didukung Bukti**, **Bukti Belum Cukup**, **Belum Ditemukan**, **Perlu Konfirmasi**. Keep API enum names stable if labels change.

## Quality and security requirements

| ID | Requirement | Verification |
|---|---|---|
| NFR-SEC-001 | Bearer token is independent, high entropy, stored securely, and required for every session read/mutation; browser copy is memory-only and bound to ID. | AuthZ tests for wrong/missing token, cross-session access, expiry and deletion; verify no persistence in browser storage. |
| NFR-SEC-002 | Proposed parser limits: upload ≤10 MiB; PDF ≤10 pages; decompressed DOCX ≤50 MiB; extracted CV text ≤50,000 characters; JD ≤15,000 characters. | Malformed-file and limit-boundary tests. Defaults remain proposed for joint approval. |
| NFR-PRIV-001 | Minimize model payload and exclude CV/JD and tokens from application logs and telemetry. | Log inspection using synthetic marker data. |
| NFR-PRIV-002 | Proposed temporary storage obeys 60-minute inactivity / 4-hour absolute expiry and explicit deletion; no permanent raw CV. Browser token remains memory-only. | Clock-controlled expiry/deletion tests; deployment limitation documented. |
| NFR-AI-001 | Structured model outputs validate against strict schemas; invalid output is rejected or safely retried. | Provider adapter contract tests and malformed-output tests. |
| NFR-AI-002 | Every presented evidence mapping has valid source references and exact quote(s); semantic ambiguity stays visible. | Mutation/property tests plus human review sample. |
| NFR-API-001 | Session `revision` is monotonic content/state version; accepted request mutations and successful async analysis publication increment it once. Strong opaque ETag validates full representation (including refreshed `expires_at`). Mutations require exact current `If-Match`; stale tags return 412 without mutation. | Concurrent/stale-precondition tests; GET may rotate ETag without changing content revision. |
| NFR-UX-001 | Loading, validation, retry, empty, expiry and delete states are explicit and keyboard/screen-reader accessible. | Playwright state coverage and accessibility review; conformance not yet verified. |

The stated upload/parser limits and AI timeout budgets are proposed defaults for joint approval, not measured capacity or performance guarantees. No benchmark or availability claim is established.

## Traceable acceptance scenarios

1. **AC-SRS-01 (FR-CV-001/002):** Valid text PDF and DOCX parse; user reviews extracted content before analysis. (QA-01)
2. **AC-SRS-02 (FR-CV-001):** Invalid signature, encrypted, corrupt, zero-text, scanned/no-OCR, unsupported or oversized file gets an actionable error and no analysis. (QA-02)
3. **AC-SRS-03 (FR-CV-002):** Sparse CV leaves absent facts unknown and allows corrections. (QA-03)
4. **AC-SRS-04 (FR-JOB-001):** Ambiguous or OR job requirements remain alternatives, with source excerpts and importance. (QA-04)
5. **AC-SRS-05 (FR-SKILL-002/BR-003):** A valid reference with semantically unrelated quote is not automatically marked supported. (QA-05)
6. **AC-SRS-06 (BR-004):** Missing evidence is labeled “Belum Ditemukan” / “Belum teridentifikasi pada CV,” never “tidak dikuasai.” (QA-06)
7. **AC-SRS-07 (BR-010):** Uncertain, negative or conflicting evidence prompts confirmation or remains `uncertain`. (QA-21)
8. **AC-SRS-08 (FR-CV-003/BR-009):** Unsupported suggestion/course ID/quote is rejected; no fabricated fact is shown. (QA-07)
9. **AC-SRS-09 (BR-014):** No learning-need confirmation means no course recommendation request/result. (QA-22)
10. **AC-SRS-10 (FR-COURSE-001/002/FR-PREF-001):** No permitted course or no eligible match shows the right empty state and never relaxes hard filters. (QA-10–12)
11. **AC-SRS-11 (FR-PRIV-001/FR-SESSION-001):** Refused consent prevents file processing; session deletion removes in-memory data; expiry blocks access. (QA-13, QA-14, QA-23)
12. **AC-SRS-12 (NFR-API-001):** Two concurrent mutations using the same ETag produce one valid update and one 412 precondition failure. (QA-16)
13. **AC-SRS-13 (NFR-SEC-001/BR-012):** Authorization binds token to session; prompt injection cannot change system behavior. (QA-08, QA-15)
14. **AC-SRS-14 (NFR-AI-001):** Provider timeout/invalid output preserves confirmed data and exposes safe retry/fallback behavior only under approved provider policy. (QA-24)
15. **AC-SRS-15 (NFR-UX-001):** Five-stage flow is operable on narrow screens with readable evidence cards, loading/error/empty/expiry/delete states. (QA-18, QA-19, QA-25)
16. **AC-SRS-16 (FR-SESSION-001):** An analysis completed after input revision changes or session deletion is discarded and never shown as current. (QA-23)
17. **AC-SRS-17 (FR-SESSION-001):** Session creation is non-idempotent and never automatically retried; duplicate UI submissions are blocked while pending, with an explicit user retry option. (QA-17)
18. **AC-SRS-18 (FR-SESSION-001/NFR-PRIV-002):** Deployment uses one process while sessions are in memory; restart loss and no cross-worker sharing are documented and enforced. (QA-20)
19. **AC-SRS-19 (FR-SKILL-001):** Unknown or ambiguous skill aliases remain visible and uncertain; no unsupported canonical mapping is forced. (QA-26)
20. **AC-SRS-20 (FR-COURSE-003/BR-015):** Learning-need IDs remain stable within the current analysis revision; all decisions are persisted via recommendations, stale/unknown IDs are rejected, and only willing-to-learn decisions return courses. (QA-27)
21. **AC-SRS-21 (NFR-API-001):** Deployment CORS allows only explicitly configured origins, methods, request headers and exposed response headers, including the development origin and required ETag access. (QA-28)
22. **AC-SRS-22 (FR-SESSION-001/NFR-API-001):** Effective expiry follows the minimum formula; GET activity may change ETag without changing content revision; mutations require exact current strong ETag. (QA-14, QA-29)

## Limits

These requirements describe intended behavior, not implementation evidence. Proposed upload/parser and AI timeout defaults await joint sign-off. Model/provider access and data-processing terms, course source permissions, deployment-specific trusted CORS origins and runtime performance remain pending verification or decision. See [Decision Log](../05-development/DECISION_LOG.md).

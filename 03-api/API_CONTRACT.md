# API Contract

**Version:** 0.2 (R0A.1)<br>
**Status:** `DRAFT — R1 CONTRACT REVIEW REQUIRED`; no endpoint is claimed implemented<br>
**Owner:** Aprizal (Backend); Khairul Anuar (Frontend consumer); QA owners<br>
**Purpose:** Contract-first session API for the anonymous MVP flow.<br>
**Requirements:** FR-CV-001/002, FR-JOB-001, FR-SKILL-001…003, FR-CV-003, FR-COURSE-001/002, FR-PRIV-001, FR-SESSION-001.<br>
**Related:** [OpenAPI draft](openapi-contract.yaml), [SRS](../01-product/SRS.md), [Architecture](../02-architecture/SYSTEM_ARCHITECTURE.md).

## Status and rules

All paths below are planned only. Review request/response shapes, sync/async behavior, upload limits, timeout budgets and error details with backend, frontend and QA at R1 before code or client generation. The YAML file is the machine-readable expression of this draft; update both files together.

Paths below include the full `/api/v1` prefix. JSON UTF-8 except CV upload multipart. All mutations except session creation use `If-Match: "rev-{revision}"`, including deletion; responses return `ETag` with the new/current revision when a representation is returned. A stale revision returns `409 revision_conflict` and current revision without overwriting. `Idempotency-Key` is required on analysis and recommendation POSTs; retain key/result only in the temporary session. Upload/confirmation `PUT /cv` replaces the CV/profile and must use the current revision. `DELETE` requires current revision and bearer authorization; after successful deletion a retry cannot authenticate and may receive `401`/`404`.

Session creation returns a UUID and a separate opaque bearer token once. Store the token securely in frontend memory/session storage according to reviewed frontend policy; never put it in URL, analytics, logs or screenshots. All other operations require `Authorization: Bearer {session_token}` and must verify both token and session ID. No user account is implied.

## Operations

| Method and path | Purpose | Success |
|---|---|---|
| `POST /api/v1/sessions` | Create anonymous temporary session | `201`; `session_id`, one-time `access_token`, `revision=0`, expiry, `created` state |
| `GET /api/v1/sessions/{session_id}` | Retrieve current state/profile/analysis/recommendations and poll analysis | `200`; current revision/state; `ETag` |
| `PUT /api/v1/sessions/{session_id}/cv` | Upload/parse CV (multipart) or confirm/correct extracted profile (JSON) | `200`; parsed confirmation data or accepted profile; increments revision |
| `POST /api/v1/sessions/{session_id}/analysis` | Start target/JD analysis; may return while in process | `202`; analysis ID and `analysis_processing`; poll session GET |
| `POST /api/v1/sessions/{session_id}/recommendations` | Filter/rank eligible courses for user-confirmed learning needs | `200`; available list or explicit empty state; increments revision |
| `DELETE /api/v1/sessions/{session_id}` | Delete session and temporary content | `204` |
| `GET /health` | Liveness only; no session token | `200` minimal status |

No separate job, course, account, or reference-data operation is part of this contract.

## Upload and profile confirmation

First `PUT /cv` request is `multipart/form-data`: `file` (PDF or DOCX), `consent=true`, and optional request metadata. Validate signature/container, size and extracted text; reject scanned/image-only PDF because OCR is excluded. The exact maximum file size is `PENDING_DECISION`. Successful parse returns extracted fields and stable evidence block IDs for review. It does not establish semantic truth.

Second `PUT /cv` uses `application/json` with `expected_revision` via `If-Match`, `confirmed_profile`, field-level confirmation/correction and removed field IDs. Fields must retain source refs where supported; user-added facts are explicitly marked user-provided. The canonical DTO and source offsets require R1 review.

## Analysis request and response

Request includes `target_title`, exact `job_description`, optional locale and `If-Match`. Alternative requirement wording is preserved by extraction, not pre-normalized by client. User JD is the only approved MVP source. A request without a non-empty JD returns `422 job_description_required`; no job reference is invented.

Analysis response has `analysis_id`, state, `requirements[]`, `evidence_mappings[]`, `development_priorities[]`, `cv_suggestions[]`, limitations and revision. Evidence mapping has requirement ID, existing evidence IDs, exact quotes, status enum, requirement importance, action and explanation. Backend finalizes status/action/priority. `supported` requires source validation and semantic review policy; valid references alone are insufficient. `not_found` means not located in this CV.

## Recommendation request and response

Request must name user-confirmed `learning_need_ids`, per-session preferences and mandatory flags. It must not recommend courses for every absent CV skill automatically. Response state is `needs_confirmation`, `catalog_unavailable`, `no_eligible_course`, or `available`, with zero or more catalog-backed cards and applied filter explanations. Every card resolves to a database course ID with verified title/provider/official URL/skill coverage/difficulty/language/access price/duration/prerequisites and verification metadata. Unknown values are shown as unknown; a hard filter excludes missing metadata. No numeric rank score is presented as probability or user capability.

## Session state and revisions

States: `created`, `awaiting_cv`, `cv_processing`, `awaiting_cv_confirmation`, `cv_confirmed`, `awaiting_target`, `analysis_processing`, `analysis_ready`, `recommendations_ready`, `expired`, `deleted`. `expired` and `deleted` are terminal internal states; GET does not return their data and instead returns `404`. `GET` otherwise returns state plus available completed artifacts; in-flight analysis may be polled. Creation starts at revision 0. Every accepted mutation, including accepted analysis/recommendation requests and CV/profile changes, advances revision; completion of background work does not advance it separately. Analysis is bound to the input revision at request time: if CV/JD/target inputs change while it runs, discard that result as stale and do not show it as current. A CV/profile change invalidates prior analysis and recommendations; a new analysis invalidates prior recommendations. A completed recommendation response replaces the prior recommendation result. `If-Match` mismatch returns `409` with current revision; client refetches and asks user to resolve, never silently overwrite. Deletion/expiry removes the session; in-flight work must check session existence before publishing a result and must never recreate deleted data. These stale-result rules are safety requirements; exact scheduling and concurrency mechanics remain R1 implementation detail.

Expiry is 60 minutes inactivity or four hours absolute. Session is process-local; single-worker constraint applies. A process restart loses sessions. Explicit deletion invalidates token and clears all in-memory CV/JD/profile/results. Precise disk-spool cleanup must be decided before implementation.

## Synthetic JSON examples

All values below are synthetic examples for the draft contract; they are not user data or implemented responses.

Create-session response:

```json
{
  "session_id": "8b3e8bb1-6d6a-4f8a-9a43-76c37f227d12",
  "access_token": "example-only-not-a-real-session-secret",
  "revision": 0,
  "state": "created",
  "expires_at": "2026-12-02T10:00:00Z"
}
```

Analysis request, retaining a job-description alternative:

```json
{
  "target_title": "Junior Data Analyst",
  "job_description": "Experience with Power BI or Tableau is preferred.",
  "locale": "id-ID"
}
```

Analysis mapping response fragment:

```json
{
  "analysis_id": "3c1aa5c4-5236-4937-9028-99bd1b6f0ac8",
  "state": "analysis_ready",
  "requirements": [
    {
      "requirement_id": "req-01",
      "text": "Power BI or Tableau",
      "source_quote": "Power BI or Tableau is preferred",
      "importance": "preferred",
      "alternative_group_id": "alt-01",
      "alternative_logic": "or",
      "evidence_refs": ["jd-01"]
    }
  ],
  "evidence_mappings": [
    {
      "requirement_id": "req-01",
      "evidence_refs": [],
      "validated_quotes": [],
      "status": "not_found",
      "importance": "preferred",
      "action": "clarify",
      "rationale": "Contoh ini belum menemukan bukti pada CV; hal ini tidak menyatakan pengguna tidak memiliki keterampilan tersebut."
    }
  ],
  "development_priorities": [],
  "cv_suggestions": [],
  "limitations": ["Contoh sintetik untuk dokumentasi; bukan analisis pengguna."]
}
```

Honest no-catalog response:

```json
{
  "state": "catalog_unavailable",
  "courses": [],
  "applied_constraints": [],
  "message": "Katalog kursus terverifikasi belum tersedia. Anda tetap dapat meninjau prioritas belajar dan memilih sumber belajar secara mandiri."
}
```

## Errors and recovery

Error shape: `{ "error": { "code": "...", "message": "Indonesian safe message", "request_id": "...", "retryable": false, "details": {} } }`. Details must not contain PII, source text, prompts or provider responses.

| HTTP | Code | Client action |
|---|---|---|
| 400 | `invalid_request` | Show field errors; preserve user input |
| 401 | `invalid_or_expired_session_token` | Explain session expired/invalid; offer restart |
| 403 | `consent_required` | Do not process; explain purpose and let user decide |
| 404 | `session_not_found` | Offer new session; do not imply recoverable history |
| 409 | `revision_conflict` | Refetch; require user resolution before resubmission |
| 413 | `file_too_large` | Show configured limit only when approved; let user choose another file |
| 415 | `unsupported_document` | Explain PDF/DOCX text requirement |
| 422 | `document_unreadable`, `job_description_required`, `invalid_learning_need` | Provide actionable correction/reupload |
| 429 | `rate_limited` | Respect `Retry-After`; do not loop automatically |
| 502/503 | `ai_unavailable`, `catalog_unavailable` | Preserve confirmed data; offer bounded retry or clear empty state |
| 504 | `processing_timeout` | Poll safe state or allow user-controlled retry with same idempotency key |

Unexpected `5xx` uses a generic safe message and request ID. Error status mapping and exact detail schema require R1 review.

## Retry, timeout, CORS and caching

- `GET` may be retried with bounded backoff; honor `Retry-After`.
- `PUT /cv` can be retried with same request body and same `If-Match`; a completed prior update may cause a revision conflict, then client reads current state.
- `POST /analysis` and `/recommendations` require `Idempotency-Key`; same key and same payload returns the original operation result. Different payload with same key returns 409.
- Do not automatically retry `401`, `403`, `409`, `413`, `415` or validation `422`.
- Connect/read/provider timeout values are `PENDING_DECISION`; clients need a finite timeout, preserve state and show retry only for retryable errors. No unbounded retry.
- CORS allowlist is configured by environment for known frontend origins; do not use `*` with credentials. Allow required methods and headers (`Authorization`, `If-Match`, `Idempotency-Key`, `Content-Type`) and expose `ETag`, `Retry-After`, `X-Request-ID`.
- Session responses use `Cache-Control: no-store`; never cache token-bearing responses in shared proxies.

## Session state transitions (draft)

`created → awaiting_cv → cv_processing → awaiting_cv_confirmation → cv_confirmed → awaiting_target → analysis_processing → analysis_ready → recommendations_ready`. Upload failure returns to `awaiting_cv`; profile correction remains `awaiting_cv_confirmation` until confirmed; analysis failure returns to `awaiting_target` or retains the last valid input for a user-controlled retry. Preference/learning-need changes invalidate recommendation results and return the display to `analysis_ready`. Expiry can occur from any active state; deletion can occur from any authorized active state. `expired` and `deleted` are terminal and inaccessible. Exact intermediate state transitions and whether upload/analysis are synchronous or asynchronous remain R1 review items.

## Draft limitations

Contract is not implemented, reviewed or generated from code. Exact OpenAPI `If-Match` syntax, consent copy/version, confirmation DTO, cancellation semantics, polling cadence, error codes, timeout budgets and upload size require R1 contract review. CORS origins, model/provider terms and course catalog remain unverified. See [Decision Log](../05-development/DECISION_LOG.md).

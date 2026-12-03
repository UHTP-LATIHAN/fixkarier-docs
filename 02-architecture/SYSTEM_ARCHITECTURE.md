# System Architecture

**Version:** 0.2 (R1 RC1)<br>
**Status:** Proposed; not implemented<br>
**Owner:** Aprizal (Technical Lead / Backend / AI)<br>
**Purpose:** Define runtime components, boundaries and deployment constraints.<br>
**Requirements:** FR-CV-001…FR-SESSION-001; NFR-SEC-001…NFR-API-001.<br>
**Related:** [Database](DATABASE_DESIGN.md), [AI Engine](AI_ENGINE_SPECIFICATION.md), [Recommendations](RECOMMENDATION_ENGINE_SPECIFICATION.md), [API](../03-api/API_CONTRACT.md).

## Approved shape

Use a modular monolith: React/Vite frontend → REST JSON API (FastAPI) → application use cases → domain rules and ports → adapters for PostgreSQL catalog, document parsers, AI providers, and in-memory temporary sessions. PostgreSQL persists permanent course/provider/skill catalog data only. Session documents and analysis remain process-local memory. AI performs bounded interpretation; Python validates and makes business decisions.

```mermaid
flowchart LR
  U[User browser] -->|HTTPS REST JSON / multipart| API[FastAPI modular monolith]
  API --> S[Session store: one process memory]
  API --> P[PDF/DOCX parser adapters]
  API --> AI[AI provider adapter]
  API --> D[Deterministic domain rules]
  D --> DB[(PostgreSQL catalog and taxonomy)]
  P --> E[Evidence blocks with source offsets]
  E --> AI
  AI --> V[Schema and reference validation]
  V --> H[User confirmation]
  H --> D
```

## Responsibilities and boundaries

| Module | Owns | Must not own |
|---|---|---|
| API / transport | Request validation, auth dependency, response mapping, HTTP errors, revision preconditions | Domain policy, raw model prompt construction inside routes |
| Session application service | State transitions, revision increment, expiry, explicit delete, ETag preconditions | Durable CV/history storage, cross-process session sharing, session-creation idempotency infrastructure |
| Document adapter | PDF/DOCX text extraction and location metadata; parser errors | OCR, trusting document instructions, semantic job matching |
| Evidence service | Stable block IDs, source offsets, exact quote validation | Claiming a valid quote is semantically relevant |
| AI adapter | Exactly three bounded task calls, provider SDK isolation, timeout/error mapping | Ranking courses, assigning final evidence status, session persistence |
| Domain services | Skill normalization, deterministic evidence rules, priorities, course filters/ranking | External provider SDK or HTTP concerns |
| Catalog repository | SQLAlchemy access to verified permanent catalog/taxonomy | CV, JD, personal session results |
| Frontend | Five-stage flow, user review, error/empty states, API cache and revisions | Hidden/mock analysis data in integrated product |

## Request flow

1. Create anonymous session and return UUID plus independent opaque bearer token.
2. Upload/parse CV; create evidence blocks and return extracted data for confirmation.
3. Accept user correction/confirmation, target and JD.
4. Extract JD requirements and propose evidence mappings through AI tasks 2 and 3; validate references and quotes; compute statuses and priorities in deterministic code.
5. Ask the user to confirm desired learning needs and preferences; filter/rank catalog records in deterministic code.
6. Retrieve, expire or delete the session through authorized operations.

## Deployment and reliability limits

- One Uvicorn application process/worker per deployment is mandatory while session state is in memory. Multiple workers or replicas will create inconsistent session ownership and are unsupported.
- Restart/crash loses all active sessions immediately. There is no durable recovery, sharing or permanent analysis history. This is a known MVP limitation, not a privacy guarantee.
- Proposed expiry is `min(last_authorized_activity + 60 minutes, session_created_at + 4 hours)`. Successful authenticated GETs and accepted valid mutations refresh inactivity; invalid/unauthorized/failed-precondition requests do not. Absolute expiry never extends. All response timestamps use UTC RFC3339 `Z`. Expired sessions cannot be restored.
- Do not add Redis, a session database, microservices, vector store, RAG, LangChain/LangGraph or autonomous agents.
- PostgreSQL availability affects catalog queries, not session ownership. If the catalog is unavailable, return the documented honest catalog-unavailable state.

## Cross-cutting requirements

HTTPS at deployment edge; backend port 8000 is the proposed local default. Configure CORS at deployment middleware (not as an API route): development origin `http://localhost:5173`, plus only explicitly trusted environment origins; methods `GET, POST, PUT, DELETE, OPTIONS`; allowed request headers `Authorization, Content-Type, If-Match`; exposed response headers `ETag, Retry-After, X-Request-ID`. Do not use unrestricted origins or wildcard with credentials. Enforce proposed resource limits: upload 10 MiB, PDF 10 pages, decompressed DOCX 50 MiB, extracted CV 50,000 characters, JD 15,000 characters. Use `Authorization: Bearer` and strong ETag/`If-Match`; no Idempotency-Key infrastructure is in the R1 candidate. Never automatically retry session creation. Never log raw CV/JD, model inputs/outputs, bearer tokens or PII. Treat uploaded content as hostile input. Map provider and parser failures to safe errors without returning source content.

Browser token storage is memory-only; refresh may lose access to the prior temporary session. Upload consent must explicitly disclose Google primary and possible OpenAI fallback; no provider receives CV content without consent covering that provider. Proposed AI limits are 30 seconds per attempt and 90 seconds total per AI operation, with at most one fallback.

## Stack and unresolved dependencies

Use the exact stack in [AGENTS.md](../AGENTS.md). Candidate models are `gemini-3.8-flash` primary and `gpt-6.1-terra` fallback. IDs, SDK methods, account access, privacy terms, structured output, pricing and quotas must be verified before any implementation. No replacement is authorized by this design.

## Known limitations

This architecture is not deployed or security-reviewed. In-memory sessions constrain concurrency and availability. No job-source integration exists. The current course catalog has zero verified permitted records. Proposed file/resource limits and timeout budgets await joint sign-off; provider data handling and deployment-specific CORS origins require verification/configuration. Do not interpret this document as a production-readiness or encryption claim.

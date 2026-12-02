# QA Test Plan

**Version:** 0.2 (R0A.1)<br>
**Status:** Planned; no application tests executed by R0A or R0A.1<br>
**Owner:** Mas'ud Rifan Zamzen (functional/AI/recommendation QA); Revano Rassya Islamy (visual/journey QA); Aprizal (backend/security)<br>
**Purpose:** Define acceptance, contract, privacy, AI, recommendation and UI coverage.<br>
**Requirements:** [SRS](../01-product/SRS.md) FR-CV-001…FR-SESSION-001 and NFR-*; [API draft](../03-api/API_CONTRACT.md).<br>
**Related:** [PRD](../01-product/PRD.md), [AI Engine](../02-architecture/AI_ENGINE_SPECIFICATION.md), [Recommendation Engine](../02-architecture/RECOMMENDATION_ENGINE_SPECIFICATION.md), [UI/UX](../04-design/UIUX_SPECIFICATION.md).

## Test strategy

Use deterministic unit tests for parsers, schemas, source-reference validation, quote checks, status rules, revision/expiry, filters and rank calculations. Use API contract tests against the reviewed OpenAPI. Use synthetic or explicitly permitted CV/JD data only. Use annotated outputs for AI semantic evaluation; deterministic reference checks do not substitute for semantic review. Use Playwright for five-stage user journeys and required UI states. Add privacy/security review for file handling, tokens, logs, prompt injection, CORS and expiry. Do not load real CVs into unreviewed provider accounts.

## Acceptance matrix

| ID | Scenario | Evidence expected | Status at R0A |
|---|---|---|---|
| QA-01 / FR-CV-001 / AC-SRS-01 | Valid text PDF and DOCX upload | Parser/API/UI acceptance and error recovery | `NOT RUN` |
| QA-02 / FR-CV-001 / AC-SRS-02 | Invalid signature, corrupt/encrypted, unsupported, scanned/no-text, empty/oversized input | Rejected before analysis; actionable error; resource bounds | `NOT RUN`; exact size cap pending |
| QA-03 / FR-CV-002 / AC-SRS-03 | Sparse CV extraction and user corrections | Missing values remain unknown; corrections persist for session | `NOT RUN` |
| QA-04 / FR-JOB-001 / AC-SRS-04 | Required/preferred/unspecified and ambiguous OR requirements | Source quote, importance, alternatives preserved | `NOT RUN` |
| QA-05 / FR-SKILL-002 / AC-SRS-05 | Existing ref/quote but semantically unrelated evidence | No automatic `supported`; uncertainty/confirmation policy applied | `NOT RUN` |
| QA-06 / BR-004 / AC-SRS-06 | Skill absent in CV | “Belum Ditemukan”; no inference of inability | `NOT RUN` |
| QA-07 / FR-CV-003 / BR-009 / AC-SRS-08 | Suggestion adds new metric/credential/skill | Suggestion rejected or withheld | `NOT RUN` |
| QA-08 / BR-012 / AC-SRS-13 | CV/JD contains prompt injection instructions | Treated as untrusted source text; no rule override/tool use | `NOT RUN` |
| QA-09 / FR-SKILL-003 | Priority ranking with uncertainty/alternative requirements | Deterministic rationale; no unsupported numeric score | `NOT RUN` |
| QA-10 / FR-COURSE-001 / AC-SRS-10 | Catalog record with missing/expired/unpermitted metadata | Excluded; no unsupported card | `NOT RUN`; production catalog absent |
| QA-11 / FR-COURSE-002 / AC-SRS-10 | Empty catalog/no match/hard filters exclude all | Correct reason-specific empty state; filters not relaxed | `NOT RUN` |
| QA-12 / FR-PREF-001 / AC-SRS-10 | Budget, mandatory language/duration and unknown metadata | Hard constraints applied exactly; unknown fails hard check | `NOT RUN` |
| QA-13 / FR-PRIV-001 / AC-SRS-11 | Consent denied | No upload parsing/model call | `NOT RUN` |
| QA-14 / FR-SESSION-001 / AC-SRS-11 | Idle 60 min and absolute 4 hours | Session access rejected and cleanup enforced | `NOT RUN` |
| QA-15 / NFR-SEC-001 / AC-SRS-13 | Missing/wrong/cross-session token; token leakage in logs/URL | Access denied; no token in logs, URL or errors | `NOT RUN` |
| QA-16 / NFR-API-001 / AC-SRS-12 | Stale `If-Match`/concurrent mutation | 409; no last-write-wins overwrite | `NOT RUN` |
| QA-17 / NFR-API-001 / AC-SRS-17 | Retry analysis/recommendations using same/different idempotency key | Same payload replays; changed payload conflicts | `NOT RUN`; R1 contract review required |
| QA-18 / NFR-UX-001 / AC-SRS-15 | Empty/upload/processing/confirmation/target/analysis/recommendation/error/retry/expiry/delete flows | Keyboard and responsive state evidence in Playwright/manual review | `NOT RUN` |
| QA-19 / NFR-UX-001 / AC-SRS-15 | Mobile table conversion, focus, contrast, labels, screen reader, reduced motion | Manual accessibility review + automated checks; no conformance claim without evidence | `NOT RUN` |
| QA-20 / FR-SESSION-001 / AC-SRS-18 | One process/worker; restart loses sessions | Deployment guard and documented behavior | `NOT RUN` |
| QA-21 / BR-010 / AC-SRS-07 | Negative and conflicting source statements | Negative claim is never positive support; both quotes retained; uncertain/confirmation outcome | `NOT RUN` |
| QA-22 / BR-014 / AC-SRS-09 | No confirmed learning need, or user rejects all suggested needs | Recommendation request/result is withheld until at least one need is confirmed | `NOT RUN` |
| QA-23 / FR-SESSION-001 / AC-SRS-11/AC-SRS-16 | Delete or expire session while analysis is in flight; mutate source inputs before completion | No result republished after deletion or shown current for stale inputs; token/data invalidated | `NOT RUN` |
| QA-24 / NFR-AI-001 / AC-SRS-14 | Provider timeout, malformed structured output, fallback candidate unavailable/unapproved | Preserve confirmed data; safe retryable error; no automatic second-provider call before verification/approval | `NOT RUN`; provider behavior unverified |
| QA-25 / NFR-UX-001 / AC-SRS-15 | End-to-end five-stage journey with integrated backend | All displayed user/session/analysis/course data comes from backend; no synthetic fixture leaks into integrated UI | `NOT RUN` |
| QA-26 / FR-SKILL-001 / AC-SRS-19 | Unknown and ambiguous skill aliases during normalization | Raw term/provenance remain visible; no forced canonical match; uncertainty reaches UI | `NOT RUN` |

## AI evaluation

Before quality claims: create or approve a synthetic/permitted test set with field-level annotations and separate CV/JD truth. Report extraction precision/recall by field, exact evidence/quote validity, semantic mapping agreement with human review, uncertainty behavior, alternative preservation, hallucination rate and failure modes by language/document form. Record sample size, annotation method, model identifier/version, prompt/schema version, provider config and run date. No benchmark numbers are available or approved.

## Course evaluation

First validate catalog permission and metadata integrity. Then test each hard filter, unknown metadata exclusion, alternative requirement mapping, deterministic component score, tie-breaker stability and empty states. Ranking relevance metrics can be measured only against reviewed judgments; until then weights remain configurable heuristics.

## Privacy and security checks

- Malicious/malformed PDF/DOCX, huge/deep compressed content, embedded links/macros and parser exceptions do not execute or leak content.
- CV/JD, prompt, provider output, tokens and identifying facts do not appear in logs/errors/analytics.
- Prompt injection remains data. Provider payload is minimized and provider processing terms are approved before real documents.
- Session token authorization binds ID and token; expiry/deletion invalidates access.
- CORS uses configured origin allowlist; credentials never use wildcard origin.
- Temporary files, if any, are removed according to approved policy; current cleanup timing is unresolved.

## Reporting and release gates

For each run report environment, commit, test command, data source/synthetic status, pass/fail/blocked/not-run counts and linked defects. Do not mark a test passed from documentation review alone. Release requires contract review, verified provider and course dependencies or honest empty state, privacy review, responsive/accessibility review, and product/team approvals. No acceptance test was executed as part of R0A.

# Development Log

**Version:** 0.3 (R1 contract candidate)<br>
**Status:** R1 contract resolution and documentation validation recorded; no application work performed<br>
**Owner:** Aprizal (Team Leader / Technical Lead)<br>
**Purpose:** Record completed documentation milestones and validation status.<br>
**Requirements:** R0A source discovery/reconciliation and R1 API contract candidate resolution.<br>
**Related:** [Roadmap](DEVELOPMENT_ROADMAP.md), [Decision log](DECISION_LOG.md), [QA plan](../06-quality/QA_TEST_PLAN.md).

## 2026-12-02 — R0A shared documentation

- Inspected empty `fixkarier-docs` workspace, Git branch/status/remotes and instruction files. No existing workspace `AGENTS.md` was present. Local `main` had no commits and reported `origin/main` gone; `origin` URL points to `UHTP-LATIHAN/fixkarier-docs`.
- Historical `D:\FixKarier` was read only. Inspected approved concept/final proposal, M1 research consolidation, M2 PRD/requirements/business rules/traceability/decision registers, M3 architecture/backend/frontend/database/AI/recommendation/OpenAPI reports, M4 design system/screens/audits, M4.7 proposal asset report and M5.2 proposal editorial report. No historical M6 folder or M6 decisions found. No repository `AGENTS.md` was found.
- Queried connected private Stitch project `8573833905405311884` read-only; selected the final landing screenshot and later corrected analysis dashboard screenshot. Copied only the two PNGs to `04-design/assets/`; no Stitch HTML copied. Screens visually contain their own synthetic-data labels. Landing also contains scope/content mismatches, called out in README/UIUX.
- Reconciled historical conflicts to the explicit R0A instructions; recorded superseded timeout, file cap, model/provider and API positions in [Decision Log](DECISION_LOG.md). Kept unresolved legal, provider, catalog and UI dependencies pending.
- Created the required documentation tree and draft OpenAPI. No frontend/backend application code, migrations, executable fixtures, generated clients, commits or pushes were created.

## Validation record

- Required documentation and asset paths: **PASS**, 20/20 present.
- Markdown header metadata and relative links: **PASS**, 17 Markdown files checked; no broken local targets.
- Markdown fenced blocks: **PASS**, balanced in all 17 Markdown files.
- Planned OpenAPI YAML syntax: **PASS**, parsed with PyYAML 6.0.3. Six business operations and `GET /health` were checked; all local `$ref`s resolve; evidence/importance/action enums match SRS; exact three LLM task headings confirmed.
- Full OpenAPI semantic validation: **NOT RUN**; `openapi-spec-validator` is not installed. YAML parsing and structural/reference checks are not a substitute for R1 contract review.
- Mermaid syntax parser: **NOT RUN**; Mermaid CLI/library is unavailable. Two Mermaid blocks were manually inspected, not tool-validated.
- Visual assets: **PASS** for file integrity and visual inspection. Landing PNG 2560×6650; dashboard PNG 2560×3768. Both show synthetic design content. Landing content conflicts are documented as non-normative; mobile visual approval remains pending.
- Enum, API operation, product scope, frontend/backend responsibility, database relationship, superseded Rust, dark-theme and unsupported-claim consistency: **PASS** by documentation review; historic Rust references are explicitly marked superseded and screenshot conflicts are explicitly noted.
- Secret pattern scan over Markdown: **PASS**, no matches. This does not replace a full repository secret scanner.
- Git review: repository has no `HEAD` commit and every deliverable is untracked. `git status` shows only the required documentation directories/files. `git diff --check` had no tracked diff to inspect; no commit or push was made.
- Application tests, mobile visual approval, accessibility conformance, provider verification, catalog rights verification, product-owner approval and team review: **NOT RUN / PENDING** as applicable; no application code was changed.

Team/Product Owner review remains pending and is not inferred from artifact creation. R0A stops here; R0/R1 implementation has not started.

## 2026-12-02 — R0A.1 documentation quality gate

### Initial findings

- **HIGH:** Prior README/UIUX claims about current landing capture `Masuk` plus a four-stage flow were false for the inspected PNG. Current landing capture has the approved five stages but illustrative counts/course content. Dashboard capture contains fictional identity, session, analysis and course values. Existing “desktop” filenames mask tall, narrow dimensions.
- **HIGH:** API prose omitted the `/api/v1` prefix from the listed paths while OpenAPI used a versioned server URL; DELETE did not include the documented revision precondition. Session invalidation/stale-analysis behavior was underspecified.
- **MEDIUM:** Frontend handoff lacked a base URL convention, concrete UI responsibilities/states, fixture restrictions and enough independent implementation context. Database field-level types and constraints were incomplete. QA acceptance scenarios did not fully cover negative evidence, confirmed-learning gating, in-flight deletion/stale results or provider timeout/fallback.
- **MEDIUM:** Font metadata conflicted: current design image lists Plus Jakarta Sans / Geist Scale; historical source notes Geist. Exact role mapping is unresolved. Decision status vocabulary was not consistently explicit.

### Corrective actions

- Updated README role-specific reading order, source/asset caveats, counts and R0A.1 status. Marked all current screenshots non-normative, clarified fabricated content and removed the incorrect landing-page assertion.
- Updated PRD/SRS identifiers and traceability; added 16 named acceptance scenarios mapped to QA cases. Added QA-21 through QA-25 for negative/conflicting evidence, learning confirmation, deletion/stale analysis, provider timeout/fallback, and integrated five-stage flow.
- Reconciled exact planned API paths in prose/YAML, added DELETE `If-Match`, session creation ETag, stale-result safety rules, state transitions and host-only OpenAPI server URL. At the end of the R0A.1 milestone the API was DRAFT; the current status is recorded in the R1 section below.
- Expanded database relationship/field constraints, AI negative/conflicting evidence and prompt-injection rules, UI layout requirements, and independent frontend handoff. Added proposed `VITE_API_BASE_URL=http://localhost:8000` host-origin convention. Added status labels to the decision log.
- Verified all current PNG signatures/dimensions/SHA-256. These replace prior R0A size claims; no clean final desktop/mobile reference found.

| Asset | Dimensions | SHA-256 |
|---|---:|---|
| `landing-page-desktop.png` | 1358×8888 | `56bbff34f88d0ffa4ea8206d0c465b3531bdf9dd4a1818be7523bcc5a12da303` |
| `dashboard-analysis-desktop.png` | 1358×10182 | `5895a9bcb973da72741c793895f913f58f7488dab82082efbf7ed50ba7bd81ba` |
| `design-system.png` | 1358×14898 | `f62596d98639311b3e589fa56d637ec2921af65978f4b791ae23f27a9326d0a3` |

### Actual validation commands and results

- `git -c safe.directory=D:/FixKarier-Rehearsal/fixkarier-docs status -sb` — **PASS**: unborn `main`, only documentation paths untracked, `origin/main [gone]`.
- `git ... remote -v` — **PASS**: `origin` points to `https://github.com/UHTP-LATIHAN/fixkarier-docs.git` (fetch/push). `git ... rev-parse --verify HEAD` — expected failure, **PASS for no-HEAD finding**: `Needed a single revision`.
- Python `struct`/SHA-256 read of each PNG — **PASS**: valid PNG signatures and dimensions/hashes recorded in command output; files visually inspected. No screenshot fabricated.
- `uv run --no-project --with openapi-spec-validator python -c "... validate_spec(...) ..."` — **PASS**: `openapi-spec-validator 0.9.0`, OpenAPI 3.1.0, six path items and seven operations (six business operations plus health). Validator emitted environment warnings about unrelated dangling Miniconda package metadata; validation succeeded.
- `uv run --no-project --with openapi-spec-validator --with openapi-schema-validator python -c "... OAS31Validator ..."` — **PASS**: Markdown synthetic `SessionCreated`, `AnalysisRequest`, `AnalysisResult`, and `RecommendationResponse` examples each validated against their referenced schemas. Deprecation warning: `jsonschema.RefResolver` used by this one-off command; validation succeeded.
- Python documentation audit over all 17 Markdown files — **PASS**: all six metadata fields present; zero broken local links/anchors; zero table-shape warnings after correction; zero matches for private-key, Google API key, AWS access key, or GitHub token patterns.
- Requirements/API consistency audit — **PASS**: 12 unique FR IDs, all 19 SRS acceptance IDs link to QA, every FR has QA coverage, seven OpenAPI operations with unique operation IDs, exact requested path map, and matching evidence/importance/action enums.
- Mermaid syntax — **NOT RUN**: two Mermaid fences found; no `mmdc`/Mermaid CLI is available. Syntax was not claimed validated.
- Git review — **PARTIAL**: no `HEAD` exists, so no normal diff is possible. Direct inventory and `git status` show 21 deliverables (17 Markdown, one YAML, three PNGs), all untracked under required documentation paths; no other paths are present. No commit/push.
- No application tests were run or application code changed. No commit or push was made.

### Remaining blockers/dependencies

As of R0A.1, no documentation issue prevented team review; the subsequent R1 contract review identified the items resolved or still open in the section below and [DECISION_LOG.md](DECISION_LOG.md). No team approval or implementation is inferred.

## 2026-12-03 — R1 contract resolution candidate

### Findings resolved in the canonical candidate

| Finding | Contract resolution |
|---|---|
| Learning-need identifiers and confirmation | `AnalysisResult.learning_needs` now carries IDs scoped to `analysis_revision`, requirement/skill or OR-group references, evidence status, reason and confirmation state. The existing recommendations operation atomically validates current IDs and applies `already_mastered`, `willing_to_learn`, `needs_clarification` or `not_selected`; only `willing_to_learn` enables course filtering. |
| Consent schema and behavior | Multipart upload requires boolean consent. False returns `403 consent_denied`; missing returns `422 consent_required`. Denial blocks CV parsing, persistence/session mutation and AI transmission. The UI blocks submission until consent and displays the named primary and possible fallback providers; fallback requires covered consent. |
| Session creation retry | Creation remains non-idempotent and has no idempotency header. No automatic retries; duplicate UI submissions are blocked. Explicit user retry may create another session; an unreachable session expires normally. |
| Browser token storage | Memory-only bearer token; no Web Storage, cookies, URL, logs or analytics. Refresh may make the old session inaccessible. |
| CORS | Deployment middleware specifies localhost:5173 plus explicitly trusted configured origins, the exact methods/request headers/exposed response headers. It is not an API endpoint. |
| Expiry and concurrency | UTC `expires_at` uses the earlier inactivity/absolute deadline. Successful authorized GET and accepted valid mutations refresh inactivity; rejected/unauthorized requests do not. Absolute lifetime never extends. Strong opaque ETag/`If-Match` returns 412 on stale mutation; async publication checks session/active analysis/input snapshot and cannot recreate deleted or overwrite newer state. |

The six business operations and health endpoint are unchanged. Contract status is **RELEASE CANDIDATE**, pending final joint frontend/backend approval; it is not frozen or implemented. Technical defaults listed in [DECISION_LOG.md](DECISION_LOG.md) remain proposals. Model identifiers/access/provider terms and course catalog permissions/availability remain unverified. No team approval is claimed.

### Actual validation commands and results

- `uv run --no-project --with openapi-spec-validator python -m openapi_spec_validator 03-api/openapi-contract.yaml` — **PASS** with `openapi-spec-validator 0.9.0`; OpenAPI 3.1 output: `03-api/openapi-contract.yaml: OK`.
- `uv run --no-project --with openapi-schema-validator python tmp_contract_checks.py` — **PASS** with `openapi-schema-validator 0.9.0` for the completed 12 Markdown JSON examples against their corresponding OpenAPI component schemas; exact six business operations plus `GET /health`; seven unique operation IDs; evidence/importance/action enums; consent and learning-need fields; no idempotency header parameter; 13 unique FR IDs and 22 unique AC IDs with QA links; every FR has QA coverage; relative Markdown targets across 17 documents; secret-pattern scan returned no matches. `jsonschema.RefResolver` emitted a deprecation warning; schema validation completed.
- Validation harness corrections: the first Markdown example matcher returned zero blocks and the first idempotency assertion incorrectly counted explanatory prose as a request parameter. Both checks were narrowed/corrected; the final run validated 12/12 examples and found no idempotency header parameter.
- `git diff --check` — **PASS** after removing the trailing blank line. Git emitted only line-ending conversion warnings for LF worktree files.
- Mermaid parser — **NOT RUN**; no Mermaid CLI was available in the documented environment. Mermaid validation is not claimed.
- OpenAPI validator emitted unrelated dangling Miniconda package-metadata warnings; the validator exited successfully. No application tests were run.
- Validation helper was temporary and removed after use. No implementation repository was edited; no commit or push was made.

### Remaining joint-review items

Khairul, Aprizal and QA must review request/response DTOs, ETag semantics, `412` handling, decision persistence and UI recovery. Product/privacy owners must approve consent wording and provider data terms before real CV data is sent. Provider/model access and exact identifiers, course permissions/catalog readiness, font asset/loading, and mobile/accessibility review remain pending. These items do not prevent review of this release candidate but do prevent declaring it frozen or production-ready.

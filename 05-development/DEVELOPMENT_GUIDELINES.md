# Development Guidelines

**Version:** 0.3 (R1 auth amendment)<br>
**Status:** Product Owner-approved decisions recorded; team review and implementation pending<br>
**Owner:** Aprizal (Technical Lead)<br>
**Purpose:** Shared implementation workflow across documentation, backend and frontend repositories.<br>
**Requirements:** All product and API requirements.<br>
**Related:** [AGENTS](../AGENTS.md), [Roadmap](DEVELOPMENT_ROADMAP.md), [Decision log](DECISION_LOG.md), [QA plan](../06-quality/QA_TEST_PLAN.md).

## Repository and role ownership

| Person | Primary ownership |
|---|---|
| Aprizal | Team Leader, Technical Lead, Python backend, AI, database/data engineering, integration |
| Khairul Anuar | Landing/dashboard frontend, API integration, responsive implementation |
| Revano Rassya Islamy | UI/UX, visual QA, user-journey testing, live-demo operator |
| Mas'ud Rifan Zamzen | UI/UX, functional QA, AI/recommendation testing, live-demo operator |
| Presenters | Aprizal and/or Khairul Anuar |

Write documentation only in `fixkarier-docs`; backend code belongs in `fixkarier-backend`; frontend code belongs in `fixkarier-frontend`. `D:\FixKarier` is read-only. The official competition repository is separate from the rehearsal repositories.

Each implementation repository owns its local `AGENTS.md` and setup instructions. They must link to this canonical repository and name the exact shared-documentation version/contract revision they consume. Do not copy the API contract into implementation repositories as an independently maintained specification.

## Workflow

1. Read `AGENTS.md`, PRD/SRS and the role-specific contract/design docs.
2. Confirm requirement ID, acceptance condition, dependency and owning repository.
3. Check `DECISION_LOG.md`; obtain a product decision for any ambiguous behavior before implementing it.
4. Review API contract changes with frontend, backend and QA; update prose and OpenAPI together before implementing either side.
5. Keep changes focused; use Python typing/Pydantic boundaries and typed TypeScript DTOs; keep deterministic rules outside transport/UI layers.
6. Review changes for privacy, error/empty states, accessibility and requirement traceability.
7. Run the target repository's documented checks and report exact commands/results; tests are required for implementation changes.

## Code and design principles

Use SOLID where it reduces coupling, and KISS/DRY/YAGNI to avoid speculative infrastructure. Keep backend as a modular monolith. Separate domain rules, application services, adapters and API transport. Use async I/O only where supported by the approved SDK/driver. Keep API models explicit and versioned. In the frontend, use composable accessible components, semantic tokens and responsive layouts; avoid one-off style values where a system token applies.

Python: Ruff format/lint, Pytest, SQLAlchemy 2.x typing, Alembic only for permanent catalog schema. TypeScript: strict mode, small typed modules, TanStack Query for server state, Playwright for user journeys. Use the exact pinned versions established during R1 implementation planning; this documentation does not invent version numbers.

## Privacy and security

Treat files and text as hostile; validate file signature/container and parser output. Enforce approved bounds and timing. Never log tokens, raw CV/JD, prompts, model outputs, or identifying extracted values. Keep secrets out of Git and documentation. Do not add permanent CV/analysis history or analytics containing CV data. Retain only necessary authentication records; exact Better Auth generated schema and provider-token minimization must be verified. External AI provider terms and applicable consent must be satisfied before real CV data.

All six business operations require a Better Auth FixKarier JWT and per-request active-session verification. Bind analysis sessions to user `sub` and authentication-session `sid`; anonymous bearer authorization is superseded. Never accept OAuth provider tokens or cookies as API credentials. Fail closed when live auth state cannot be checked; logout/account deletion must purge and fence associated in-memory work before reporting success. Avoid returning filesystem paths or provider exception text. Use official, permitted course metadata only. Use synthetic CV/JD until external AI terms and consent gates pass. See [Authentication Architecture](../02-architecture/AUTHENTICATION_ARCHITECTURE.md).

## Contract change protocol

1. Propose the exact change to the canonical contract.
2. Identify affected requirements, API consumers and compatibility risk.
3. Review with frontend, backend and QA owners.
4. Update `API_CONTRACT.md`, `openapi-contract.yaml`, acceptance criteria, and the canonical contract version together.
5. Synchronize both implementation repositories to that named contract version; their local agent/setup docs point back here.
6. After approval, run OpenAPI/schema validation and compatibility tests in both implementations; record the result and accepted decision.

The Product Owner approved the R1 OpenAPI candidate, but Khairul review and joint frontend/backend/QA freeze are pending. Independent layout work may proceed; do not finalize API integration or generate a client until joint freeze.

## Definition of done

A work item is complete when its requirement and acceptance criteria are met, focused automated and manual checks are recorded, errors/empty states and accessibility are addressed, no unsupported data or claim is introduced, the correct repository is changed, relevant docs/contracts are consistent, and the assigned reviewer has reviewed it. Report deviations and `NOT RUN` checks clearly. R0A documentation creation does not approve product decisions or implementation.

## Rehearsal separation

Rehearsal implementations are disposable and must not be transplanted to the official competition repository. Only carry documentation, knowledge and development lessons to the extent organizers permit. Do not copy source, migrations, executable fixtures, generated clients or build artifacts across that boundary.

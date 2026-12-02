# Database Design

**Version:** 0.2 (R0A.1)<br>
**Status:** Proposed schema; no migrations or implementation<br>
**Owner:** Aprizal (Database / Data Engineering)<br>
**Purpose:** Define permanent catalog storage and temporary session data boundary.<br>
**Requirements:** FR-COURSE-001/002, FR-PREF-001, FR-SESSION-001, NFR-PRIV-002.<br>
**Related:** [Architecture](SYSTEM_ARCHITECTURE.md), [Recommendation Engine](RECOMMENDATION_ENGINE_SPECIFICATION.md), [API](../03-api/API_CONTRACT.md).

## Persistence boundary

PostgreSQL stores reusable course catalog and skill taxonomy only. CV bytes/text, evidence blocks, confirmed profile, JD, analysis result, preferences and learning-need confirmations exist only in the session process memory. Do not add accounts, payments, subscriptions, permanent analysis history, or raw CV tables.

```mermaid
erDiagram
  COURSE_PROVIDERS ||--o{ COURSES : publishes
  COURSES ||--o{ COURSE_SKILLS : covers
  SKILLS ||--o{ COURSE_SKILLS : mapped_to
  SKILLS ||--o{ SKILL_ALIASES : has
  COURSE_PROVIDERS {
    uuid id PK
    text name
    text official_url
    text terms_url
    text usage_permission_status
  }
  COURSES {
    uuid id PK
    uuid provider_id FK
    text provider_course_key
    text title
    text official_url
    text status
    timestamptz verified_at
  }
  SKILLS {
    uuid id PK
    text canonical_name
    text language
  }
  SKILL_ALIASES {
    uuid id PK
    uuid skill_id FK
    text alias
    text language
  }
  COURSE_SKILLS {
    uuid course_id PK,FK
    uuid skill_id PK,FK
    numeric relevance_weight
  }
```

## Tables and relational constraints

| Table | Primary/foreign keys, uniqueness and types (proposed) |
|---|---|
| `course_providers` | `id UUID PK`; `name TEXT NOT NULL UNIQUE` (normalized case-insensitive uniqueness to settle in implementation); `official_url TEXT NOT NULL`; nullable `terms_url TEXT`; `usage_permission_status TEXT NOT NULL` constrained to `pending/permitted/prohibited/unknown`; nullable permission basis and `verified_at TIMESTAMPTZ`, `next_review_at TIMESTAMPTZ`; `active BOOLEAN NOT NULL`. Provider permission never implies course-level permission. |
| `courses` | `id UUID PK`; `provider_id UUID NOT NULL FK → course_providers.id`; nullable `provider_course_key TEXT`; `title TEXT NOT NULL`; `official_url TEXT NOT NULL`; nullable `difficulty TEXT`, `language TEXT`, `access_price_amount NUMERIC`, `currency CHAR(3)`, `access_price_type TEXT`, `duration_minutes INTEGER`; `prerequisites TEXT[]` or reviewed linked skills (R1 schema decision); availability/permission status `TEXT NOT NULL`; nullable permission basis, `metadata_verified_at`, `last_checked_at`, `next_check_at TIMESTAMPTZ`; `active BOOLEAN NOT NULL`. Unique `(provider_id, provider_course_key)` when the key is non-null; official URL unique per provider where verified. |
| `skills` | `id UUID PK`; `canonical_name TEXT NOT NULL`; `language TEXT NOT NULL`; optional `description TEXT`; `active BOOLEAN NOT NULL`; unique normalized `(canonical_name, language)` after normalization policy is selected. |
| `skill_aliases` | `id UUID PK`; `skill_id UUID NOT NULL FK → skills.id`; `alias TEXT NOT NULL`; `language TEXT NOT NULL`; nullable source/provenance; verification state `TEXT NOT NULL`; unique normalized `(alias, language)` where unambiguous. Ambiguous aliases require explicit disambiguation; do not point one alias silently at multiple skills. |
| `course_skills` | Composite PK `(course_id UUID, skill_id UUID)`; both non-null FKs to `courses.id` and `skills.id`; nullable `relevance_weight NUMERIC` constrained to `[0,1]`; nullable reviewed mapping source. No generated mapping becomes production fact without review. |

Cardinality: one provider has zero or many courses; courses and skills are many-to-many through `course_skills`; one canonical skill has zero or many aliases. Deleting a provider/course/skill should be restricted while referenced; prefer deactivation for catalog history. `course_skills` rows may cascade only when a course or skill is physically purged under an approved retention policy. These deletion choices are proposed for R1 schema review. Use check constraints for nonnegative price/duration and valid status values. Nullable means unknown, not free/zero; require currency and access-price type when a price amount exists. `metadata_verified_at` and explicit permission status gate eligibility.

Unknown metadata is `NULL` plus a verification state, never a fabricated value. Store catalog provenance, permission evidence and verification date for each course. No course is eligible solely because the provider is recognized.

## Temporary session model (in memory)

`session_id: UUID`, secret `session_token` (opaque random value; store only a verification hash where feasible), `created_at`, `last_activity_at`, absolute `expires_at`, `revision`, `state`, consent record, confirmed profile, evidence blocks, target/JD and requirements, analysis, confirmed learning needs, preferences, and idempotency records. Return token only at session creation. Use secure comparison, bind every lookup to session ID and token, and never expose token in URL/logs.

Expiry: 60 minutes inactive or four hours absolute, whichever occurs first. Deletion removes the complete session object and associated temporary files, if any; after expiry/deletion, in-flight work must not republish data. Revision increments for each accepted mutation. Serialize mutations per session or use atomic compare-and-swap so concurrent stale revisions cannot win by last-write-wins. An analysis captures its input revision; discard completion if the session is gone or inputs have since changed. Process restart loses sessions; memory is not shared across workers. Cleanup cadence and any disk temp-file deletion guarantees require engineering/privacy review.

## Indexes and integrity

Expected access patterns: active courses by `permission_status`, `availability_status`, provider and review date; course-skill lookup by `skill_id`; aliases by normalized alias and language; provider permission status. Add indexes only for measured query paths. Foreign keys must prevent dangling course/provider/skill mappings. Exclude inactive, stale, unpermitted or unavailable records at the repository boundary.

## Migration and seed rules

Use SQLAlchemy 2.x and Alembic. Seed only reviewed synthetic development data clearly separated from production seed and never copied to a live catalog. Historical research found eight Saylor candidates, zero permitted records and eight unresolved permissions; Microsoft Learn is a candidate source, not an integrated provider or approved catalog. `Catalog readiness: PENDING_VERIFICATION`.

## Known limitations

No physical schema is implemented or validated against PostgreSQL. Permission evidence, refresh cadence, status lifecycle and exact course metadata constraints need source-owner review. In-memory session state provides no multi-worker support or crash recovery. This schema intentionally has no user/account or permanent analysis tables.

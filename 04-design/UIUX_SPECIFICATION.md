# UI/UX Specification

**Version:** 0.1 (R0A)<br>
**Status:** Approved product content direction; visual/team and accessibility verification pending<br>
**Owner:** Revano Rassya Islamy and Mas'ud Rifan Zamzen<br>
**Purpose:** Define screen structure, workflow, content truth and required states.<br>
**Requirements:** FR-CV-001/002, FR-JOB-001, FR-SKILL-001…003, FR-CV-003, FR-COURSE-001/002, FR-PRIV-001, FR-SESSION-001, NFR-UX-001.<br>
**Related:** [Design system](DESIGN_SYSTEM.md), [Frontend handoff](FRONTEND_HANDOFF.md), [API](../03-api/API_CONTRACT.md), [QA](../06-quality/QA_TEST_PLAN.md).

## User journey

Use five stages consistently: **Unggah CV → Konfirmasi Informasi → Tentukan Target Karier → Analisis Keterampilan → Dapatkan Rekomendasi**. Google sign-in through Better Auth is required before CV upload, but is an entry gate outside the five stages. The user supplies a text PDF/DOCX and target JD, confirms extracted facts, reviews evidence/statuses and priorities, confirms learning needs, adjusts preferences, and may delete the temporary session. Preserve the current layout; add only minimal sign-in and account controls described in [Authentication Architecture](../02-architecture/AUTHENTICATION_ARCHITECTURE.md).

## Landing page

Use the approved compact light page with only these sections:

1. Navigation.
2. Hero: **“Kenali potensimu. Bangun kariermu.”** Primary CTA: **“Mulai Analisis CV.”**
3. Problem and the three core features.
4. Five-step workflow.
5. Final CTA with SDG 8 context.
6. Footer.

Do not add FAQ, pricing, testimonials, invented metrics, a separate sign-in navigation control, partner logos, or other marketing sections. The primary CTA must route an unauthenticated user through Google sign-in before upload. State that analysis is decision support and does not guarantee employment. Do not claim implementation behavior that has not been verified.

## Dashboard

Use the latest light Swiss Light Precision dashboard direction: white sidebar, light workspace, compact topbar, minimal authenticated user display name/avatar and logout/account deletion controls, temporary session status and “Akhiri sesi”; five-stage workflow; target overview; CV overview/confirmation; four evidence-status summaries; full-width skill-gap table; three-column development-priority section below the table on desktop; grounded CV improvement suggestions; course recommendation area; learning preference controls. Do not show fictional identity/session details or redesign the dashboard.

Display only real backend responses in an integrated application. Do not invent profile/account details, analysis results, course cards, accuracy claims or session facts. If catalog is empty, show its verified unavailable/no-match reason and learning guidance. Desktop table becomes stacked evidence cards on mobile.

## Content and evidence labels

| API state | Indonesian label | Meaning |
|---|---|---|
| `supported` | Didukung Bukti | Relevant CV evidence was found and reviewed under the evidence policy. |
| `insufficient` | Bukti Belum Cukup | Related claim exists but the CV does not provide enough detail. |
| `not_found` | Belum Ditemukan | Evidence was not found in the submitted CV; this does not mean the user lacks the skill. |
| `uncertain` | Perlu Konfirmasi | Source meaning, mapping or facts are ambiguous/conflicting and require confirmation. |

Requirement importance: `required`, `preferred`, `unspecified`. Suggested action: `maintain`, `improve_cv`, `learn`, `clarify`. Preserve OR alternatives. Always expose useful source evidence and explain the relation in plain Indonesian. Never display a semantic match as proven solely because its source ID/quote is valid.

## Required UI states

| Surface | States and behavior |
|---|---|
| Authentication entry | Auth loading; Google sign-in; cancellation/provider error; authenticated user; auth expiry/reacquisition; logout/account deletion and cleanup failure. |
| Session entry | Authenticated user creates an owner/`sid`-bound temporary session; API unavailable/retry. |
| Upload | Ready; uploading/parsing; success; invalid type/signature; encrypted/corrupt; too large (show exact cap only when approved); scanned/no text; consent declined; retry/reupload. |
| CV confirmation | Full, partial, empty extraction; edit/correct/remove; confirmation pending; invalid correction; confirmed. |
| Target | Target/JD entry; validation; empty JD/no approved reference; OR alternative review; continue disabled until valid. |
| Analysis | Processing with named stages/indeterminate feedback; result; no mapped requirements; uncertainty; AI unavailable/timeout; user-controlled retry after checking current state and ETag; stale revision conflict. Session creation itself is never automatically retried. |
| Recommendation | Needs learning confirmation; available catalog; unavailable catalog; no eligible result; all excluded by hard filters; preference adjustment; catalog service error. |
| Session | Active with clear temporary-session notice; expiry; explicit delete confirmation; deleting; deleted confirmation; delete failure/retry. |

Do not imply cancellation of career processing unless the API contract adds and approves it. No arbitrary progress percent. Empty course state must not imply that no learning resources exist outside the current catalog. On API 401, reacquire a JWT once through a still-valid Better Auth session; on 412, refetch and reconcile without overwriting current user work. A 404 for cross-user/device access must not disclose the other session.

## Responsive and accessibility behavior

Mobile-first. Keep core CTA and current stage visible without fixed overlays blocking content. Collapse sidebar to accessible navigation. Convert wide table rows into labeled cards with requirement, evidence quote/source, status and rationale. Preserve alternative groups and full evidence text. Support keyboard operation, visible focus, accessible names, form labels/errors, status announcements and reduced motion. Validate contrast and minimum hit areas. Desktop Stitch references do not approve mobile behavior; mobile visual approval and accessibility testing are pending.

## Visual reference caveats

- [Landing capture](assets/landing-page-desktop.png) is 1358×8888 and narrow/tall, despite its filename. It has the requested headline, primary action and five stages. Counts, course examples and sticky CTA behavior are illustrative and non-normative. The former R0A statement that this file contained “Masuk” and four steps was incorrect for the current asset.
- [Dashboard capture](assets/dashboard-analysis-desktop.png) is 1358×10182 and narrow/tall, despite its filename. It contains a fictional session, profile, analysis and course records; all are synthetic and prohibited as production data. Course mockup metadata is illustrative only.
- [Design system capture](assets/design-system.png) (1358×14898) is the latest local visual token reference, not conformance evidence. Plus Jakarta Sans is the Product Owner-approved primary font; deployed asset/loading remains pending verification. Its “60/30/10 ratio standard” is subordinate to the approved non-rigid composition guideline.
- These are not approved desktop/mobile references. No clean final asset was located. Written requirements above are authoritative until Revano, Mas'ud and Khairul review actual desktop and mobile visuals. Stitch-generated HTML is not production source; no integrated-app visual verification is claimed.

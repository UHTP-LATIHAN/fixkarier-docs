# Swiss Light Precision Design System

**Version:** 0.2 (R0A.1)<br>
**Status:** Product direction approved; exact font mapping, implementation and accessibility checks pending<br>
**Owner:** Revano Rassya Islamy and Mas'ud Rifan Zamzen (UI/UX); Khairul Anuar (frontend)<br>
**Purpose:** Canonical visual tokens and interaction principles.<br>
**Requirements:** NFR-UX-001; design constraints in [UI/UX specification](UIUX_SPECIFICATION.md).<br>
**Related:** [Frontend handoff](FRONTEND_HANDOFF.md), [assets](assets/), [QA plan](../06-quality/QA_TEST_PLAN.md).

## Visual direction

Premium minimalist SaaS: light-first, editorial typography, functional, accessible. White is the dominant surface. Near black is primarily for type and icons. Neon lime marks primary action, active navigation, selected controls and restrained emphasis. The 60/30/10 principle guides composition; it is not a measured or rigid surface allocation.

## Tokens

| Role | Value | Use |
|---|---|---|
| Pure white | `#FFFFFF` | Primary surface |
| Near black | `#121212` | Primary text, icons, strong emphasis |
| Neon lime | `#C6FF00` | Primary CTA, active navigation, selected control, restrained accent; pair with near-black text |
| Workspace | `#F7F8F5` | App canvas |
| Muted surface | `#F3F4F2` | Subtle secondary surface |
| Border | `#E4E7E1` | Dividers and control boundaries |
| Secondary text | `#5F645D` | Supporting text; validate contrast at actual size |

Evidence states must use accessible semantic colors plus visible text and a distinguishable icon/shape. Candidate colors from historical design metadata: success `#2F7D5A`, warning `#8A5A00`, error `#B42318`, uncertainty `#5B5B5B`; verify contrast in the built UI before release. Never use lime for body text on white or color as the only state cue.

## Typography, spacing and shape

- Font: latest local `design-system.png` names **Plus Jakarta Sans / Geist Scale**. The historical Stitch metadata named Geist. Which font applies to which role and the actual font asset/loading remain `PENDING_DECISION` / `PENDING_VERIFICATION`; do not treat either font as finalized.
- Use a clear editorial hierarchy and concise left-aligned Indonesian copy. Avoid extra-small dense text.
- Use an 8-point spacing system (common steps: 8, 16, 24, 32, 48); adapt gutters responsively.
- Border radius approximately 6–10 px. Keep surfaces flat and restrained; use borders and spacing for hierarchy.
- Mobile-first layouts. Preserve readable line lengths and keyboard focus at every breakpoint.

## Component behavior

- Primary button: lime fill, near-black label, visible focus; only one dominant primary CTA per view.
- Secondary button: clear neutral outline/fill and visible focus.
- Inputs: persistent visible label, helper text, inline error and keyboard focus; do not rely on placeholder as label.
- Evidence status: text + icon/shape + semantic color; include source excerpt and rationale where relevant.
- Workflow stages: explicit current/completed/upcoming state and accessible text, not progress percentage.
- Tables: full-width evidence table on desktop; transform into readable stacked evidence cards on mobile with field labels preserved.
- Deletion: explain scope and require a clear confirmation action; provide cancel path and focus management.

## Accessibility target

Target WCAG 2.2 AA. Verify text contrast, non-text control contrast, keyboard access, logical headings/focus, labels/errors, screen-reader state, 44 px touch intent, reduced motion and zoom/reflow. This design description and screenshots are not conformance evidence. Mobile visual approval and accessibility audit remain pending.

## Anti-patterns

Avoid generic AI visuals, excessive rounded cards, gradients, glassmorphism, sparkle/chatbot motifs, fake metrics, decorative components without purpose, fictional users or account details, fabricated course records, hiring/ATS/employability scores and unverified privacy/security claims. Use neutral loading states, not invented percentages.

## Reference assets and limitations

The local [landing image](assets/landing-page-desktop.png) is 1358×8888 and the [dashboard image](assets/dashboard-analysis-desktop.png) is 1358×10182. Despite filenames, both are tall narrow captures, not approved desktop screenshots; both contain fictional counts or course/profile data. Landing shows the approved five-stage content but its sample values and sticky CTA are illustrative. Dashboard's fictional identity and results must never enter the product. The [design-system image](assets/design-system.png), 1358×14898, is the latest token reference; the written R0A.1 tokens here govern any discrepancy (including its “60/30/10 ratio standard” label, which is only a composition guideline). No clean, final desktop or mobile screenshot was located. Mobile visual approval remains pending. See [UI/UX specification](UIUX_SPECIFICATION.md) and [README asset inventory](../README.md).

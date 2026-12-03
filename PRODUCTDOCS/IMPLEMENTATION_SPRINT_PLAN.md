# Phone Match - Implementation Sprint Plan

**Basis:** Product Requirements Document and Systems Architecture  
**Plan:** Two sequential implementation phases with equal work-package counts and estimated effort  
**Status:** Phase 1 in progress

## Planning assumptions

- The existing repository is the implementation baseline; do not rebuild completed features.
- Phase 1 completes and verifies the Phase 0/1 MVP and prepares it for production use.
- Phase 2 delivers the PRD's post-MVP analytics and optimization capabilities.
- Each phase contains four work packages, estimated at five points each (20 points per phase). Points are relative effort estimates, not calendar durations.
- Phase 2 starts only after Phase 1 exit criteria are met and the owner approves the transition.
- Phase 3 features (AI explanations, inventory integrations, WhatsApp Business API, payments and multi-vendor support) are excluded.

## Current baseline

The repository already includes the main customer journey, deterministic recommendation logic, administrative product/settings routes, Supabase migration, analytics event endpoint and the architecture documentation.

Baseline checks run while preparing this plan:

| Check | Result |
|---|---|
| Vitest suite | Pass: 23 tests across 2 files |
| TypeScript typecheck | Pass |
| ESLint | Pass: no warnings or errors |
| Production build | Pass; emits a non-blocking dependency warning from `@supabase/realtime-js` |
| Production deployment | Not verified |

Phase 1 therefore focuses on closing acceptance gaps and validating the implemented product rather than reimplementing existing screens or services.

## Phase 1 - MVP completion and production readiness

**Goal:** Meet the Phase 0 and Phase 1 acceptance criteria in the PRD, with a reliable customer journey and secure vendor operations.

| ID | Work package | Scope | Acceptance criteria | Estimate |
|---|---|---|---|---:|
| P1-1 | Completing and validating the customer journey | Landing page, exactly-five-question quiz, answer validation, progress/navigation, result recovery, no-match state, used-phone checklist, WhatsApp enquiry | Mobile and desktop flows work end-to-end; invalid/incomplete answers are rejected; enquiry message contains required context; no delivery success is claimed | 5 |
| P1-2 | Verifying recommendation and persistence integrity | Budget/condition/stock eligibility, weighted scoring, tie-break order, explanations, product data validation, submission/recommendation persistence and failure handling | Critical recommendation cases are automated; identical inputs produce stable ordering; zero/one/many-result cases work; persistence failure does not leave misleading partial results | 5 |
| P1-3 | Securing and completing vendor operations | Admin authentication/authorization, product CRUD and availability, image upload restrictions, configurable budget/scoring/WhatsApp settings, RLS and server validation | Unauthenticated/non-admin access is denied; product and settings operations validate server-side; uploaded images follow supported size/type limits; migrations and policies are documented and testable | 5 |
| P1-4 | Verifying release, privacy and operational readiness | Environment separation, deployment configuration, errors/logging, rate limits, privacy notice and retention decision, mobile performance and compatibility | Production build and deployment checks pass; no secrets enter client bundles/logs; privacy and retention requirements are resolved before launch; representative mobile Lighthouse performance target is at least 85 | 5 |

### Phase 1 exit criteria

- All four work packages meet their acceptance criteria.
- PRD Phase 0 and Phase 1 acceptance criteria are demonstrated.
- Critical automated tests, typecheck, lint and production build pass.
- Deployment is verified in the target environment.
- Outstanding issues and any approved deviations are documented.
- Owner approves moving to Phase 2.

### Phase 1 execution status

- **P1-1:** Fixed the “Above ₦500,000” selection default to start at ₦500,001 and added regression tests. End-to-end acceptance verification remains.
- **P1-2:** Recommendation unit tests and core implementation present; persistence and failure semantics remain to verify.
- **P1-3:** Admin flows and migration present; authorization, RLS and upload behavior remain to verify.
- **P1-4:** Build/lint baseline verified; production deployment, privacy retention decision and mobile performance target remain open.

## Phase 2 - Analytics and product optimization

**Goal:** Deliver the PRD's Phase 2 capabilities after the MVP has been accepted and used with real customers.

| ID | Work package | Scope | Acceptance criteria | Estimate |
|---|---|---|---|---:|
| P2-1 | Building the analytics dashboard | Visitors, quiz starts/completions, completion rate, priorities, budgets, usage, recommendations, WhatsApp clicks and enquiry conversion | Metrics have documented definitions, reconcile to stored events and are visible only to authorized administrators | 5 |
| P2-2 | Collecting optional customer feedback | Recommendation satisfaction, optional comments, decision outcome, purchase outcome and barriers | Feedback is optional, validated, privacy-minimal and reviewable by the vendor; analytics do not depend on feedback completion | 5 |
| P2-3 | Sharing and comparing recommendations | Copy/share links, WhatsApp sharing, safe return to prior results and comparison of two or three products | Shared pages expose only allowlisted public information; comparison uses catalogue values; private answers and administrative fields are not exposed | 5 |
| P2-4 | Improving inventory workflows | Search/filter, stock history, image management improvements, update timestamps and bulk availability actions | Inventory changes are auditable; bulk actions are authorized and validated; stale or unavailable products cannot be recommended | 5 |

### Phase 2 exit criteria

- All four work packages meet their acceptance criteria.
- Analytics and feedback metrics are validated against representative data.
- Sharing and comparison pass privacy and authorization checks.
- Phase 2 success metrics in the PRD can be measured from recorded events.
- Owner accepts the phase deliverables before any Phase 3 work is considered.

## Delivery workflow

For each work package:

1. Confirm the related PRD requirement and current repository behavior.
2. Implement the smallest complete change, with focused tests.
3. Run relevant tests, then typecheck/lint/build when appropriate.
4. Demonstrate the work against its acceptance criteria.
5. Record completed work, test results and outstanding issues.

Do not start Phase 2 automatically after Phase 1. Present the Phase 1 evidence and wait for explicit approval, as required by the PRD.

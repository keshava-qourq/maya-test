# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

Foundations: accounts, sign-in with role-based access, product schema and admin product entry, controlled-substance attestation

Capacity: 20 points · Committed: 20

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | Sign up with age confirmation | 5 | backend-agent | — |
| US-003 | Story | Sign in, sign out and session expiry | 8 | backend-agent | US-001 |
| ↳ US-003-T1 | Task | Add session store with idle timeout and deactivation check | — | backend-agent | — |
| ↳ US-003-T2 | Task | Implement role-based access dependencies | — | backend-agent | — |
| ↳ US-003-T3 | Task | Build sign-in screen and role-aware routing | — | frontend-agent | — |
| ↳ US-003-T4 | Task | Write authorization and session test suite | — | qa-agent | — |
| US-008 | Story | No controlled substances in the catalog | 2 | backend-agent | US-020 |
| US-020 | Story | Create and edit products | 5 | backend-agent | US-003 |

## Sprint 2: Sprint 2

Email verification, password reset, stock entry, public catalog with search, and tax/shipping/licensed-state settings

Capacity: 20 points · Committed: 19

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-002 | Story | Verify email before purchasing | 3 | backend-agent | US-001 |
| US-004 | Story | Password reset | 3 | backend-agent | US-001 |
| US-006 | Story | Browse and search the catalog | 5 | backend-agent | US-020 |
| US-022 | Story | Enter and adjust stock | 3 | backend-agent | US-020 |
| US-024 | Story | Configure tax, shipping and licensed states | 5 | backend-agent | US-003 |

## Sprint 3: Sprint 3

Product pages, cart with one-Rx rule, US delivery address and order totals

Capacity: 20 points · Committed: 16

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-007 | Story | View a product page with OTC or Rx flag | 3 | frontend-agent | US-006, US-022 |
| US-009 | Story | Manage cart contents | 5 | backend-agent | US-003, US-007 |
| US-010 | Story | Limit one prescription item per order | 2 | backend-agent | US-009 |
| US-011 | Story | Enter a US delivery address | 3 | backend-agent | US-003, US-024 |
| US-012 | Story | See totals with tax and shipping | 3 | backend-agent | US-009, US-024 |

## Sprint 4: Sprint 4

Prescription submission, card payment with capture after approval, order placement with stock reservation

Capacity: 20 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-013 | Story | Pay by card with capture after Rx approval | 8 | integration-agent | US-009, US-011, US-012, US-002, US-015 |
| ↳ US-013-T1 | Task | Implement Stripe payment service for authorise, capture and release | — | integration-agent | — |
| ↳ US-013-T2 | Task | Add pay endpoint and Stripe webhook handler | — | backend-agent | — |
| ↳ US-013-T3 | Task | Build card payment step in checkout | — | frontend-agent | — |
| US-014 | Story | Place order and receive confirmation | 5 | backend-agent | US-013, US-022 |
| US-015 | Story | Provide one prescription with an Rx order | 5 | backend-agent | US-009, US-010 |

## Sprint 5: Sprint 5

Pharmacist review and decisions, private prescription file access, admin order management and shipping block

Capacity: 20 points · Committed: 20

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-016 | Story | Pharmacist reviews and decides | 8 | backend-agent | US-013, US-015, US-003 |
| ↳ US-016-T1 | Task | Add review queue and decision endpoints | — | backend-agent | — |
| ↳ US-016-T2 | Task | Wire approval to capture and rejection to release | — | integration-agent | — |
| ↳ US-016-T3 | Task | Build pharmacist review queue and decision screens | — | frontend-agent | — |
| US-017 | Story | No fulfilment before approval | 2 | backend-agent | US-016, US-023 |
| US-023 | Story | Manage orders and shipping status | 5 | backend-agent | US-014 |
| US-025 | Story | Encrypt and restrict prescription files | 5 | security-agent | US-015 |

## Sprint 6: Sprint 6

PHI audit log, customer order history, status emails, consent capture, CSV import

Capacity: 20 points · Committed: 19

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-018 | Story | View order history | 3 | frontend-agent | US-014 |
| US-019 | Story | Email status updates | 3 | integration-agent | US-016, US-023 |
| US-021 | Story | Import products by CSV | 5 | backend-agent | US-020, US-008 |
| US-026 | Story | Audit log of access to PHI | 5 | backend-agent | US-016, US-025 |
| US-027 | Story | Privacy policy and consent | 3 | frontend-agent | US-001, US-015 |

## Sprint 7: Sprint 7

Optional staff MFA and setup and usage documentation

Capacity: 20 points · Committed: 9

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-005 | Story | Optional MFA for staff | 5 | backend-agent | US-003 |
| US-028 | Story | Setup guide | 2 | devops-agent | — |
| US-029 | Story | Usage guide for staff | 2 | qa-agent | US-016, US-021, US-023, US-024 |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->

# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: plan:EPIC-001

Sign-up, sign-in and role-based access for customers, pharmacists and admin/staff.

- Goal: let users register, verify, sign in and reach only the areas their role permits.
- Assumptions: customers must be 18+ and verify their email; auth is email/password; staff MFA is optional (offered, not forced); pharmacist and staff accounts are created by an admin, not through public sign-up.
- Out of scope: social login, SMS.

**Related:** US-001, US-002, US-003, US-004, US-005, REQ-FR-01, NFR-001, NFR-002, NFR-003, NFR-004, NFR-005

### EPIC-002 · approved · source: plan:EPIC-002

Public browsing of a catalog of hundreds of OTC and Rx-required products, with search and USD prices.

- Goal: help visitors find products and see whether a prescription is required.
- Assumptions: no controlled substances in the catalog; every item is flagged OTC or Rx-required.
- Not included: drug interaction checks, pharmacist chat.

**Related:** US-006, US-007, US-008, REQ-FR-02, NFR-013, NFR-019

### EPIC-003 · approved · source: plan:EPIC-003

Cart for adding products and reviewing totals.

- Goal: let customers manage cart contents before checkout.
- Assumption (from the added requirement 'only 1 prescription is allowed'): the cart permits at most one Rx-required product per order. See EPIC-005.

**Related:** US-009, US-010, REQ-FR-02

### EPIC-004 · approved · source: plan:EPIC-004

Checkout with a US delivery address, simple tax and shipping, and Stripe card payment in USD.

- Goal: complete an order with a validated US address, clear totals and card payment (authorise-then-capture for Rx).
- Assumptions:
  - Ships only to licensed states; the pharmacy must supply licence details and pharmacist-in-charge.
  - Tax is a flat or per-state rate set by admin.
  - Shipping is flat or simple, with no live carrier rates.
  - Stripe's acceptance of pharmacy merchants is unverified; another processor may be needed.
  - No insurance, HSA/FSA or other payment methods.
- Note on configuration: the plan also mentions a Stripe webhook secret as configuration. The approved requirements list only STRIPE_SECRET_KEY for Stripe, so the two inputs differ.

**Related:** US-011, US-012, US-013, US-014, REQ-FR-03, NFR-008, NFR-009, NFR-014, NFR-017

### EPIC-005 · approved · source: plan:EPIC-005

Core prescription flow: one prescription per Rx order, pharmacist review, and no fulfilment before approval.

- Goal: collect one prescription per Rx order and let pharmacists approve or reject before dispensing.
- Added requirement: only 1 prescription is allowed.
- Interpretation (assumption, to confirm): each order carries exactly one prescription, so an order contains at most one Rx-required product; the same prescription cannot be attached to several Rx products. If the intended meaning was different (e.g. one active prescription per customer), this epic needs revisiting.
- Assumptions: pharmacist review is required before fulfilment.
- Not in this version: refill requests, pharmacy-to-pharmacy transfer, drug interaction checks, pharmacist chat.
- Prescription files are PHI (see EPIC-008).

**Related:** US-015, US-016, US-017, REQ-FR-03, REQ-FR-05, NFR-015, NFR-020

### EPIC-006 · approved · source: plan:EPIC-006

Customer order history and email notifications through SendGrid.

- Goal: let customers see order status and be emailed on prescription and shipping changes.
- Not in this version: SMS, refill requests.

**Related:** US-018, US-019, REQ-FR-04, NFR-018

### EPIC-007 · approved · source: plan:EPIC-007

Built-in admin area for products, stock, orders and settings.

- Goal: give staff tools to run the catalog, stock, order shipping and pharmacy settings.
- Assumptions: standalone system with no link to an existing pharmacy system; catalog entered manually or via CSV import; shipping is a manually entered carrier tracking number with no live carrier integration.

**Related:** US-020, US-021, US-022, US-023, US-024, REQ-FR-06, REQ-FR-07

### EPIC-008 · approved · source: plan:EPIC-008

Protection of prescription and health data (PHI), with HIPAA as the target.

- Goal: encrypt and restrict prescription files, log access, and capture privacy consent.
- Assumptions: a formal HIPAA review and vendor BAAs (cloud host, email, payment) happen outside this build; the build does not claim compliance.
- Hosting in a US region on a HIPAA-eligible cloud with private encrypted object storage.

**Related:** US-025, US-026, US-027, NFR-006, NFR-007, NFR-010, NFR-011, NFR-012

### EPIC-009 · approved · source: plan:EPIC-009

Lightweight setup and usage documentation for the MVP.

- Goal: provide a setup guide for operators and a short usage guide for staff.
- Any secret in examples is a placeholder only.

**Related:** US-028, US-029, REQ-FR-07, NFR-021
<!-- sdlc:auto:end narrative -->

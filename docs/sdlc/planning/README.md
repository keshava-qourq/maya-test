# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Sign-up, sign-in and role-based access for customers, pharmacists and admin/staff. Auth is email/password.

- Goal: customer accounts and access control by role.
- Assumptions: customers must be 18+ and verify their email; staff MFA is optional (offered, not forced); pharmacist and staff accounts are created by an admin, not through public sign-up.
- Out of scope: social login, SMS.
- Planned story points: 24.

**Related:** US-001, US-002, US-003, US-004, US-005

### EPIC-002 · approved · source: planning:EPIC-002

Public browsing and search of a catalog of hundreds of OTC and Rx-required products, with prices in USD.

- Goal: catalog browsing and product pages.
- Assumptions: no controlled substances appear in the catalog; every item is flagged OTC or Rx-required.
- Out of scope: drug interaction checks, pharmacist chat.
- Planned story points: 10.

**Related:** US-006, US-007, US-008

### EPIC-003 · approved · source: planning:EPIC-003

Cart for adding products and reviewing totals.

- Goal: let customers manage cart contents and review totals.
- Assumption (from the added requirement 'only 1 prescription is allowed'): the cart permits at most one Rx-required product per order. See EPIC-005.
- Planned story points: 7.

**Related:** US-009, US-010

### EPIC-004 · approved · source: planning:EPIC-004

Checkout with a US delivery address, simple tax and shipping, and card payment through Stripe in USD.

- Goal: checkout and order placement.
- Assumptions: ships only to states where the pharmacy is licensed; the pharmacy must supply licence details and its pharmacist-in-charge.
- Sales tax is a flat or per-state rate set by admin. Shipping is a flat or simple rate set by admin, with no live carrier rates.
- Stripe's acceptance of pharmacy merchants is unverified, and another processor may be needed.
- No insurance, HSA/FSA or other payment methods.
- Stripe credentials are supplied as configuration (<your-stripe-secret-key>, <your-stripe-webhook-secret>).
- Planned story points: 19.

**Related:** US-011, US-012, US-013, US-014

### EPIC-005 · approved · source: planning:EPIC-005

Core prescription flow: customers submit one prescription per Rx order and a pharmacist reviews it before fulfilment.

- Goal: prescription submission and pharmacist review.
- Added requirement: only 1 prescription is allowed.
- Interpretation (assumption, to confirm): each order carries exactly one prescription, so an order holds at most one Rx-required product, and the same prescription cannot be attached to several Rx products.
- If the intended meaning differs (for example one active prescription per customer), this epic needs revisiting.
- Pharmacist review is required before fulfilment.
- Not in this version: refill requests, pharmacy-to-pharmacy transfer, drug interaction checks, pharmacist chat.
- Prescription files are PHI (see EPIC-008).
- Planned story points: 15.

**Related:** US-015, US-016, US-017

### EPIC-006 · approved · source: planning:EPIC-006

Customers see their orders and receive email status updates through SendGrid.

- Goal: customer order history and notifications.
- SendGrid is configured with <your-sendgrid-api-key>.
- Out of scope: SMS, refill requests.
- Planned story points: 6.

**Related:** US-018, US-019

### EPIC-007 · approved · source: planning:EPIC-007

Built-in admin area for staff to manage products, stock, orders and settings.

- Goal: admin area for products, stock, orders and settings.
- The system is standalone, with no link to an existing pharmacy system.
- The catalog is entered manually or via CSV import.
- Shipping is a manually entered carrier tracking number, with no live carrier integration.
- Planned story points: 23.

**Related:** US-020, US-021, US-022, US-023, US-024

### EPIC-008 · approved · source: planning:EPIC-008

Protection of prescription uploads and health data, treated as PHI with HIPAA as the target.

- Goal: protect prescription and health data.
- Assumption: a formal HIPAA compliance review and business associate agreements with vendors (cloud host, email, payment) are needed. They happen outside this build.
- This build does not claim compliance.
- Hosting is in a US region on a HIPAA-eligible cloud, with private encrypted object storage for files.
- Planned story points: 13.

**Related:** US-025, US-026, US-027

### EPIC-009 · approved · source: planning:EPIC-009

Lightweight setup and usage documentation for the MVP.

- Goal: basic setup and usage documentation.
- Any secret in examples is a placeholder only.
- Planned story points: 4.

**Related:** US-028, US-029

### SPRINT-1 · draft · source: plan:SPRINT-1

Sprint 1 lays the foundations for accounts, role-based access and admin product entry.

- Goal: Foundations: accounts, sign-in with role-based access, product schema and admin product entry, controlled-substance attestation.
- Capacity: 20.
- Plan status: generated, version 1.

### SPRINT-2 · draft · source: plan:SPRINT-2

Sprint 2 covers email verification, password reset, stock entry, the public catalog with search, and admin settings.

- Goal: Email verification, password reset, stock entry, public catalog with search, and tax/shipping/licensed-state settings.
- Capacity: 20.
- Plan status: generated, version 1.

### SPRINT-3 · draft · source: plan:SPRINT-3

Sprint 3 delivers product pages, the cart with the one-Rx rule, the US delivery address and order totals.

- Goal: Product pages, cart with one-Rx rule, US delivery address and order totals.
- Capacity: 20.
- Plan status: generated, version 1.

### SPRINT-4 · draft · source: plan:SPRINT-4

Sprint 4 covers prescription submission, card payment with capture after approval, and order placement with stock reservation.

- Goal: Prescription submission, card payment with capture after approval, order placement with stock reservation.
- Capacity: 20.
- Plan status: generated, version 1.

### SPRINT-5 · draft · source: plan:SPRINT-5

Sprint 5 covers pharmacist review, private prescription file access, admin order management and the shipping block.

- Goal: Pharmacist review and decisions, private prescription file access, admin order management and shipping block.
- Capacity: 20.
- Plan status: generated, version 1.

### SPRINT-6 · draft · source: plan:SPRINT-6

Sprint 6 covers the PHI audit log, order history, status emails, consent capture and CSV import.

- Goal: PHI audit log, customer order history, status emails, consent capture, CSV import.
- Capacity: 20.
- Plan status: generated, version 1.

### SPRINT-7 · draft · source: plan:SPRINT-7

Sprint 7 covers optional staff MFA and the setup and usage documentation.

- Goal: Optional staff MFA and setup and usage documentation.
- Capacity: 20.
- Plan status: generated, version 1.
<!-- sdlc:auto:end narrative -->

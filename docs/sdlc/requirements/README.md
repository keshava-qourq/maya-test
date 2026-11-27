# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-TECH · approved · source: requirements:v1 (technology stack)

The product owner approved the stack: React 19, FastAPI 0.115, PostgreSQL 16 on AWS. Design against exactly these.

- Backend: FastAPI 0.115.
  - The analyst assumed a Next.js API. It was changed to FastAPI because that is the available backend option.
  - Fits Rx review states, payment captured only after pharmacist approval, role checks (customer, pharmacist, staff) and audit logging of who viewed which prescription.
  - A few hundred orders a day is within one service's capacity; Python simplifies CSV catalog import.
- Cloud: AWS.
  - Needs a HIPAA-eligible, US-region host. AWS signs a BAA.
  - Covers private encrypted S3 storage for prescription files, managed encrypted PostgreSQL and private networking.
  - Keeps all PHI in one US-based environment.
- Database: PostgreSQL 16.
  - Data is relational: products, inventory, carts, orders, prescriptions, approvals, users with roles.
  - Orders and stock need transactional accuracy.
  - Supports encryption at rest, can hold the audit log and offers built-in text search, so no separate search service is needed.
- Frontend: React 19.
  - Responsive site for phones and desktops (native app ruled out).
  - Pharmacists and staff use the same codebase for the review queue and admin area.
  - The analyst assumed Next.js. React was kept as the listed option and Next.js's server-side layer was not added, because the API lives in the backend.

**Related:** NFR-012

### REQ-SVC · approved · source: requirements:v1 (services / runtime_needs)

Three external services are approved: Amazon S3, Stripe and SendGrid. All are SaaS and need API keys supplied as configuration.

- File storage: Amazon S3 (saas). Env: AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_REGION, S3_BUCKET.
  - Private, encrypted, US-region bucket for prescription files.
  - Only pharmacists can open files, via short-lived links; each access is logged.
- Payments: Stripe (saas). Env: STRIPE_SECRET_KEY.
  - Card checkout in USD.
  - Rx orders are authorised at checkout and captured only after pharmacist approval.
  - Risk: Stripe's acceptance of pharmacy merchants is unverified; confirm early.
  - Risk: authorisations expire after about 7 days, so review must finish within that window.
- Email: SendGrid (saas). Env: SENDGRID_API_KEY.
  - Sends email verification, order confirmations and prescription approved/rejected updates.
  - Keep health details out of the email body.
  - A BAA with the email vendor is needed for the compliance review.
- API keys the app needs: AWS_ACCESS_KEY_ID, AWS_REGION, AWS_SECRET_ACCESS_KEY, S3_BUCKET, SENDGRID_API_KEY, STRIPE_SECRET_KEY.

**Related:** NFR-006, NFR-008, NFR-009, NFR-012, NFR-015

### REQ-SCOPE · approved · source: requirements:v1 (scope)

Lightweight delivery scope for a US pharmacy shop covering OTC and Rx-required items only. Native app, insurance billing and controlled substances are out.

In scope:
- Customer account sign-up and login
- Age 18+ confirmation at sign-up
- Product catalog browsing with search
- Product pages flagged OTC or Rx-required
- Shopping cart
- Order placement with US delivery address
- Prescription upload or prescriber details on Rx orders
- Customer order history dashboard
- Product and stock entry screens for the pharmacy
- Basic setup and usage documentation
- Items flagged OTC or Rx-required; no controlled substances in the catalog
- Prices in USD; delivery addresses limited to the US

Additional requirement from the product owner: only 1 prescription is allowed.

Out of scope (do not design or build):
- Native mobile app
- Insurance billing and claims processing
- Controlled substance sales and e-prescribing (EPCS) integration

Delivery scope: lightweight. Requirements version: 1.

**Related:** REQ-FR-02, REQ-FR-03, NFR-013, NFR-014

### REQ-FR-01 · approved · source: requirements:v1 (Sign-in & accounts)

Account creation with an age check, email verification, sign-in/out, password reset and optional staff MFA.

- Sign up with age check:
  - Email and password, confirmation of being 18 or older, and acceptance of the privacy policy.
  - Duplicate emails are refused with a prompt to sign in or reset.
- Email verification:
  - Verification link expires.
  - Unverified customers cannot check out and can request a new link.
- Sign in and sign out:
  - Email and password; users only see areas allowed for their role.
  - Wrong details give a message that does not reveal whether the email exists.
  - Idle sessions end automatically.
- Password reset:
  - Time-limited reset link by email.
  - Old password stops working once a new one is set; link cannot be reused.
- Optional staff MFA:
  - Pharmacists and admin/staff can switch on a second sign-in step in their profile.
  - Offered, not forced.

**Related:** NFR-001, NFR-002, NFR-003, NFR-004, NFR-005, NFR-010

### REQ-FR-02 · approved · source: requirements:v1 (Shop & cart)

Catalog browsing and search, product detail pages with OTC/Rx flags, cart management, and a one-prescription-per-order cart rule.

- Browse and search products:
  - Paged catalog with name, image, USD price and OTC or Rx-required label.
  - Search by name or keyword.
  - Hidden or inactive products never show.
- Product detail page:
  - Shows description, price, stock and a clear OTC or Rx-required flag.
  - Rx items explain that a pharmacist reviews the prescription and payment is taken only after approval.
  - Out-of-stock items cannot be added to the cart.
- Cart management:
  - Add, change and remove items; subtotal updates at once.
  - Quantities above available stock are refused.
  - Cart is kept when the customer signs in again.
- One prescription per order:
  - A cart holds at most one Rx-required product, alongside any OTC items.
  - Adding a second Rx product is refused with a message to place a separate order.

**Related:** NFR-013, NFR-017, NFR-019

### REQ-FR-03 · approved · source: requirements:v1 (Checkout & payment)

US-only checkout with totals, prescription upload or details, card payment with authorise-then-capture for Rx orders, and an order confirmation.

- US delivery address:
  - Checked for required fields and US state/ZIP format.
  - Non-US addresses and states the pharmacy is not licensed in are refused.
  - Customers can reuse a previous address.
- Order totals:
  - Subtotal, state tax, shipping and total in USD shown before paying.
  - A default tax rate applies when a state has none.
- Prescription upload or details:
  - For Rx orders: upload one PDF, JPG or PNG file, or enter prescriber name, phone and prescription details.
  - Consent to health information processing is required.
  - Only one prescription can be attached; it can be replaced before ordering.
- Card payment:
  - OTC orders are charged at checkout.
  - Rx orders are only authorised, then captured on pharmacist approval or released on rejection.
  - Failed payments show a clear error and can be retried.
- Order confirmation:
  - Customer sees an order number and gets a confirmation email without health details.
  - Stock for the order is reserved so it cannot be oversold.

**Related:** NFR-008, NFR-010, NFR-014, NFR-015, NFR-017, NFR-020

### REQ-FR-04 · approved · source: requirements:v1 (My orders)

Customers see their order history and receive email status updates for prescription decisions and shipping.

- Order history:
  - Orders newest first with number, date, total and status.
  - Order page shows items, address, totals, prescription review status and tracking number.
  - Customers cannot open anyone else's order.
- Email status updates:
  - Email when a prescription is approved or rejected, with the reason if rejected.
  - Email when an order ships, with carrier and tracking number.
  - An email failure does not block the status change.

**Related:** NFR-003, NFR-009, NFR-018

### REQ-FR-05 · approved · source: requirements:v1 (Pharmacist review)

Pharmacists work a review queue and approve or reject prescriptions. Rx orders cannot ship before approval.

- Prescription review queue:
  - Orders awaiting review, oldest first, with the prescription and items.
  - Pharmacists approve, or reject with a reason.
  - Counselling notes can be added, visible only to pharmacists and admins.
  - Decisions record who and when.
- Block shipping before approval:
  - Staff cannot mark an Rx order as shipped until a pharmacist has approved it.
  - Approved orders can then be packed and shipped.

**Related:** NFR-003, NFR-011, NFR-015

### REQ-FR-06 · approved · source: requirements:v1 (Admin area)

Admin and staff manage products (single and CSV import), stock, orders and shipping.

- Product management:
  - Add, edit and deactivate products with name, description, price, image and OTC or Rx-required flag.
  - Invalid entries are refused with field errors.
  - Staff must attest that no product is a controlled substance.
- CSV product import:
  - Valid rows are created or updated.
  - Invalid rows, including those missing the OTC or Rx flag, are skipped and listed with row number and reason.
- Stock control:
  - Staff set and adjust stock per product; the shop reflects it.
  - Zero stock shows as unavailable.
  - Stock reserved by cancelled or rejected orders is returned.
- Order and shipping management:
  - List and filter orders by status, open details, enter carrier and tracking number when marking shipped.
  - Non-pharmacist staff cannot open prescription files or clinical notes unless granted access.

**Related:** NFR-003, NFR-013, NFR-017

### REQ-FR-07 · approved · source: requirements:v1 (Settings & compliance)

Admin-configurable tax, shipping and licensed states, an immutable audit log, editable privacy policy content, and setup and staff guides.

- Tax, shipping and states:
  - Admin sets flat or per-state tax, flat or simple shipping, and licensed states.
  - Admin records pharmacy licence details and pharmacist-in-charge.
  - Existing orders keep the values they were placed with.
- Audit log:
  - Every view, download, approval and rejection of prescription data is recorded with who, what and when.
  - Admin can filter by user, order and date range.
  - Entries cannot be edited or deleted.
- Privacy policy content:
  - Shown from admin-editable content (the pharmacy supplies the wording).
  - Linked at sign-up and must be accepted.
- Setup and usage guides:
  - Setup guide: requirements, configuration with placeholder values, first run, first admin account, launch checklist.
  - Short staff guide explains the admin and review screens.

**Related:** NFR-010, NFR-011, NFR-014, NFR-021, NFR-022

### NFR-001 · approved · source: requirements:v1 NFR-001

Security: passwords are stored only as salted hashes.

- Customer and staff passwords stored only as salted hashes.
- Can never be read in plain form, even by an administrator inspecting the data store.

**Related:** REQ-FR-01

### NFR-002 · approved · source: requirements:v1 NFR-002

Security: sessions end on sign-out, inactivity or account deactivation.

- Sessions end on sign-out, after a period of inactivity, or when an admin deactivates the account.
- Protected pages then require sign-in again.

**Related:** REQ-FR-01

### NFR-003 · approved · source: requirements:v1 NFR-003

Security: role-based access for customers, pharmacists and admin/staff.

- Each role reaches only the screens and data it allows.
- Customers cannot open admin or pharmacist pages or another customer's order.
- Non-pharmacist staff cannot open prescription files or clinical notes unless granted access.

**Related:** REQ-FR-01, REQ-FR-04, REQ-FR-05, REQ-FR-06

### NFR-004 · approved · source: requirements:v1 NFR-004

Security: sign-in and reset messages do not reveal whether an account exists.

- Failed sign-in and password reset requests show messages that do not reveal whether an email has an account.
- Reset and verification links expire and cannot be reused.

**Related:** REQ-FR-01

### NFR-005 · approved · source: requirements:v1 NFR-005

Security: staff can optionally turn on multi-factor sign-in.

- Pharmacists and admin/staff can choose to turn on a second sign-in factor.
- Offered but not forced in this version.

**Related:** REQ-FR-01

### NFR-006 · approved · source: requirements:v1 NFR-006

Security: prescription files are private and encrypted at rest.

- Files kept in private storage, encrypted at rest, with no public web address.
- Pharmacists open them only through short-lived authorised links.

**Related:** REQ-SVC, REQ-FR-03

### NFR-007 · approved · source: requirements:v1 NFR-007

Security: all traffic is encrypted in transit.

- All data between the browser and the service is encrypted.
- Plain HTTP requests are refused or redirected.

### NFR-008 · approved · source: requirements:v1 NFR-008

Security: no card data stored by the pharmacy system.

- Full card numbers and security codes are never stored.
- Card details are handled by the payment provider.

**Related:** REQ-SVC, REQ-FR-03

### NFR-009 · approved · source: requirements:v1 NFR-009

Privacy: health details are kept out of emails.

- Emails such as order confirmations contain no medication names or other health details.
- Only what is needed to identify the order is included.

**Related:** REQ-FR-03, REQ-FR-04

### NFR-010 · approved · source: requirements:v1 NFR-010

Privacy: privacy policy acceptance and health data consent are required.

- Customers must accept the privacy policy to sign up.
- Customers must consent before submitting health information.
- The consent and its time are recorded on the order.

**Related:** REQ-FR-01, REQ-FR-03, REQ-FR-07

### NFR-011 · approved · source: requirements:v1 NFR-011

Compliance: audit trail of access to prescription data.

- Every view, download, approval and rejection of prescription data is logged with who, what and when.
- Admin can filter the log.
- No one can edit or delete entries through the application.

**Related:** REQ-FR-05, REQ-FR-07

### NFR-012 · approved · source: requirements:v1 NFR-012

Compliance: HIPAA is the target, with US-region hosting. The build does not claim compliance.

- Prescription and health data are treated as protected health information, with HIPAA as the target.
- Hosted in a US region on a HIPAA-eligible cloud.
- A formal HIPAA review and vendor agreements happen outside this build.
- The build does not claim compliance.

**Related:** REQ-TECH, REQ-SVC

### NFR-013 · approved · source: requirements:v1 NFR-013

Compliance: only OTC and Rx items; no controlled substances.

- Every catalog item must be flagged OTC or Rx-required, with no option for controlled substances.
- Staff must attest that an item is not a controlled substance before it becomes visible.

**Related:** REQ-FR-02, REQ-FR-06

### NFR-014 · approved · source: requirements:v1 NFR-014

Compliance: US-only delivery to licensed states, in USD.

- Delivery limited to US addresses in states where the pharmacy is licensed.
- Prices and charges are in USD.

**Related:** REQ-FR-03, REQ-FR-07

### NFR-015 · approved · source: requirements:v1 NFR-015

Compliance: Rx orders are not shipped or charged until a pharmacist approves.

- Rx orders are never shipped or charged until a pharmacist approves.
- Card authorisation is released on rejection.
- Review must finish within the card authorisation window of about 7 days.
- Target: review completed within about 7 days of card authorisation.

**Related:** REQ-FR-03, REQ-FR-05, REQ-SVC

### NFR-016 · approved · source: requirements:v1 NFR-016

Scalability: small-scale load.

- Supports a catalog of hundreds of products and up to a few hundred orders per day.
- Target: hundreds of products; up to a few hundred orders per day.

### NFR-017 · approved · source: requirements:v1 NFR-017

Availability: stock cannot be oversold.

- Ordered quantities are reserved or reduced at order placement.
- Reserved stock is returned when an order is cancelled or rejected.

**Related:** REQ-FR-02, REQ-FR-03, REQ-FR-06

### NFR-018 · approved · source: requirements:v1 NFR-018

Availability: an email failure does not block orders.

- If an email fails to send, the order or prescription status change still completes.
- The failure is logged for staff.

**Related:** REQ-FR-04

### NFR-019 · approved · source: requirements:v1 NFR-019

Compatibility: works on phones and desktops.

- Responsive website usable on phone-sized screens without horizontal scrolling when browsing and searching.
- Works on desktops.

**Related:** REQ-FR-02

### NFR-020 · approved · source: requirements:v1 NFR-020

Usability: prescription uploads are limited by type and size.

- Accepts only PDF, JPG or PNG files within a stated size limit.
- Other types or oversized files are rejected with a clear message.
- The input does not state the actual size limit.

**Related:** REQ-FR-03

### NFR-021 · approved · source: requirements:v1 NFR-021

Maintainability: documentation uses placeholder-only secrets and includes a launch checklist.

- Setup documentation names configuration values using angle-bracket placeholders and never real secrets.
- Includes a launch checklist of items outside the build.

**Related:** REQ-FR-07

### NFR-022 · approved · source: requirements:v1 NFR-022

Maintainability: admin edits policy text and settings without code changes.

- Privacy policy wording, tax, shipping and licensed states are changed by admin in the app.
- Existing orders keep the values they were placed with.

**Related:** REQ-FR-07
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-11-27

**Capabilities in scope:** Customer account sign-up and login, Age 18+ confirmation at sign-up, Product catalog browsing with search, Product pages flagged OTC or Rx-required, Shopping cart, Order placement with US delivery address, Prescription upload or prescriber details on Rx orders, Customer order history dashboard, Product and stock entry screens for the pharmacy, Basic setup and usage documentation, Items flagged OTC or Rx-required, No controlled substances in the catalog, Prices shown in USD, Delivery addresses limited to the US

**Additional requirements:**

- only 1 prescription is allowed

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | The analyst assumed a Next.js API, but the available backend option is FastAPI, so I changed it. It fits the rules you described: Rx review states, payment captured only after pharmacist approval, role checks for customer, pharmacist and staff, and audit logging of who viewed which prescription. A few hundred orders a day is well within what one FastAPI service handles. Python also makes CSV catalog import simple. |
| cloud | AWS | You need a HIPAA-eligible, US-region host. AWS signs a BAA and covers the pieces this product needs: private encrypted S3 storage for prescription files, a managed encrypted PostgreSQL database, and private networking. It matches the analyst's assumption and keeps all PHI in one US-based environment. |
| database | PostgreSQL | Your data is relational: products, inventory, carts, orders, prescriptions, approvals and users with roles. Orders and stock counts need transactional accuracy. PostgreSQL on AWS is HIPAA-eligible, supports encryption at rest, and handles hundreds of products and a few hundred orders a day easily. It can also hold the audit log and use built-in text search for the catalog, so no separate search service is needed. |
| frontend | React | Customers will use the shop on phones and desktops, and you ruled out a native app, so a responsive React site covers browsing, cart, checkout and Rx upload. Pharmacists and staff can use the same React codebase for their review queue and admin area, which helps the 3-month timeline. The analyst assumed Next.js, which is built on React. I kept React as the listed option and did not add Next.js's server-side layer, because the API now lives in the backend. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Customer accounts and access control

Sign-up, sign-in and role-based access for customers, pharmacists and admin/staff. Assumptions: customers must be 18+ and verify their email; auth is email/password; staff MFA is optional (offered, not forced); pharmacist and staff accounts are created by an admin, not through public sign-up. Out of scope: social login, SMS.

### US-001: Sign up with age confirmation

**Priority:** critical

> As a new customer, I want to create an account with my email and password and confirm I am 18 or older, so that I can buy from the pharmacy.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | I am on the sign-up page | I submit a valid email, a password meeting the stated rules and tick the 'I am 18 or older' confirmation | an account is created in an unverified state and a verification email is sent to me |
| AC-002 | I am on the sign-up page | I submit without the 18+ confirmation | no account is created and a message tells me I must be 18 or older |
| AC-003 | an account already exists for an email | someone signs up with the same email | no second account is created and the user is told to sign in or reset their password |
| AC-004 | an account has been created | the data store is inspected by an administrator | the password is stored only as a salted hash, never in readable form |

### US-002: Verify email before purchasing

**Priority:** high

> As a customer, I want to verify my email address through a link, so that the pharmacy can reach me about my orders and prescriptions.

| ID | Given | When | Then |
|---|---|---|---|
| AC-005 | I have received a verification email | I open the link before it expires | my account becomes verified |
| AC-006 | my account is not verified | I try to check out | I am blocked and offered to resend the verification email |
| AC-007 | my verification link has expired or was already used | I open it | I see a clear message and can request a new link |

### US-003: Sign in, sign out and session expiry

**Priority:** critical

> As a registered user, I want to sign in, sign out and have idle sessions end automatically, so that my account and health information stay protected.

| ID | Given | When | Then |
|---|---|---|---|
| AC-008 | I have a verified account | I sign in with correct credentials | I reach my account area, and a customer, pharmacist or admin only sees the areas permitted for their role |
| AC-009 | I enter wrong credentials | I submit the form | I am refused with a message that does not reveal whether the email exists |
| AC-010 | I am signed in | I sign out or remain inactive past the session time limit | my session ends and protected pages require sign-in again |
| AC-011 | an admin deactivates an account | that user next makes a request | their existing session is ended and they cannot sign in |
| AC-012 | a customer is signed in | they request an admin or pharmacist page or another customer's order | access is denied |

### US-004: Password reset

**Priority:** medium

> As a registered user, I want to reset a forgotten password by email, so that I can regain access without staff help.

| ID | Given | When | Then |
|---|---|---|---|
| AC-013 | I request a reset for my email | I submit the form | a time-limited reset link is emailed if the account exists, and the page shows the same message either way |
| AC-014 | I open a valid reset link | I set a new password | the old password stops working and the link cannot be reused |

### US-005: Optional MFA for staff

**Priority:** low

> As a pharmacist or admin/staff user, I want to optionally enable multi-factor authentication on my account, so that access to prescriptions and orders is better protected.

| ID | Given | When | Then |
|---|---|---|---|
| AC-015 | I am signed in as staff | I enable MFA in my profile and complete the setup check | future sign-ins require a second factor in addition to my password |
| AC-016 | I have not enabled MFA | I sign in | I can sign in with email and password only (MFA is optional in this version) |

## EPIC-002: Catalog browsing and product pages

Public browsing of a catalog of hundreds of OTC and Rx-required products with search. Prices in USD. Assumption: no controlled substances appear in the catalog; every item is flagged OTC or Rx-required. No drug interaction checks or pharmacist chat.

### US-006: Browse and search the catalog

**Priority:** critical

> As a visitor or customer, I want to browse products and search by name or keyword, so that I can find what I need quickly.

| ID | Given | When | Then |
|---|---|---|---|
| AC-017 | products exist in the catalog | I open the catalog | I see a paged list showing name, image if present, price in USD and an OTC or Rx-required label |
| AC-018 | products exist | I search for a term matching a product name or description | matching products are listed, and a 'no results' message appears when none match |
| AC-019 | a product is inactive or hidden by staff | I browse or search | it does not appear |
| AC-020 | I use a phone-sized screen | I browse and search | the pages are usable without horizontal scrolling |

### US-007: View a product page with OTC or Rx flag

**Priority:** high

> As a visitor or customer, I want to see product details and whether a prescription is required, so that I know what I must provide before buying.

| ID | Given | When | Then |
|---|---|---|---|
| AC-021 | I open a product page | it loads | I see name, description, price in USD, stock availability and a clear OTC or Rx-required flag |
| AC-022 | a product is Rx-required | I view it | a notice explains that a prescription reviewed by a pharmacist is needed and payment is taken only after approval |
| AC-023 | a product is out of stock | I view it | it is shown as unavailable and cannot be added to the cart |

### US-008: No controlled substances in the catalog

**Priority:** high

> As a pharmacist-in-charge, I want the catalog to hold only OTC and Rx-required items, never controlled substances, so that the pharmacy stays within what it agreed to sell online.

| ID | Given | When | Then |
|---|---|---|---|
| AC-024 | staff create or import a product | they save it | the product must be flagged OTC or Rx-required and there is no option to mark it as a controlled substance |
| AC-025 | staff attest that an item is not a controlled substance | they save a product | the attestation is required before the product can be made visible |

## EPIC-003: Shopping cart

Cart for adding products and reviewing totals. Assumption (from the added requirement 'only 1 prescription is allowed'): see the Prescription epic; the cart permits at most one Rx-required product per order.

### US-009: Manage cart contents

**Priority:** critical

> As a customer, I want to add, change and remove items in my cart, so that I can review what I will buy.

| ID | Given | When | Then |
|---|---|---|---|
| AC-026 | I am viewing an in-stock product | I add it to the cart | it appears in the cart with quantity and line price in USD |
| AC-027 | I have items in the cart | I change a quantity or remove an item | the cart and subtotal update immediately |
| AC-028 | I request more than the available stock | I update the quantity | the change is refused with a message showing the available amount |
| AC-029 | I add items and later return signed in | I open the cart | my cart contents are still there |

### US-010: Limit one prescription item per order

**Priority:** high

> As a customer, I want to be told clearly when I try to add a second Rx-required product, so that I understand an order supports only one prescription.

| ID | Given | When | Then |
|---|---|---|---|
| AC-030 | my cart already holds an Rx-required product | I try to add a different Rx-required product | it is not added and a message explains that only one prescription is allowed per order and to place a separate order |
| AC-031 | my cart holds one Rx-required product and OTC products | I view the cart | all items are accepted and the Rx-required item is marked as needing a prescription |

## EPIC-004: Checkout and order placement

Checkout with a US delivery address, simple tax and shipping, and card payment through Stripe in USD. Assumptions: the pharmacy ships only to states where it is licensed, and must supply licence details and its pharmacist-in-charge; sales tax is a flat or per-state rate set by admin; shipping is a flat or simple rate set by admin with no live carrier rates; Stripe's acceptance of pharmacy merchants is unverified and another processor may be needed; no insurance, HSA/FSA or other payment methods. Stripe credentials are supplied as configuration (<your-stripe-secret-key>, <your-stripe-webhook-secret>).

### US-011: Enter a US delivery address

**Priority:** critical

> As a customer, I want to give a delivery address within the US, so that my order can be shipped to me.

| ID | Given | When | Then |
|---|---|---|---|
| AC-032 | I am at checkout | I enter name, street, city, state, ZIP and phone | the address is validated for required fields and a US state and ZIP format |
| AC-033 | I choose a country or territory outside the US | I submit the address | it is rejected with a message that delivery is US-only |
| AC-034 | the pharmacy has a configured list of licensed states | I enter an address in a state not on that list | checkout is blocked with a message that the pharmacy cannot ship there |
| AC-035 | I have a previous address | I check out again | I can reuse it or enter a new one |

### US-012: See totals with tax and shipping

**Priority:** high

> As a customer, I want to see subtotal, tax, shipping and total in USD before paying, so that I know exactly what I will be charged.

| ID | Given | When | Then |
|---|---|---|---|
| AC-036 | an admin has configured tax and shipping rates | I reach the review step | I see subtotal, tax for my delivery state, shipping and total, all in USD |
| AC-037 | no tax rate is configured for my state | I review the order | the default flat rate applies, or if none exists the order shows zero tax and admin is able to see this gap in settings |

### US-013: Pay by card with capture after Rx approval

**Priority:** critical

> As a customer, I want to pay by card and, for prescription orders, only be charged once the pharmacist approves, so that I am not charged for something that cannot be dispensed.

| ID | Given | When | Then |
|---|---|---|---|
| AC-038 | my order contains only OTC items | I submit valid card details | the card is charged and the order is marked paid |
| AC-039 | my order contains an Rx-required item | I submit valid card details and the prescription | the card is authorised only, the order is marked 'awaiting pharmacist review' and no money is captured |
| AC-040 | the pharmacist approves the prescription | approval is saved | the authorised amount is captured and the order moves to 'ready to fulfil' |
| AC-041 | the pharmacist rejects the prescription | rejection is saved | the authorisation is released, the order is cancelled and I am notified |
| AC-042 | card payment fails or is declined | I submit | no order is created as paid, I see a clear error and can retry |
| AC-043 | card numbers are entered | the order is stored | the pharmacy system stores no full card number or security code |

### US-014: Place order and receive confirmation

**Priority:** high

> As a customer, I want to receive an on-screen and emailed confirmation, so that I know my order was received.

| ID | Given | When | Then |
|---|---|---|---|
| AC-044 | I complete checkout successfully | the order is placed | I see an order number and an email confirmation is sent to my verified address |
| AC-045 | the order is placed | stock is checked | stock for the ordered quantities is reserved or reduced so it cannot be oversold |
| AC-046 | the order is placed | I look at the email | it does not include medication names or other health details beyond what is needed to identify the order |

## EPIC-005: Prescription submission and pharmacist review

Core Rx flow. Added requirement: only 1 prescription is allowed. Interpretation (assumption, to confirm): each order carries exactly one prescription, so an order may contain at most one Rx-required product; the same prescription cannot be attached to several Rx products. If the intended meaning was different (for example one active prescription per customer), this epic needs revisiting. Assumptions: pharmacist review is required before fulfilment; refill requests, pharmacy-to-pharmacy transfer, drug interaction checks and pharmacist chat are not in this version. Prescription files are PHI (see the PHI epic).

### US-015: Provide one prescription with an Rx order

**Priority:** critical

> As a customer, I want to upload my prescription or give my prescriber's details when my order has an Rx-required item, so that the pharmacist can verify it.

| ID | Given | When | Then |
|---|---|---|---|
| AC-047 | my cart has an Rx-required item | I reach checkout | I must either upload one prescription file or enter prescriber name, phone and prescription details before I can place the order |
| AC-048 | I upload a file | it is a PDF, JPG or PNG within the stated size limit | it is accepted and stored privately; other types or oversized files are rejected with a message |
| AC-049 | I have already attached a prescription to this order | I try to attach another | I am told only 1 prescription is allowed per order and may replace the existing one before placing the order |
| AC-050 | my cart has only OTC items | I check out | no prescription is requested |
| AC-051 | I choose prescriber details instead of a file | I submit | the details are saved with the order for pharmacist verification |

### US-016: Pharmacist reviews and decides

**Priority:** critical

> As a pharmacist, I want to see a queue of orders awaiting prescription review and approve or reject each one, so that only valid prescriptions are dispensed.

| ID | Given | When | Then |
|---|---|---|---|
| AC-052 | I am signed in as a pharmacist | I open the review queue | I see orders awaiting review, oldest first, with the prescription file or prescriber details and the ordered items |
| AC-053 | I am reviewing an order | I approve it | the decision, my name and time are recorded, payment is captured and the order becomes ready to fulfil |
| AC-054 | I am reviewing an order | I reject it | I must enter a reason, the order is cancelled, payment authorisation is released and the customer is notified by email |
| AC-055 | I am reviewing an order | I add a counselling note | the note is saved on the order and visible to pharmacists and admins only |
| AC-056 | I am a customer or non-pharmacist staff user | I try to open the prescription review queue or file | access is denied |

### US-017: No fulfilment before approval

**Priority:** critical

> As a admin/staff, I want the system to block shipping of Rx orders until a pharmacist approves, so that no unreviewed prescription item leaves the pharmacy.

| ID | Given | When | Then |
|---|---|---|---|
| AC-057 | an order has an Rx-required item that is not yet approved | I try to mark it shipped | the action is refused with a message that pharmacist approval is required |
| AC-058 | an order is approved | I open it | I can mark it packed and shipped |

## EPIC-006: Customer order history and notifications

Customers see their orders and receive email updates through SendGrid (<your-sendgrid-api-key> configured). No SMS. Refill requests are not in this version.

### US-018: View order history

**Priority:** high

> As a customer, I want to see my past and current orders with their status, so that I can track what I bought and what is pending.

| ID | Given | When | Then |
|---|---|---|---|
| AC-059 | I am signed in and have placed orders | I open my order dashboard | I see my orders newest first with number, date, total in USD and status |
| AC-060 | I open one of my orders | the page loads | I see items, address, totals, prescription review status and the tracking number when available |
| AC-061 | I have no orders | I open the dashboard | I see an empty-state message with a link to the catalog |
| AC-062 | I try to open another customer's order by changing the address | the page loads | access is denied |

### US-019: Email status updates

**Priority:** medium

> As a customer, I want to be emailed when my order or prescription status changes, so that I do not have to keep checking the site.

| ID | Given | When | Then |
|---|---|---|---|
| AC-063 | my prescription is approved or rejected | the decision is saved | I receive an email stating the outcome and, if rejected, the reason |
| AC-064 | staff mark my order shipped with a tracking number | the status is saved | I receive an email with the carrier and tracking number |
| AC-065 | an email fails to send | the failure occurs | the order status change still completes and the failure is logged for staff |

## EPIC-007: Admin area: products, stock, orders and settings

Built-in admin area for staff; the system is standalone with no link to an existing pharmacy system. Catalog is entered manually or via CSV import. Shipping is a manually entered carrier tracking number with no live carrier integration.

### US-020: Create and edit products

**Priority:** critical

> As a admin/staff, I want to add and edit products with name, description, price, image and OTC or Rx-required flag, so that the catalog is accurate.

| ID | Given | When | Then |
|---|---|---|---|
| AC-066 | I am signed in as admin/staff | I save a product with all required fields | it is stored and appears in the catalog if set active |
| AC-067 | I leave a required field blank or enter a negative price | I save | the save is refused with field-level errors |
| AC-068 | I deactivate a product | customers browse | it is hidden but past orders still show it |
| AC-069 | I am a customer | I request an admin product screen | access is denied |

### US-021: Import products by CSV

**Priority:** medium

> As a admin/staff, I want to import products from a CSV file, so that I can load hundreds of products without typing each one.

| ID | Given | When | Then |
|---|---|---|---|
| AC-070 | I upload a CSV in the documented format | the import runs | valid rows create or update products and I see a count of rows imported |
| AC-071 | some rows are invalid, including rows missing the OTC or Rx flag | the import runs | those rows are skipped and listed with the row number and reason |

### US-022: Enter and adjust stock

**Priority:** critical

> As a admin/staff, I want to set and adjust stock quantities per product, so that customers can only buy what is available.

| ID | Given | When | Then |
|---|---|---|---|
| AC-072 | I open a product's stock | I enter a new quantity | availability on the storefront reflects it |
| AC-073 | stock reaches zero | a customer views the product | it is shown as unavailable |
| AC-074 | an order is cancelled or rejected | the cancellation is saved | its reserved stock is returned |

### US-023: Manage orders and shipping status

**Priority:** high

> As a admin/staff, I want to view orders, update status and enter a carrier tracking number, so that customers know when their order ships.

| ID | Given | When | Then |
|---|---|---|---|
| AC-075 | orders exist | I open the order list | I can filter by status and open an order's details |
| AC-076 | an order is approved or OTC-only and paid | I enter a carrier and tracking number and mark it shipped | the status and tracking number are saved and shown to the customer |
| AC-077 | I am admin/staff but not a pharmacist | I view an order | I cannot open the prescription file or clinical notes unless my role has been granted that access |

### US-024: Configure tax, shipping and licensed states

**Priority:** high

> As a admin, I want to set tax rates, shipping rates and the states the pharmacy is licensed to ship to, so that checkout reflects the pharmacy's actual rules.

| ID | Given | When | Then |
|---|---|---|---|
| AC-078 | I am signed in as admin | I save a flat or per-state tax rate and a flat or simple shipping rate | new orders use them and existing orders keep the values they were placed with |
| AC-079 | I edit the list of licensed states | I save | checkout accepts addresses only in those states |
| AC-080 | I open settings | I view pharmacy details | I can record the pharmacy licence details and pharmacist-in-charge, which the pharmacy must supply before launch |

## EPIC-008: Protection of prescription and health data (PHI)

Prescription uploads and health data are treated as PHI with HIPAA as the target. Assumption: a formal HIPAA compliance review and business associate agreements with vendors (cloud host, email, payment) are needed and happen outside this build; this build does not claim compliance. Hosting in a US region on a HIPAA-eligible cloud with private encrypted object storage for files.

### US-025: Encrypt and restrict prescription files

**Priority:** critical

> As a customer, I want my prescription and health data to be encrypted and visible only to authorised people, so that my private information stays confidential.

| ID | Given | When | Then |
|---|---|---|---|
| AC-081 | I upload a prescription | it is stored | it is held in private storage that is encrypted at rest with no public web address |
| AC-082 | any page or API is used | data is sent between my browser and the service | it is encrypted in transit and plain HTTP requests are refused or redirected |
| AC-083 | a pharmacist is signed in and opens a prescription | the file is delivered | it is served through a short-lived authorised link and not a permanent public one |
| AC-084 | a user without pharmacist or authorised staff rights | they request a prescription file directly | access is denied |

### US-026: Audit log of access to PHI

**Priority:** high

> As a admin, I want every view, download, approval and rejection of prescription data to be logged, so that access can be reviewed.

| ID | Given | When | Then |
|---|---|---|---|
| AC-085 | a pharmacist or staff user opens a prescription or order health details | the access occurs | an entry records who, what and when |
| AC-086 | I am admin | I open the audit log | I can filter by user, order and date range |
| AC-087 | any user | they try to edit or delete audit entries through the application | it is not possible |

### US-027: Privacy policy and consent

**Priority:** high

> As a customer, I want to read the privacy policy and give consent before submitting health information, so that I know how my data is used.

| ID | Given | When | Then |
|---|---|---|---|
| AC-088 | I am signing up | I view the form | a link to the privacy policy is shown and I must accept it to create the account |
| AC-089 | I am about to submit a prescription | I reach that step | I must tick a consent to the processing of my health information, and the consent with its time is recorded on the order |
| AC-090 | the privacy policy text | the pharmacy provides it | it is displayed from admin-editable content, as the policy wording is supplied by the pharmacy and its legal adviser |

## EPIC-009: Basic setup and usage documentation

Lightweight documentation for the MVP. Any secret in examples is a placeholder only.

### US-028: Setup guide

**Priority:** medium

> As a developer or operator, I want a setup guide covering requirements, configuration and first run, so that I can deploy the site in a US-region environment.

| ID | Given | When | Then |
|---|---|---|---|
| AC-091 | I have the repository and a fresh environment | I follow the guide | I can start the app with a database, private encrypted file storage and the first admin account |
| AC-092 | the guide lists configuration values | I read it | it names the Stripe secret key, Stripe webhook secret and SendGrid API key settings using angle-bracket placeholders such as <your-stripe-secret-key>, never real values |
| AC-093 | the guide | I read the launch checklist | it lists items outside this build: licence details, pharmacist-in-charge, HIPAA review, vendor BAAs and confirmation that the payment processor accepts pharmacy merchants |

### US-029: Usage guide for staff

**Priority:** low

> As a pharmacist or admin/staff, I want a short guide to the admin and review screens, so that I can run daily tasks without developer help.

| ID | Given | When | Then |
|---|---|---|---|
| AC-094 | I am a new staff member | I read the guide | it explains adding products, CSV format, stock, prescription review, shipping and tracking entry, and tax, shipping and licensed-state settings |
<!-- sdlc:auto:end epics -->

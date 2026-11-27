# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-OVERVIEW · approved · source: architecture:v1

Maya-test is an online pharmacy shop with a React 19 SPA and a FastAPI 0.115 modular-monolith API on AWS in a US region. PostgreSQL 16 holds the data, catalog full-text search and the append-only audit log. The design targets HIPAA but does not claim compliance.

- SPA and API are served from two different origins and talk over HTTPS.
- Authentication uses opaque server-side session tokens sent as Bearer headers.
- Prescription files go to a private, KMS-encrypted S3 bucket. They are opened only through 60-second presigned links, and each access is logged in the audit log.
- Stripe handles card payment:
  - OTC orders are charged at checkout.
  - Rx orders are authorised with manual capture. They are captured on pharmacist approval or released on rejection or expiry.
- SendGrid sends status emails with no health details. An email failure never blocks a status change.
- Stock is reserved under row locks when payment starts.
- One prescription per order is enforced in the cart rule and by a unique constraint on prescriptions.order_id.
- Status: approved, version 1.

### ARCH-COMP-web_app · approved · source: architecture:component:web_app

Web App (React 19): a responsive SPA for customers and for pharmacists and staff. It holds the session token and uses Stripe.js so card data never reaches our servers.

- Customer screens: browse, cart, checkout, Rx upload, order history.
- Pharmacist and staff screens: review queue, products, stock, orders, settings, audit log.
- Holds the session token and sends it as a Bearer header.
- Reads the API base URL from VITE_API_BASE_URL.
- Uses Stripe.js for card entry.

**Related:** ARCH-TECH-FRONTEND, ARCH-COMP-payment_provider

### ARCH-COMP-api_auth · approved · source: architecture:component:api_auth

Auth and Accounts module (FastAPI 0.115) handles sign-up, verification, login, sessions, password reset, optional staff MFA, role checks and deactivation.

- Sign-up with 18+ confirmation and privacy acceptance.
- Email verification.
- Login and logout.
- Idle-session expiry.
- Password reset.
- Optional staff TOTP MFA.
- Role checks and account deactivation.
- Opaque session tokens stored hashed in the database.

**Related:** ARCH-PATH-SIGNIN, ARCH-EP-AUTH, ARCH-DATA-IDENTITY

### ARCH-COMP-api_catalog · approved · source: architecture:component:api_catalog

Catalog module (FastAPI 0.115) serves the public product list and detail with PostgreSQL full-text search.

- Public product list and detail.
- PostgreSQL full-text search.
- OTC or Rx flag.
- Inactive products are hidden.
- Stock availability is shown.

**Related:** ARCH-EP-CATALOG, ARCH-DATA-CATALOG

### ARCH-COMP-api_orders · approved · source: architecture:component:api_orders

Cart, Checkout and Orders module (FastAPI 0.115) covers cart rules, address and state validation, quoting, stock reservation, Stripe PaymentIntent creation, order completion, history and stock return on cancellation.

- Cart with the one-Rx-product rule.
- US address and licensed-state validation.
- Tax and shipping quote.
- Draft order.
- Stock reservation.
- Stripe PaymentIntent: automatic capture for OTC, manual capture for Rx.
- Order completion.
- Order history.
- Stock return on cancellation.

**Related:** ARCH-PATH-CHECKOUT, ARCH-EP-CART-CHECKOUT, ARCH-EP-ORDERS, ARCH-DATA-ORDERS

### ARCH-COMP-api_prescriptions · approved · source: architecture:component:api_prescriptions

Prescription and Pharmacist Review module (FastAPI 0.115) stores one prescription per order, runs the review queue and decisions, and controls file access and the ship block.

- Validates and stores one prescription per order (file or prescriber details) with health-data consent.
- Review queue.
- Approve and reject decisions.
- Counselling notes.
- Stripe capture or release.
- Presigned file links.
- Ship-block rule for unapproved Rx orders. The ship endpoint itself is exposed under /admin/orders/{id}/ship.

**Related:** ARCH-PATH-DECISION, ARCH-PATH-RXACCESS, ARCH-EP-REVIEW, ARCH-DATA-RX-AUDIT

### ARCH-COMP-api_admin · approved · source: architecture:component:api_admin

Admin module (FastAPI 0.115) covers products, stock, orders and shipping, settings, content, staff users and the email-failure list.

- Product CRUD with controlled-substance attestation.
- CSV import.
- Stock adjustment.
- Order list and shipping with tracking number.
- Tax, shipping and licensed-state settings.
- Pharmacy licence details.
- Privacy policy content.
- Staff user management.
- Email-failure list.

**Related:** ARCH-EP-ADMIN-OPS, ARCH-EP-ADMIN-CONFIG

### ARCH-COMP-api_audit · approved · source: architecture:component:api_audit

Audit module (FastAPI 0.115) writes append-only audit entries for prescription data access and decisions, and serves a filtered read view to admin.

- Records who, what, when and which order.
- Covers every view, download, approval and rejection of prescription data.
- Serves a filtered read view to admin (GET /admin/audit-log).
- No write endpoints exist.

**Related:** ARCH-PATH-RXACCESS, ARCH-DATA-RX-AUDIT

### ARCH-COMP-email_service · approved · source: architecture:component:email_service

Notification module (FastAPI 0.115) renders health-detail-free templates and sends through SendGrid in background tasks. Failures never block status changes.

- Renders email templates that carry no health details.
- Sends through SendGrid in background tasks.
- Records every attempt in email_log.
- Swallows failures so status changes still complete.
- Failed sends are listed for staff via GET /admin/email-failures.

**Related:** ARCH-COMP-email_provider, NFR-009

### ARCH-COMP-database · approved · source: architecture:component:database

Relational database (PostgreSQL 16), encrypted at rest, holding all application data and providing full-text search and transactional stock handling.

- Stores users, sessions, products, stock, carts, orders, prescriptions, settings, content, email log and audit log.
- Provides full-text search.
- Provides transactional stock handling.
- Encrypted at rest.

**Related:** ARCH-TECH-DATABASE, ARCH-DATA-IDENTITY, ARCH-DATA-CATALOG, ARCH-DATA-ORDERS, ARCH-DATA-RX-AUDIT, ARCH-DATA-CONFIG

### ARCH-COMP-file_storage · approved · source: architecture:component:file_storage

Prescription file storage on Amazon S3: a private, KMS-encrypted, US-region bucket with no public access, reached only through short-lived presigned URLs.

- Private bucket, KMS-encrypted, US region, no public access.
- Objects are reached only through presigned URLs issued by the API after a role check.

**Related:** ARCH-TECH-STORAGE, ARCH-PATH-RXACCESS

### ARCH-COMP-payment_provider · approved · source: architecture:component:payment_provider

Card payments via Stripe: Stripe.js card entry, USD PaymentIntents, manual capture for Rx orders and webhook confirmation.

- Card entry via Stripe.js.
- PaymentIntents in USD.
- Manual capture for Rx orders.
- Capture or cancel on pharmacist decision.
- Webhook confirmation (POST /webhooks/stripe).

**Related:** ARCH-TECH-PAYMENTS, NFR-008

### ARCH-COMP-email_provider · approved · source: architecture:component:email_provider

Transactional email via SendGrid.

Delivers verification, reset, order, prescription-decision and shipping emails.

**Related:** ARCH-TECH-EMAIL, NFR-009

### ARCH-PATH-SIGNIN · approved · source: architecture:critical_path:sign-in

Sign-in with a server-side session and optional MFA. No cookies are used because the SPA and API live on different origins.

- Credentials are checked against the argon2 hash. Failures return a uniform error message.
- If MFA is enabled, a short-lived challenge is issued and a TOTP code must be verified.
- The API returns an opaque session token in the response body. The SPA sends it as a Bearer header on every call.
- Each request does the following:
  - validates the hashed token;
  - enforces idle timeout, active user and role;
  - updates last_seen_at.
- Logout or deactivation revokes the session on the server.

**Related:** ARCH-COMP-api_auth, ARCH-EP-AUTH

### ARCH-PATH-CHECKOUT · approved · source: architecture:critical_path:checkout

Checkout with Rx authorisation and stock reservation. The payment step locks product rows, reserves stock and creates the Stripe PaymentIntent.

- The customer creates a draft order from the cart with a US address in a licensed state.
- For an Rx order, the customer attaches exactly one prescription (file or prescriber details) with health-data consent.
- The payment step locks the product rows, reserves stock and creates a Stripe PaymentIntent in USD. Capture is manual if the order has an Rx item.
- Stripe.js confirms the card in the browser.
- The API verifies the intent status and moves the order to paid (OTC) or awaiting_review (Rx).
- The API clears the cart and emails a confirmation without health details.

**Related:** ARCH-COMP-api_orders, ARCH-COMP-api_prescriptions, ARCH-COMP-payment_provider, ARCH-EP-CART-CHECKOUT

### ARCH-PATH-DECISION · approved · source: architecture:critical_path:pharmacist-decision

Pharmacist decision with capture or release. Approval captures payment. Rejection or an expired authorisation cancels the order and returns stock.

- A pharmacist opens the oldest-first queue and views the prescription through an audited presigned link.
- Approve: captures the authorised amount in Stripe and moves the order to ready_to_fulfil.
- Reject: requires a reason, cancels the PaymentIntent, cancels the order, returns reserved stock and emails the customer.
- If capture fails because the authorisation expired, the order is cancelled, stock is returned and the customer is notified.
- All decisions are audited.
- Shipping is refused for Rx orders that are not approved.

**Related:** ARCH-COMP-api_prescriptions, ARCH-COMP-payment_provider, ARCH-EP-REVIEW

### ARCH-PATH-RXACCESS · approved · source: architecture:critical_path:audited-file-access

Audited prescription file access. The audit entry is written before a roughly 60-second presigned S3 URL is returned.

- An authorised user requests a prescription link.
- The API checks the role: pharmacist, or staff or admin with the can_view_rx grant.
- The API writes the audit entry first, then returns a presigned S3 GET URL valid for about 60 seconds.
- The bucket has no public access, so there is no permanent URL.

**Related:** ARCH-COMP-api_audit, ARCH-COMP-file_storage, ARCH-COMP-api_prescriptions

### ARCH-TECH-FRONTEND · approved · source: architecture:technology_decision:frontend

Frontend: React 19. Alternatives considered: Next.js, Vue.

- One responsive SPA serves customers on phones and desktops, and also the pharmacist review queue and admin screens.
- It is built to static files served from its own origin.
- It calls the FastAPI API through VITE_API_BASE_URL.

**Related:** ARCH-COMP-web_app

### ARCH-TECH-BACKEND · approved · source: architecture:technology_decision:backend

Backend: FastAPI 0.115. Alternatives considered: Django, Next.js API routes.

- Fits the Rx state machine, role checks, Stripe capture after approval and audit logging.
- A modular monolith is enough for a few hundred orders per day.
- Python makes CSV import simple.

### ARCH-TECH-DATABASE · approved · source: architecture:technology_decision:database

Database: PostgreSQL 16. Alternatives considered: MySQL, DynamoDB.

- Relational data with transactional stock reservation (row locks).
- Built-in full-text search (tsvector) serves the catalog.
- The same database holds the append-only audit log.
- No separate search service is needed.

**Related:** ARCH-COMP-database

### ARCH-TECH-CLOUD · approved · source: architecture:technology_decision:cloud

Cloud: AWS. Alternatives considered: Azure, Google Cloud.

- HIPAA-eligible with a BAA, US regions, KMS encryption and private networking.
- Hosts the API (ECS Fargate), RDS PostgreSQL, the SPA (S3 and CloudFront) and the prescription bucket in one US environment.

**Related:** ARCH-DEPLOY

### ARCH-TECH-STORAGE · approved · source: architecture:technology_decision:file-storage

File storage: Amazon S3 (approved). Alternatives considered: database large objects, EFS.

- Private bucket with SSE-KMS and no public access.
- 60-second presigned URLs for audited pharmacist access.
- Uploads go through the API so type and size are validated first.

**Related:** ARCH-COMP-file_storage

### ARCH-TECH-PAYMENTS · approved · source: architecture:technology_decision:payments

Payments: Stripe (approved). Alternatives considered: Braintree, Adyen.

- PaymentIntents with manual capture give authorise-then-capture for Rx orders.
- Stripe.js keeps card data off our servers (NFR-008).

**Related:** ARCH-COMP-payment_provider, NFR-008

### ARCH-TECH-EMAIL · approved · source: architecture:technology_decision:email

Email: SendGrid (approved). Alternatives considered: Amazon SES, Postmark.

Sends verification, reset, order, decision and shipping emails. Templates carry no health details (NFR-009).

**Related:** ARCH-COMP-email_provider, ARCH-COMP-email_service, NFR-009

### ARCH-DATA-IDENTITY · approved · source: architecture:entities:identity

Identity and session entities: users, sessions, email_tokens.

- users: id, email, password_hash, role, is_verified, is_active, age_confirmed_at, privacy_accepted_at, privacy_policy_version, mfa_enabled, mfa_secret_encrypted, can_view_rx, created_at
- sessions: id, user_id, token_hash, created_at, last_seen_at, expires_at, revoked_at
- email_tokens: id, user_id, purpose, token_hash, expires_at, used_at

**Related:** ARCH-COMP-api_auth, ARCH-COMP-database

### ARCH-DATA-CATALOG · approved · source: architecture:entities:catalog

Catalog and stock entities: products and stock_movements.

- products: id, sku, name, description, price_cents, image_url, rx_required, is_active, not_controlled_attested_by, not_controlled_attested_at, stock_on_hand, stock_reserved, search_vector, updated_at
- stock_movements: id, product_id, delta, reason, order_id, user_id, created_at

**Related:** ARCH-COMP-api_catalog, ARCH-COMP-database

### ARCH-DATA-ORDERS · approved · source: architecture:entities:orders

Cart and order entities: carts, cart_items, addresses, orders, order_items.

- carts: id, user_id, updated_at
- cart_items: id, cart_id, product_id, quantity
- addresses: id, user_id, full_name, street1, street2, city, state, zip, country, phone
- orders: id, order_number, user_id, status, has_rx, ship_to, subtotal_cents, tax_cents, tax_rate_bps, shipping_cents, total_cents, currency, stripe_payment_intent_id, payment_status, auth_expires_at, reserve_expires_at, health_consent_at, carrier, tracking_number, shipped_by, shipped_at, created_at
- order_items: id, order_id, product_id, product_name, unit_price_cents, quantity, rx_required
- Note: reserve_expires_at is stored on orders. The input does not describe a mechanism that acts on it.

**Related:** ARCH-COMP-api_orders, ARCH-COMP-database

### ARCH-DATA-RX-AUDIT · approved · source: architecture:entities:prescriptions-audit

Prescription, counselling note and audit entities.

- prescriptions: id, order_id, source, s3_key, original_filename, content_type, size_bytes, prescriber_name, prescriber_phone, prescription_details, review_status, reviewed_by, reviewed_at, rejection_reason, uploaded_at
  - A unique constraint on prescriptions.order_id enforces one prescription per order.
- order_notes: id, order_id, author_id, note, created_at
- audit_log: id, actor_user_id, action, order_id, entity_type, entity_id, metadata, created_at (append-only)

**Related:** ARCH-COMP-api_prescriptions, ARCH-COMP-api_audit

### ARCH-DATA-CONFIG · approved · source: architecture:entities:configuration

Configuration, content and email-log entities.

- tax_rates: id, state, rate_bps
- licensed_states: state
- app_settings: key, value, updated_by, updated_at
- content_pages: slug, title, body, version, updated_by, updated_at
- email_log: id, user_id, order_id, template, status, error, created_at

**Related:** ARCH-COMP-api_admin, ARCH-COMP-email_service

### ARCH-EP-AUTH · approved · source: architecture:endpoints:auth-and-me

Authentication, password reset, profile and MFA endpoints.

- POST /auth/signup: create an unverified customer account. Requires age_confirmed and privacy_accepted. A duplicate email returns a prompt to sign in or reset. Sends the verification email.
- POST /auth/verify-email: consume a single-use, expiring verification token.
- POST /auth/resend-verification: send a new verification link. The response is the same whether or not the account exists.
- POST /auth/login: returns an opaque session token in the body, or an MFA challenge if MFA is enabled. Failure uses one generic message.
- POST /auth/mfa/verify: complete sign-in with a TOTP code.
- POST /auth/logout: revoke the current session on the server.
- POST /auth/password-reset/request: email a time-limited reset link if the account exists. The response is always the same.
- POST /auth/password-reset/confirm: set a new password with a single-use token and revoke existing sessions.
- GET /me: current user profile and role.
- POST /me/mfa/setup: begin optional TOTP setup for pharmacist, staff or admin. Returns an otpauth URI.
- POST /me/mfa/enable: confirm the setup with a code and enable MFA.
- POST /me/mfa/disable: disable MFA after a password check (optional in this version).

**Related:** ARCH-COMP-api_auth, ARCH-PATH-SIGNIN

### ARCH-EP-CATALOG · approved · source: architecture:endpoints:catalog-and-content

Public catalog and privacy-policy endpoints.

- GET /products: paged catalog of active products with full-text search.
- GET /products/{id}: product detail with stock availability and OTC or Rx flag. Inactive products return 404.
- GET /content/privacy-policy: admin-editable privacy policy text.

**Related:** ARCH-COMP-api_catalog

### ARCH-EP-CART-CHECKOUT · approved · source: architecture:endpoints:cart-checkout-webhook

Cart, address, checkout and Stripe webhook endpoints.

- GET /cart: the signed-in user's persisted cart with subtotal.
- POST /cart/items: add a product. Refused if out of stock, over available quantity, or a second Rx product (one prescription per order).
- PATCH /cart/items/{id}: change quantity. Refused above available stock.
- DELETE /cart/items/{id}: remove an item.
- GET /addresses: list previous addresses for reuse.
- POST /checkout/quote: validate a US address and licensed state. Returns subtotal, tax for the state (or default rate), shipping and total in USD. Requires a verified email.
- POST /checkout/orders: create a draft order from the cart with an address and price snapshot.
- PUT /checkout/orders/{id}/prescription: attach or replace the single prescription on a draft Rx order, as a PDF, JPG or PNG file or as prescriber details, with health-data consent. Replace is allowed until payment.
- POST /checkout/orders/{id}/pay: revalidate, reserve stock under row locks and create the Stripe PaymentIntent (manual capture if Rx). Needs the prescription and consent for Rx orders.
- POST /checkout/orders/{id}/complete: verify the PaymentIntent status, place the order, clear the cart and send the confirmation email.
- POST /webhooks/stripe: Stripe event receiver (payment failed, authorisation cancelled). The signature is verified with the webhook secret setting STRIPE_WEBHOOK_SECRET.

**Related:** ARCH-COMP-api_orders, ARCH-PATH-CHECKOUT

### ARCH-EP-ORDERS · approved · source: architecture:endpoints:customer-orders

Customer order history and detail endpoints.

- GET /orders: the customer's orders, newest first.
- GET /orders/{id}: own order detail with items, address, totals, prescription review status and tracking. Another user's order returns 403 or 404. The input does not fix which of the two.

**Related:** ARCH-COMP-api_orders

### ARCH-EP-REVIEW · approved · source: architecture:endpoints:pharmacist-review

Pharmacist review queue, audited access, decision and note endpoints.

- GET /review/queue: orders awaiting prescription review, oldest first, with items, auth_expires_at and prescription summary.
- GET /review/orders/{id}: order and prescriber details for review. Audited as view_order_health.
- GET /review/orders/{id}/prescription-link: audited, short-lived (about 60 seconds) presigned S3 URL for the prescription file.
- POST /review/orders/{id}/approve: approve, capture the Stripe payment, move the order to ready_to_fulfil, audit and email the customer.
- POST /review/orders/{id}/reject: reject with a reason, release the authorisation, cancel the order, return stock, audit and email the customer.
- POST /review/orders/{id}/notes: add a counselling note visible to pharmacists and admins only.

**Related:** ARCH-COMP-api_prescriptions, ARCH-PATH-DECISION, ARCH-PATH-RXACCESS

### ARCH-EP-ADMIN-OPS · approved · source: architecture:endpoints:admin-orders-products

Admin order fulfilment, product and stock endpoints.

- GET /admin/orders: list orders, filterable by status.
- GET /admin/orders/{id}: order detail. Prescription file and clinical notes are included only for pharmacists or users with can_view_rx.
- POST /admin/orders/{id}/pack: mark an approved or paid OTC order as packed.
- POST /admin/orders/{id}/ship: enter carrier and tracking number and mark shipped. Refused for Rx orders not approved. Emails the customer.
- POST /admin/products: create a product with name, description, price, image, OTC or Rx flag, and the not-controlled attestation (required before it can be active).
- PUT /admin/products/{id}: edit or deactivate a product. Past orders keep their snapshots.
- POST /admin/products/import: CSV import. Valid rows are created or updated. Invalid rows (including a missing OTC or Rx flag) are skipped and listed with row number and reason.
- PUT /admin/products/{id}/stock: set or adjust stock on hand and write a stock movement.

**Related:** ARCH-COMP-api_admin, ARCH-COMP-api_prescriptions

### ARCH-EP-ADMIN-CONFIG · approved · source: architecture:endpoints:admin-settings-users-audit

Admin settings, content, staff user, audit-log and email-failure endpoints.

- GET /admin/settings: tax rates, shipping, licensed states, pharmacy licence details and pharmacist-in-charge, with a flag if no default tax rate is set.
- PUT /admin/settings: save flat or per-state tax, flat shipping, licensed states and pharmacy details. Applies to new orders only.
- PUT /admin/content/privacy-policy: edit the privacy policy wording (increments version).
- POST /admin/users: create a pharmacist or staff account (not available through public sign-up).
- PATCH /admin/users/{id}: deactivate or reactivate an account (revokes sessions) and grant or remove can_view_rx.
- GET /admin/audit-log: read-only audit entries filtered by user, order and date range. No write endpoints exist.
- GET /admin/email-failures: failed email sends for staff follow-up.

**Related:** ARCH-COMP-api_admin, ARCH-COMP-api_audit, ARCH-COMP-email_service

### ARCH-DEPLOY · approved · source: architecture:deployment_nodes

Deployment topology: a static SPA on S3 and CloudFront, the API on ECS Fargate behind an ALB, RDS PostgreSQL, a private prescription bucket, Secrets Manager, and Stripe and SendGrid as external SaaS.

- spa_hosting: Amazon S3 (static site bucket) behind Amazon CloudFront, serving the static React 19 build.
- api_service: Amazon ECS Fargate behind an Application Load Balancer on its own API hostname, running the FastAPI 0.115 container on Python.
- postgres_db: Amazon RDS for PostgreSQL 16 in a private subnet. KMS encryption at rest, TLS required, single-AZ in dev.
- rx_bucket: private Amazon S3 prescription bucket with SSE-KMS, Block Public Access on, versioning and US region.
- secrets_store: AWS Secrets Manager. Holds the keys and DATABASE_URL, injected as task environment variables.
- stripe_api: Stripe (external SaaS), Payments API.
- sendgrid_api: SendGrid (external SaaS), Mail API.

**Related:** ARCH-TECH-CLOUD, ARCH-COMP-file_storage, ARCH-COMP-database
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| web_app | Web App (storefront, pharmacist and admin screens) | React 19 | Responsive SPA for customers (browse, cart, checkout, Rx upload, order history) and for pharmacists and staff (review queue, products, stock, orders, settings, audit log). Holds the session token and sends it as a Bearer header. Reads the API base URL from VITE_API_BASE_URL. Uses Stripe.js so card data never reaches our servers. | api_auth, api_catalog, api_orders, api_prescriptions, api_admin |
| api_auth | Auth and Accounts module | FastAPI 0.115 | Sign-up with 18+ and privacy acceptance, email verification, login and logout, idle-session expiry, password reset, optional staff TOTP MFA, role checks and account deactivation. Uses opaque session tokens stored hashed in the database. | database, email_service, api_audit |
| api_catalog | Catalog module | FastAPI 0.115 | Public product list and detail, PostgreSQL full-text search, OTC or Rx flag, hiding of inactive products and stock availability. | database |
| api_orders | Cart, Checkout and Orders module | FastAPI 0.115 | Cart with the one-Rx-product rule, US address and licensed-state validation, tax and shipping quote, draft order, stock reservation, Stripe PaymentIntent (automatic capture for OTC, manual for Rx), order completion, order history, stock return on cancellation. | database, payment_provider, email_service, api_prescriptions |
| api_prescriptions | Prescription and Pharmacist Review module | FastAPI 0.115 | Validates and stores one prescription per order (file or prescriber details) with health-data consent, the review queue, approve and reject decisions, counselling notes, Stripe capture or release, presigned file links, and the ship-block rule for unapproved Rx orders. | database, file_storage, payment_provider, api_audit, email_service |
| api_admin | Admin module | FastAPI 0.115 | Product CRUD with controlled-substance attestation, CSV import, stock adjustment, order list and shipping with tracking number, tax, shipping and licensed-state settings, pharmacy licence details, privacy policy content, staff user management and email-failure list. | database, api_audit |
| api_audit | Audit module | FastAPI 0.115 | Writes append-only audit entries (who, what, when, order) for every view, download, approval and rejection of prescription data, and serves a filtered read view to admin. | database |
| email_service | Notification module | FastAPI 0.115 | Renders health-detail-free email templates, sends through SendGrid in background tasks, records every attempt in email_log, and swallows failures so status changes still complete. | email_provider, database |
| database | Relational database | PostgreSQL 16 | Users, sessions, products, stock, carts, orders, prescriptions, settings, content, email log and audit log. Provides full-text search and transactional stock handling. Encrypted at rest. | — |
| file_storage | Prescription file storage | Amazon S3 | Private, KMS-encrypted, US-region bucket with no public access. Objects are reached only through short-lived presigned URLs issued by the API after a role check. | — |
| payment_provider | Card payments | Stripe | Card entry via Stripe.js, PaymentIntents in USD, manual capture for Rx orders, capture or cancel on pharmacist decision, webhook confirmation. | — |
| email_provider | Transactional email | SendGrid | Delivers verification, reset, order, prescription-decision and shipping emails. | — |

```mermaid
graph TD
  c_web_app["Web App (storefront, pharmacist and admin screens)"]
  c_api_auth["Auth and Accounts module"]
  c_api_catalog["Catalog module"]
  c_api_orders["Cart, Checkout and Orders module"]
  c_api_prescriptions["Prescription and Pharmacist Review module"]
  c_api_admin["Admin module"]
  c_api_audit["Audit module"]
  c_email_service["Notification module"]
  c_database["Relational database"]
  c_file_storage["Prescription file storage"]
  c_payment_provider["Card payments"]
  c_email_provider["Transactional email"]
  c_web_app --> c_api_auth
  c_web_app --> c_api_catalog
  c_web_app --> c_api_orders
  c_web_app --> c_api_prescriptions
  c_web_app --> c_api_admin
  c_api_auth --> c_database
  c_api_auth --> c_email_service
  c_api_auth --> c_api_audit
  c_api_catalog --> c_database
  c_api_orders --> c_database
  c_api_orders --> c_payment_provider
  c_api_orders --> c_email_service
  c_api_orders --> c_api_prescriptions
  c_api_prescriptions --> c_database
  c_api_prescriptions --> c_file_storage
  c_api_prescriptions --> c_payment_provider
  c_api_prescriptions --> c_api_audit
  c_api_prescriptions --> c_email_service
  c_api_admin --> c_database
  c_api_admin --> c_api_audit
  c_api_audit --> c_database
  c_email_service --> c_email_provider
  c_email_service --> c_database
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Sign-in with server-side session and optional MFA

Credentials are checked against the argon2 hash with a uniform error message. If MFA is enabled, a short-lived challenge is issued and a TOTP code must be verified. The API returns an opaque session token in the response body and the SPA sends it as a Bearer header on every call. Each request validates the hashed token, enforces idle timeout, active user and role, and updates last_seen_at. Logout or deactivation revokes the session on the server. No cookies are used because the SPA and API live on different origins.

- **Components:** web_app, api_auth, database, api_audit
- **Modules:** auth.routes, auth.service, auth.security, auth.deps
- **Key functions:** login(email, password), verify_mfa(challenge_token, code), create_session(user_id), get_current_user(authorization_header), require_role(*roles), revoke_sessions(user_id)

```mermaid
sequenceDiagram
  participant SPA as Web App
  participant API as Auth module
  participant DB as PostgreSQL
  SPA->>API: POST /auth/login email, password
  API->>DB: load user by email
  API->>API: verify argon2 hash, same error if unknown email
  alt MFA enabled
    API-->>SPA: 200 mfa_required, challenge_token
    SPA->>API: POST /auth/mfa/verify challenge_token, code
    API->>API: verify TOTP
  end
  API->>DB: insert session with SHA-256 of token, expires_at
  API-->>SPA: 200 token, role in body
  SPA->>API: GET /me with Authorization Bearer token
  API->>DB: find session by token hash, check revoked, idle timeout, user active
  API->>DB: update last_seen_at
  API-->>SPA: 200 profile
```

### Checkout with Rx authorisation and stock reservation

The customer creates a draft order from the cart with a US address in a licensed state. For an Rx order they attach exactly one prescription (file or prescriber details) with health-data consent. The payment step locks the product rows, reserves stock and creates a Stripe PaymentIntent in USD, with manual capture if the order has an Rx item. Stripe.js confirms the card in the browser. The API verifies the intent status, moves the order to paid (OTC) or awaiting_review (Rx), clears the cart and emails a confirmation without health details.

- **Components:** web_app, api_orders, api_prescriptions, database, file_storage, payment_provider, email_service
- **Modules:** orders.cart, orders.checkout, orders.pricing, orders.stock, prescriptions.upload, payments.stripe_client
- **Key functions:** add_cart_item(user_id, product_id, qty), quote(cart, address), create_draft_order(user_id, address_id), attach_prescription(order_id, file_or_details, consent), reserve_stock(order_id), create_payment_intent(order_id), complete_order(order_id), release_stock(order_id)

```mermaid
sequenceDiagram
  participant SPA as Web App
  participant API as Orders and Prescriptions
  participant DB as PostgreSQL
  participant S3 as S3 private bucket
  participant ST as Stripe
  SPA->>API: POST /checkout/orders address_id
  API->>DB: validate verified user, licensed state, one Rx max, create draft with price snapshot
  SPA->>API: PUT /checkout/orders/id/prescription file or details, consent
  API->>API: check type PDF JPG PNG, size limit, one per order
  API->>S3: put_object with SSE-KMS
  API->>DB: upsert prescription, store consent time
  SPA->>API: POST /checkout/orders/id/pay
  API->>DB: SELECT FOR UPDATE products, reserve stock
  API->>ST: create PaymentIntent USD, manual capture if Rx
  API-->>SPA: client_secret
  SPA->>ST: confirm card with Stripe.js
  SPA->>API: POST /checkout/orders/id/complete
  API->>ST: retrieve PaymentIntent
  API->>DB: status awaiting_review if Rx else ready_to_fulfil, clear cart
  API-->>SPA: order number
  API->>API: background task sends confirmation email without health details
```

### Pharmacist decision with capture or release

A pharmacist opens the oldest-first queue and views the prescription through an audited presigned link. Approve captures the authorised amount in Stripe and moves the order to ready_to_fulfil. Reject requires a reason, cancels the PaymentIntent, cancels the order, returns reserved stock and emails the customer. If capture fails because the authorisation expired, the order is cancelled, stock is returned and the customer is notified. All decisions are audited. Shipping is refused for Rx orders that are not approved.

- **Components:** web_app, api_prescriptions, api_orders, api_audit, payment_provider, email_service, database
- **Modules:** prescriptions.review, payments.stripe_client, audit.writer, orders.stock, notifications.templates
- **Key functions:** list_review_queue(), approve(order_id, pharmacist_id), reject(order_id, pharmacist_id, reason), capture_payment(payment_intent_id), cancel_payment(payment_intent_id), assert_shippable(order), write_audit(actor, action, order_id)

```mermaid
sequenceDiagram
  participant PH as Pharmacist SPA
  participant API as Review module
  participant DB as PostgreSQL
  participant ST as Stripe
  participant AU as Audit module
  PH->>API: POST /review/orders/id/approve
  API->>API: require role pharmacist
  API->>ST: capture PaymentIntent
  alt capture succeeds
    API->>DB: prescription approved, reviewer, time, order ready_to_fulfil
    API->>AU: audit approve
    API->>API: background email outcome
  else authorisation expired
    API->>DB: order cancelled, release reserved stock
    API->>AU: audit capture_failed
  end
  PH->>API: POST /review/orders/id/reject reason
  API->>ST: cancel PaymentIntent
  API->>DB: rejected with reason, order cancelled, stock returned
  API->>AU: audit reject
  API->>API: background email with reason
```

### Audited prescription file access

An authorised user requests a prescription link. The API checks the role (pharmacist, or staff or admin with the can_view_rx grant), writes the audit entry first, then returns a presigned S3 GET URL valid for about 60 seconds. The bucket has no public access, so there is no permanent URL.

- **Components:** web_app, api_prescriptions, api_audit, file_storage, database
- **Modules:** prescriptions.access, audit.writer, storage.s3_client
- **Key functions:** get_prescription_link(order_id, user), can_view_prescription(user), write_audit(actor, action, order_id), presign_get(s3_key, expires_in)

```mermaid
sequenceDiagram
  participant U as Pharmacist SPA
  participant API as Prescription module
  participant DB as PostgreSQL
  participant S3 as S3 private bucket
  U->>API: GET /review/orders/id/prescription-link
  API->>API: check role or can_view_rx grant
  API->>DB: insert audit_log view_prescription actor, order, time
  API->>S3: generate presigned GET URL, 60 seconds
  API-->>U: url
  U->>S3: GET url over HTTPS
  S3-->>U: file
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| spa_hosting | Amazon S3 (static site bucket) behind Amazon CloudFront | Static React 19 build | Managed CDN | dev |
| api_service | Amazon ECS Fargate behind an Application Load Balancer on its own API hostname | Container running FastAPI 0.115 on Python | 1 task minimum, up to 2 on CPU | dev |
| postgres_db | Amazon RDS for PostgreSQL | PostgreSQL 16, private subnet, KMS encryption at rest, TLS required, single-AZ in dev | Single instance, vertical scaling | dev |
| rx_bucket | Amazon S3 (private prescription bucket) | SSE-KMS, Block Public Access on, versioning, US region | Managed | dev |
| secrets_store | AWS Secrets Manager | Holds the keys and DATABASE_URL injected as task environment variables | Managed | dev |
| stripe_api | Stripe (external SaaS) | Payments API | Managed by vendor | dev |
| sendgrid_api | SendGrid (external SaaS) | Mail API | Managed by vendor | dev |

| Source | Target | Protocol |
|---|---|---|
| spa_hosting | api_service | HTTPS (browser calls the API origin with a Bearer token, CORS limited to the SPA origin) |
| api_service | postgres_db | PostgreSQL over TLS (5432, private subnet) |
| api_service | rx_bucket | HTTPS through S3 VPC endpoint |
| api_service | stripe_api | HTTPS |
| api_service | sendgrid_api | HTTPS |
| api_service | secrets_store | HTTPS (task startup) |
| spa_hosting | stripe_api | HTTPS (Stripe.js card entry from the browser) |

```mermaid
graph LR
  n_spa_hosting["spa_hosting<br/>Amazon S3 (static site bucket) behind Amazon CloudFront"]
  n_api_service["api_service<br/>Amazon ECS Fargate behind an Application Load Balancer on its own API hostname"]
  n_postgres_db["postgres_db<br/>Amazon RDS for PostgreSQL"]
  n_rx_bucket["rx_bucket<br/>Amazon S3 (private prescription bucket)"]
  n_secrets_store["secrets_store<br/>AWS Secrets Manager"]
  n_stripe_api["stripe_api<br/>Stripe (external SaaS)"]
  n_sendgrid_api["sendgrid_api<br/>SendGrid (external SaaS)"]
  n_spa_hosting -->|"HTTPS (browser calls the API origin with a Bearer token, CORS limited to the SPA origin)"| n_api_service
  n_api_service -->|"PostgreSQL over TLS (5432, private subnet)"| n_postgres_db
  n_api_service -->|"HTTPS through S3 VPC endpoint"| n_rx_bucket
  n_api_service -->|"HTTPS"| n_stripe_api
  n_api_service -->|"HTTPS"| n_sendgrid_api
  n_api_service -->|"HTTPS (task startup)"| n_secrets_store
  n_spa_hosting -->|"HTTPS (Stripe.js card entry from the browser)"| n_stripe_api
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | React 19 | [ADR-0001](adr/frontend.md) |
| Backend | FastAPI 0.115 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
| File storage | Amazon S3 | [ADR-0005](adr/file-storage.md) |
| Payments | Stripe | [ADR-0006](adr/payments.md) |
| Email | SendGrid | [ADR-0007](adr/email.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->

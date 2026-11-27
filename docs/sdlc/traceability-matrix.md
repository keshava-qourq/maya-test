# Traceability Matrix

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start legend -->
Built from recorded links, not written by a model: requirement key → plan item (`source_stable_key`) → development ticket (`stable_key`) → the ticket's test steps → the last live deployment that started after the work finished. **AC tests** counts the story's acceptance criteria that have a test case, and those whose test cases all passed in the latest finished E2E run. **Tests** counts the tests written for the story, and **Result** how many last passed, how many failed and when, as of this page's generation; the Documentation tab shows them live.
<!-- sdlc:auto:end legend -->

<!-- sdlc:auto:start matrix -->
| Requirement | Epic | Title | Plan items | Sprint | Design | Code | Commits | Ticket | Test step | Tests | Result | AC tests | Deployed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| US-001 | EPIC-001 | Sign up with age confirmation | US-001 | 1 | POST /auth/signup, api_auth, email_service, email_tokens, users, web_app | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-002 | EPIC-001 | Verify email before purchasing | US-002 | 2 | POST /auth/resend-verification, POST /auth/verify-email, api_auth, email_tokens, users, web_app | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-003 | EPIC-001 | Sign in, sign out and session expiry | US-003, US-003-T1, US-003-T2, US-003-T3, US-003-T4 | 1 | GET /me, POST /auth/login, POST /auth/logout, api_auth, database, sessions, users, web_app | — | — | not started | not run | 0 | No tests | 0/5 tested · 0/5 passing | — |
| US-004 | EPIC-001 | Password reset | US-004 | 2 | POST /auth/password-reset/confirm, POST /auth/password-reset/request, api_auth, email_service, email_tokens, users, web_app | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-005 | EPIC-001 | Optional MFA for staff | US-005 | 7 | POST /auth/mfa/verify, POST /me/mfa/disable, POST /me/mfa/enable, POST /me/mfa/setup, api_auth, users, web_app | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-006 | EPIC-002 | Browse and search the catalog | US-006 | 2 | GET /products, api_catalog, database, products, web_app | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-007 | EPIC-002 | View a product page with OTC or Rx flag | US-007 | 3 | GET /products/{id}, api_catalog, products, web_app | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-008 | EPIC-002 | No controlled substances in the catalog | US-008 | 1 | POST /admin/products, PUT /admin/products/{id}, api_admin, api_catalog, products | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-009 | EPIC-003 | Manage cart contents | US-009 | 3 | DELETE /cart/items/{id}, GET /cart, PATCH /cart/items/{id}, POST /cart/items, api_orders, cart_items, carts, products, web_app | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-010 | EPIC-003 | Limit one prescription item per order | US-010 | 3 | POST /cart/items, api_orders, cart_items, web_app | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-011 | EPIC-004 | Enter a US delivery address | US-011 | 3 | GET /addresses, addresses, api_orders, licensed_states, web_app | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-012 | EPIC-004 | See totals with tax and shipping | US-012 | 3 | POST /checkout/quote, api_orders, app_settings, tax_rates, web_app | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-013 | EPIC-004 | Pay by card with capture after Rx approval | US-013, US-013-T1, US-013-T2, US-013-T3 | 4 | POST /checkout/orders/{id}/complete, POST /checkout/orders/{id}/pay, POST /webhooks/stripe, api_orders, orders, payment_provider, web_app | — | — | not started | not run | 0 | No tests | 0/6 tested · 0/6 passing | — |
| US-014 | EPIC-004 | Place order and receive confirmation | US-014 | 4 | POST /checkout/orders, POST /checkout/orders/{id}/complete, api_orders, database, email_log, email_service, order_items, orders, stock_movements | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-015 | EPIC-005 | Provide one prescription with an Rx order | US-015 | 4 | PUT /checkout/orders/{id}/prescription, api_prescriptions, file_storage, orders, prescriptions, web_app | — | — | not started | not run | 0 | No tests | 0/5 tested · 0/5 passing | — |
| US-016 | EPIC-005 | Pharmacist reviews and decides | US-016, US-016-T1, US-016-T2, US-016-T3 | 5 | GET /review/orders/{id}, GET /review/queue, POST /review/orders/{id}/approve, POST /review/orders/{id}/notes, POST /review/orders/{id}/reject, api_prescriptions, email_service, order_notes, orders, payment_provider, prescriptions, web_app | — | — | not started | not run | 0 | No tests | 0/5 tested · 0/5 passing | — |
| US-017 | EPIC-005 | No fulfilment before approval | US-017 | 5 | POST /admin/orders/{id}/pack, POST /admin/orders/{id}/ship, api_admin, api_orders, orders | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-018 | EPIC-006 | View order history | US-018 | 6 | GET /orders, GET /orders/{id}, api_orders, order_items, orders, web_app | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-019 | EPIC-006 | Email status updates | US-019 | 6 | email_log, email_provider, email_service | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-020 | EPIC-007 | Create and edit products | US-020 | 1 | POST /admin/products, PUT /admin/products/{id}, api_admin, api_catalog, database, products, web_app | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-021 | EPIC-007 | Import products by CSV | US-021 | 6 | api_admin, products, web_app | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-022 | EPIC-007 | Enter and adjust stock | US-022 | 2 | api_admin, api_catalog, products, stock_movements | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-023 | EPIC-007 | Manage orders and shipping status | US-023 | 5 | GET /admin/orders, GET /admin/orders/{id}, POST /admin/orders/{id}/ship, api_admin, order_items, orders, web_app | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-024 | EPIC-007 | Configure tax, shipping and licensed states | US-024 | 2 | api_admin, app_settings, database, licensed_states, tax_rates, web_app | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-025 | EPIC-008 | Encrypt and restrict prescription files | US-025 | 5 | GET /review/orders/{id}/prescription-link, api_prescriptions, file_storage, prescriptions, web_app | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-026 | EPIC-008 | Audit log of access to PHI | US-026 | 6 | api_audit, audit_log, database, web_app | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-027 | EPIC-008 | Privacy policy and consent | US-027 | 6 | GET /content/privacy-policy, api_auth, api_orders, content_pages, orders, web_app | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-028 | EPIC-009 | Setup guide | US-028 | 7 | — | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-029 | EPIC-009 | Usage guide for staff | US-029 | 7 | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
<!-- sdlc:auto:end matrix -->

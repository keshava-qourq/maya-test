# API Reference

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start endpoints -->
| Method | Path | Handler | Source | Summary |
|---|---|---|---|---|
| POST | /auth/login | login | `backend/app/auth.py:130` | — |
| GET | /auth/me | me | `backend/app/auth.py:138` | — |
| GET | /health | health | `backend/app/main.py:87` | Liveness probe, and the only route here that is not a stub. |
<!-- sdlc:auto:end endpoints -->

<!-- sdlc:auto:start drift -->
**Designed but missing:**

- DELETE /cart/items/{id}
- GET /addresses
- GET /admin/audit-log
- GET /admin/email-failures
- GET /admin/orders
- GET /admin/orders/{id}
- GET /admin/settings
- GET /cart
- GET /content/privacy-policy
- GET /me
- GET /orders
- GET /orders/{id}
- GET /products
- GET /products/{id}
- GET /review/orders/{id}
- GET /review/orders/{id}/prescription-link
- GET /review/queue
- PATCH /admin/users/{id}
- PATCH /cart/items/{id}
- POST /admin/orders/{id}/pack
- POST /admin/orders/{id}/ship
- POST /admin/products
- POST /admin/products/import
- POST /admin/users
- POST /auth/logout
- POST /auth/mfa/verify
- POST /auth/password-reset/confirm
- POST /auth/password-reset/request
- POST /auth/resend-verification
- POST /auth/signup
- POST /auth/verify-email
- POST /cart/items
- POST /checkout/orders
- POST /checkout/orders/{id}/complete
- POST /checkout/orders/{id}/pay
- POST /checkout/quote
- POST /me/mfa/disable
- POST /me/mfa/enable
- POST /me/mfa/setup
- POST /review/orders/{id}/approve
- POST /review/orders/{id}/notes
- POST /review/orders/{id}/reject
- POST /webhooks/stripe
- PUT /admin/content/privacy-policy
- PUT /admin/products/{id}
- PUT /admin/products/{id}/stock
- PUT /admin/settings
- PUT /checkout/orders/{id}/prescription

**Code only:**

- GET /auth/me
<!-- sdlc:auto:end drift -->

<!-- sdlc:auto:start source -->
Generated from commit `cef7e1f`
<!-- sdlc:auto:end source -->

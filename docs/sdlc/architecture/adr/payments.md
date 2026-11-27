<!-- sdlc:auto:start adr -->
# ADR-0006: Use Stripe for Payments

Status: Accepted  
Date: 2026-11-27

## Context and Problem Statement

Which Payments technology does the project use? Decided in architecture v1.

## Considered Options

- Stripe
- Braintree
- Adyen

## Decision Outcome

Chosen option: Stripe, because Approved. PaymentIntents with manual capture give authorise-then-capture for Rx orders. Stripe.js keeps card data off our servers (NFR-008).

## Consequences

Authorisations expire after about 7 days, so review must finish within that window. Stripe's acceptance of pharmacy merchants is unverified and should be confirmed early.
<!-- sdlc:auto:end adr -->
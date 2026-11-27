<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-11-27

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- Django
- Next.js API routes

## Decision Outcome

Chosen option: FastAPI 0.115, because Fits the Rx state machine, role checks, Stripe capture after approval and audit logging. A modular monolith is enough for a few hundred orders per day. Python makes CSV import simple.

## Consequences

Background work uses in-process FastAPI background tasks with no queue, so a restart can drop an in-flight email. Failures are logged and status changes never depend on email.
<!-- sdlc:auto:end adr -->
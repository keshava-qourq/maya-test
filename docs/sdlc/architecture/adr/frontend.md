<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-11-27

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Next.js
- Vue

## Decision Outcome

Chosen option: React 19, because One responsive SPA serves customers on phones and desktops and also the pharmacist review queue and admin screens. It is built to static files served from its own origin and calls the FastAPI API through VITE_API_BASE_URL.

## Consequences

No server-side rendering, so catalog SEO is limited. Acceptable for an MVP and a native app is out of scope.
<!-- sdlc:auto:end adr -->
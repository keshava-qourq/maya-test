<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-11-27

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- MySQL
- DynamoDB

## Decision Outcome

Chosen option: PostgreSQL 16, because Relational data with transactional stock reservation (row locks). Built-in full-text search (tsvector) serves the catalog, and the same database holds the append-only audit log. No separate search service is needed.

## Consequences

Full-text search is less feature-rich than a dedicated engine, which is fine for hundreds of products.
<!-- sdlc:auto:end adr -->
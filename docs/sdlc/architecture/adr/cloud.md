<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-11-27

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Azure
- Google Cloud

## Decision Outcome

Chosen option: AWS, because HIPAA-eligible with a BAA, US regions, KMS encryption and private networking. It hosts the API (ECS Fargate), RDS PostgreSQL, the SPA (S3 and CloudFront) and the prescription bucket in one US environment.

## Consequences

More infrastructure setup than a PaaS. The BAA must be signed outside this build.
<!-- sdlc:auto:end adr -->
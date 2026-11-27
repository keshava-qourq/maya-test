<!-- sdlc:auto:start adr -->
# ADR-0005: Use Amazon S3 for File storage

Status: Accepted  
Date: 2026-11-27

## Context and Problem Statement

Which File storage technology does the project use? Decided in architecture v1.

## Considered Options

- Amazon S3
- Database large objects
- EFS

## Decision Outcome

Chosen option: Amazon S3, because Approved. A private bucket with SSE-KMS, no public access and 60-second presigned URLs for audited pharmacist access. Uploads go through the API so type and size are validated first.

## Consequences

Uploads pass through the API, which is fine for files of about 10 MB at this volume.
<!-- sdlc:auto:end adr -->
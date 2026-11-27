<!-- sdlc:auto:start adr -->
# ADR-0007: Use SendGrid for Email

Status: Accepted  
Date: 2026-11-27

## Context and Problem Statement

Which Email technology does the project use? Decided in architecture v1.

## Considered Options

- SendGrid
- Amazon SES
- Postmark

## Decision Outcome

Chosen option: SendGrid, because Approved. Sends verification, reset, order, decision and shipping emails with templates that carry no health details (NFR-009).

## Consequences

A BAA with the email vendor is needed for the compliance review. Emails are sent in-process and failures are logged to email_log.
<!-- sdlc:auto:end adr -->
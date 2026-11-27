# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| spa_hosting | Amazon S3 (static site bucket) behind Amazon CloudFront | Static React 19 build | Managed CDN | dev |
| api_service | Amazon ECS Fargate behind an Application Load Balancer on its own API hostname | Container running FastAPI 0.115 on Python | 1 task minimum, up to 2 on CPU | dev |
| postgres_db | Amazon RDS for PostgreSQL | PostgreSQL 16, private subnet, KMS encryption at rest, TLS required, single-AZ in dev | Single instance, vertical scaling | dev |
| rx_bucket | Amazon S3 (private prescription bucket) | SSE-KMS, Block Public Access on, versioning, US region | Managed | dev |
| secrets_store | AWS Secrets Manager | Holds the keys and DATABASE_URL injected as task environment variables | Managed | dev |
| stripe_api | Stripe (external SaaS) | Payments API | Managed by vendor | dev |
| sendgrid_api | SendGrid (external SaaS) | Mail API | Managed by vendor | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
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
<!-- sdlc:auto:end topology -->

# Payment Approval Microservice (WIP)
Java 17 / Spring Boot 3 service for payment approval with **Idempotency-Key** and **event-driven** settlement.

## Why
Payments-like systems must handle retries, duplication, and partial failures. This repo demonstrates:
- Idempotency (header, TTL, dedupe key)
- Async processing (approval → settlement)
- Resilience (retry/backoff/circuit breaker)
- Observability plan (CloudWatch/OTel)
- CI/CD & IaC plan (ECS / CloudFormation / CodePipeline)

## Endpoints (planned)
- POST /payments (Idempotency-Key required)
- GET /payments/{id}

## Architecture (draft)
- API → Outbox → (SNS/SQS or Kafka) → Settlement Worker
- RDBMS (PostgreSQL) + Redis (cache & dedupe)
- At-least-once delivery, consumer idempotency

## Milestones
- [ ] Skeleton with Gradle, JUnit5/Mockito, Testcontainers
- [ ] Idempotency middleware & Redis
- [ ] Async settlement mock (local queue)
- [ ] k6 baseline (P95/P99)
- [ ] ECS/CFn/CodePipeline (deploy)
- [ ] CloudWatch dashboards
- [ ] RCA & ADR docs

## Status
Work-in-progress. Updating within 2 weeks.

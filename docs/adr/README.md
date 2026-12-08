# Architecture Decision Records

Each significant decision is recorded as a short ADR: the context, the decision, its consequences and the alternatives that were rejected. ADRs are immutable once accepted; a change of mind is a new ADR that supersedes the old one.

## Index

| ADR | Title | Status |
|---|---|---|
| [0001](0001-hexagonal-architecture-and-gradle-modules.md) | Hexagonal architecture with DDD and one Gradle module per layer | Accepted |
| [0002](0002-technology-baseline.md) | Technology baseline | Accepted |
| [0003](0003-persistence-and-database-profiles.md) | Persistence and database profiles | Accepted |
| [0004](0004-event-publishing-with-kafka-and-transactional-outbox.md) | Event publishing with Kafka and a transactional outbox | Accepted |
| [0005](0005-employee-deactivation-as-soft-delete.md) | Employee deactivation as soft delete | Accepted |
| [0006](0006-rest-api-conventions.md) | REST API conventions | Accepted |

## Template

```markdown
# ADR-NNNN: Title

- **Status:** Proposed | Accepted | Superseded by ADR-XXXX
- **Date:** YYYY-MM-DD

## Context
## Decision
## Consequences
## Alternatives considered
```

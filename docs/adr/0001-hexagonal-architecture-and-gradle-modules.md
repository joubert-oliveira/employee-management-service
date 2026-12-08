# ADR-0001: Hexagonal architecture with DDD and one Gradle module per layer

- **Status:** Accepted
- **Date:** 2026-12-08

## Context

The brief requires real DDD (rich entities, aggregates, value objects, domain services), Clean or Hexagonal architecture, the layers domain / application / infrastructure / interfaces, and a domain with no framework dependencies. Most of the code will be written by AI agents, so the boundaries must be enforced by tooling, not only by convention: a rule that only lives in a document will eventually be broken.

## Decision

Use **hexagonal architecture (ports and adapters)** with tactical DDD, split into **Gradle modules**:

| Module | Contains | May depend on |
|---|---|---|
| `domain` | Aggregates (`Employee`, `Department`, `Position`), value objects, domain events, domain services, repository ports | Nothing (plain Java 21) |
| `application` | Use cases (inbound ports and their implementations), outbound ports (transactions, outbox, queries, event history, event log, event transport) | `domain` only (plain Java 21) |
| `infrastructure` | Driven adapters: JPA persistence, Flyway migrations, outbox relay, Kafka and in-process producers | `application`, `domain`, frameworks |
| `interfaces` | Driving adapters: REST controllers and DTOs, error mapping, Kafka and in-process event listeners | `application`, `domain`, frameworks |
| `bootstrap` | Spring Boot main class, configuration, profiles | All modules |

Dependencies point inward. Neither `domain` nor `application` depends on any framework: no Spring, JPA or Jackson. Use cases are plain classes, wired as beans in `bootstrap`. Transactions are opened explicitly through a `TransactionRunner` port, which `infrastructure` implements with Spring's `TransactionTemplate`.

Enforcement, from fastest to slowest feedback:

1. **Compile time:** `domain` and `application` have no framework on their classpath, and Gradle module dependencies make forbidden imports fail to compile.
2. **Tests:** ArchUnit rules for what modules cannot express (for example, REST controllers depend only on use-case interfaces, never on repositories).
3. **CI:** both run on every pull request, and the `main` branch requires them to pass.

## Consequences

- Domain and use cases can be tested without Spring, and the agent cannot add a framework import to them without the build failing.
- Transaction boundaries are explicit in the use-case code (`tx.inTransaction(...)`), easy to read and to test with a fake runner.
- More build configuration than a single module.
- JPA entities are separate from domain objects, which needs hand-written mappers.
- Each module is a natural scope for an agent skill.

## Alternatives considered

- **Single module with packages, enforced only by ArchUnit:** simpler, but violations surface only when tests run, after the code is written. Rejected.
- **`@Transactional` (spring-tx) in `application`:** less code, but brings a framework into the use cases. Rejected in favor of a framework-free application layer.
- **A transactional decorator around each use case:** keeps use cases free of transaction code, but hides where the transaction starts. The explicit port is easier to read and test.
- **Classic layered (controller/service/repository) architecture:** does not meet the brief.

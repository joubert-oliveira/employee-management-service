# ADR-0003: Persistence and database profiles

- **Status:** Accepted
- **Date:** 2026-12-08

## Context

The brief requires JPA, PostgreSQL (preferred for production) or H2 (tests and simple local runs), Flyway or Liquibase migrations in `resources/db/migration`, and an application that runs both with and without containers.

## Decision

- **Profiles:**
  - `local` (default): H2 in memory, in PostgreSQL compatibility mode. Runs with nothing installed but a JDK.
  - `docker`: PostgreSQL, started by Docker Compose.
- **Migrations:** Flyway, plain SQL, in `infrastructure/src/main/resources/db/migration`. One set of scripts, written in SQL valid for both PostgreSQL and H2. Hibernate only validates the schema (`ddl-auto=validate`); it never creates it.
- **Integration tests** run against real PostgreSQL through Testcontainers, so migrations and queries are proven on the production database, not only on H2.
- **JPA lives only in `infrastructure`.** JPA entities are separate classes, mapped to and from domain objects.
- **Identifiers:** UUIDs generated in the domain. An aggregate has its identity before it is saved, which events need.
- **Uniqueness** is checked twice: in the application, to return a clear `409`, and by database unique constraints, to stay correct under concurrent requests. Case-insensitive department names use a normalized (lowercase) column with a unique constraint, which works on both databases.
- **Tables:** `departments`, `positions`, `employees`, `employee_events` (history), `outbox_events`.

## Consequences

- Anyone can run the service with one command and no infrastructure.
- H2 and PostgreSQL differ; Testcontainers tests catch these differences before production.
- Local data is lost on restart, which is acceptable for local development.
- Mapping between domain and JPA entities adds code.

## Alternatives considered

- **PostgreSQL only:** breaks "runs without containers" unless PostgreSQL is installed locally.
- **Liquibase:** more features than needed; plain SQL in Flyway is easier to review.
- **JPA annotations on domain classes:** violates the framework-free domain ([ADR-0001](0001-hexagonal-architecture-and-gradle-modules.md)).
- **Database-generated sequential ids:** the aggregate would have no id until saved, and ids would expose record volume.

# ADR-0002: Technology baseline

- **Status:** Accepted
- **Date:** 2026-12-08

## Context

The brief requires Java and Spring Boot. The author must be able to explain the build and the code without help from the agent.

## Decision

| Concern | Choice |
|---|---|
| Language | Java 21 (LTS) |
| Framework | Spring Boot 4.2 (latest stable at decision time; supports Java 17 to 26) |
| Build | Gradle with Kotlin DSL, version catalog (`gradle/libs.versions.toml`) and the Gradle wrapper |
| Tests | JUnit Jupiter, AssertJ, Mockito, Testcontainers, ArchUnit |
| Coverage | JaCoCo, with the build failing below 80% line coverage |
| API docs | springdoc-openapi (Swagger UI), in a version compatible with Spring Boot 4.2 |
| Boilerplate | No Lombok: records and plain Java. Hand-written mappers, no MapStruct |

## Consequences

- Records and explicit code keep the generated code readable and easy to defend.
- **Risk:** Spring Boot 4.x is recent, and most public Spring code targets 3.x (different starter names, Jackson 2, older APIs). The agent is likely to produce outdated code. Mitigations: `CLAUDE.md` pins the versions and states the known differences, and the build fails fast on wrong dependencies. Every such case is logged as an intervention in `AI_USAGE.md`.

## Alternatives considered

- **Spring Boot 3.5:** more examples available, but it is the previous generation; a new project should not start on it.
- **Spring Boot 4.1:** no reason to start a new project one minor version behind.
- **Maven:** the author knows Gradle better, and must defend the build.
- **Lombok:** hides code that records already make unnecessary.

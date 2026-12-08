# Technical Specification — Employee Management Service

| | |
|---|---|
| **Status** | Draft for review |
| **Last updated** | 2026-12-08 |
| **Implements** | [PRD](prd.md) |
| **Decisions** | [ADRs](adr/README.md) |

This document says **how** the service works. Requirement IDs (FR, BR, EV, NFR) refer to the [PRD](prd.md).

## 1. Modules and packages

Base package: `io.github.joubertoliveira.employeemanagement`. Module rules are in [ADR-0001](adr/0001-hexagonal-architecture-and-gradle-modules.md).

| Module | Packages |
|---|---|
| `domain` | `domain.employee`, `domain.department`, `domain.position`, `domain.shared` |
| `application` | `application.department`, `application.position`, `application.employee`, `application.event`, `application.shared` |
| `infrastructure` | `infrastructure.persistence`, `infrastructure.outbox`, `infrastructure.messaging.kafka`, `infrastructure.messaging.inprocess`, `infrastructure.logging`, `infrastructure.transaction` |
| `interfaces` | `interfaces.rest`, `interfaces.rest.error`, `interfaces.messaging` |
| `bootstrap` | `bootstrap` (main class), `bootstrap.config` |

## 2. Domain model

### 2.1 Value objects

All value objects are immutable records that validate in their constructor and throw `DomainValidationException` (mapped to `400`).

| Value object | Rules |
|---|---|
| `EmployeeId`, `DepartmentId`, `PositionId` | Wrap a non-null `UUID`; `newId()` generates a random one |
| `PersonName` | Trimmed; 2 to 150 characters |
| `Email` | Trimmed and lowercased; at most 254 characters; matches `^[^@\s]+@[^@\s]+\.[^@\s]+$` |
| `DepartmentName` | Trimmed; 2 to 100 characters; `normalized()` returns the lowercase form (`Locale.ROOT`) used for uniqueness and search |
| `CostCenterCode` | Trimmed and uppercased; matches `^[A-Z0-9-]{2,20}$` (example: `CC-1001`) |
| `PositionTitle` | Trimmed; 2 to 100 characters |
| `PositionLevel` | Enum: `JUNIOR`, `PLENO`, `SENIOR` |
| `EmployeeStatus` | Enum: `ACTIVE`, `INACTIVE` (BR-01) |

### 2.2 Aggregates

**`Department`** — `id`, `name`, `costCenterCode`. Created through `Department.create(...)`.

**`Position`** — `id`, `title`, `level`. Created through `Position.create(...)`.

**`Employee`** (aggregate root that emits events) — `id`, `name`, `email`, `departmentId`, `positionId`, `createdAt` (`Instant`), `status`.

| Method | Behavior |
|---|---|
| `Employee.register(name, email, departmentId, positionId, Clock)` | Status `ACTIVE`, `createdAt = now`; records `EmployeeCreatedEvent` |
| `deactivate(Clock)` | If `ACTIVE`: becomes `INACTIVE` and records `EmployeeStatusChangedEvent`, returns `true`. If already `INACTIVE`: no change, no event, returns `false` (BR-02) |
| `pullDomainEvents()` | Returns the recorded events and clears them |
| `Employee.restore(...)` | Rebuilds an employee from persistence without recording events |

Aggregates reference each other only by id.

### 2.3 Domain services

They enforce rules that span more than one aggregate, using repository ports.

| Service | Rules | Errors |
|---|---|---|
| `DepartmentRegistrationService` | Unique normalized name and unique cost center code (BR-04) | `DepartmentNameAlreadyExistsException`, `CostCenterCodeAlreadyExistsException` |
| `PositionRegistrationService` | Unique title + level (BR-05) | `PositionAlreadyExistsException` |
| `EmployeeRegistrationService` | Department and position exist (BR-06); unique email (BR-03) | `DepartmentNotFoundException`, `PositionNotFoundException`, `EmailAlreadyExistsException` |

### 2.4 Domain events

Both implement `DomainEvent` (`eventId: UUID`, `occurredAt: Instant`, `employeeId`).

| Event | Payload fields |
|---|---|
| `EmployeeCreatedEvent` (EV-01) | `employeeId`, `departmentId`, `positionId`, `status`, `createdAt` |
| `EmployeeStatusChangedEvent` (EV-02) | `employeeId`, `previousStatus`, `newStatus` |

Events carry ids only, never name or email (data minimization, NFR-06). Consumers that need details call `GET /api/v1/employees/{id}`.

### 2.5 Repository ports (in `domain`)

| Port | Operations |
|---|---|
| `DepartmentRepository` | `save`, `findById`, `existsByNormalizedName`, `existsByCostCenterCode` |
| `PositionRepository` | `save`, `findById`, `existsByTitleAndLevel` |
| `EmployeeRepository` | `save`, `findById`, `existsByEmail` |

## 3. Application layer

### 3.1 Use cases

Each use case is an interface (inbound port) with a plain-class implementation.

| Use case | Input → output | PRD |
|---|---|---|
| `CreateDepartment` | `name`, `costCenterCode` → `DepartmentView` | FR-01 |
| `CreatePosition` | `title`, `level` → `PositionView` | FR-02 |
| `CreateEmployee` | `name`, `email`, `departmentId`, `positionId` → `EmployeeView` | FR-03 |
| `GetDepartment`, `GetPosition`, `GetEmployee` | id → view, or `NotFoundException` | FR-08 |
| `ListEmployees` | `status` (default `ACTIVE`), `PageQuery` → `PageResult<EmployeeView>` | FR-04 |
| `SearchEmployeesByDepartment` | `departmentName`, `status` (default `ACTIVE`), `PageQuery` → `PageResult<EmployeeView>` | FR-05 |
| `DeactivateEmployee` | `employeeId` → nothing | FR-06 |
| `RecordEmployeeEvent` | `EventEnvelope` → nothing | FR-07 |

`PageQuery` (`page`, `size`, `sortField`, `sortDirection`) and `PageResult<T>` (`content`, `page`, `size`, `totalElements`, `totalPages`) are records of the application layer, not Spring types.

### 3.2 Outbound ports (in `application`)

| Port | Purpose | Adapter |
|---|---|---|
| `TransactionRunner` | `<T> T inTransaction(Supplier<T> work)` | `SpringTransactionRunner` (`TransactionTemplate`) |
| `OutboxRepository` | `append(List<DomainEvent>)` in the current transaction | JPA |
| `EmployeeQueries` | Paged reads for `ListEmployees` and `SearchEmployeesByDepartment` | JPA |
| `EmployeeEventHistory` | `existsByEventId`, `record(entry)` | JPA |
| `EmployeeEventLogger` | Writes the custom structured log entry for an event | SLF4J |
| `EventTransport` | `send(EventEnvelope)`, used by the outbox relay | Kafka or in-process ([ADR-0004](adr/0004-event-publishing-with-kafka-and-transactional-outbox.md)) |

Time comes from an injected `java.time.Clock`.

### 3.3 Main flows

**Create employee (FR-03)** — inside `tx.inTransaction`:
1. `EmployeeRegistrationService` checks department, position and email, then calls `Employee.register`.
2. `EmployeeRepository.save(employee)`.
3. `OutboxRepository.append(employee.pullDomainEvents())`.
4. Return `EmployeeView`. The relay publishes the event after the commit.

**Deactivate employee (FR-06)** — inside `tx.inTransaction`: load the employee (`NotFoundException` if missing), call `deactivate`; only if it returns `true`, save and append the events.

**Record event (FR-07)** — inside `tx.inTransaction`: if `EmployeeEventHistory.existsByEventId`, log a debug line and return (duplicate). Otherwise record the history entry, then call `EmployeeEventLogger`. If two deliveries race, the primary key on `event_id` rejects the second insert, which is also treated as a duplicate.

## 4. REST API

Conventions are in [ADR-0006](adr/0006-rest-api-conventions.md). Base path: `/api/v1`.

### 4.1 Endpoints

| Method and path | Request | Success | Errors |
|---|---|---|---|
| `POST /departments` | `{"name": "RH", "costCenterCode": "CC-1001"}` | `201` + `Location`, `DepartmentResponse` | `400`, `409` |
| `GET /departments/{id}` | — | `200`, `DepartmentResponse` | `404` |
| `POST /positions` | `{"title": "Software Engineer", "level": "SENIOR"}` | `201` + `Location`, `PositionResponse` | `400`, `409` |
| `GET /positions/{id}` | — | `200`, `PositionResponse` | `404` |
| `POST /employees` | `{"name": "Ana Souza", "email": "ana.souza@example.com", "departmentId": "<uuid>", "positionId": "<uuid>"}` | `201` + `Location`, `EmployeeResponse` | `400`, `409`, `422` |
| `GET /employees/{id}` | — | `200`, `EmployeeResponse` (any status) | `404` |
| `GET /employees` | `status`, `page`, `size`, `sort` | `200`, `PageResponse<EmployeeResponse>` | `400` |
| `GET /employees/search` | `department` (required), `status`, `page`, `size`, `sort` | `200`, `PageResponse<EmployeeResponse>` | `400` |
| `DELETE /employees/{id}` | — | `204` | `404` |

- `DepartmentResponse`: `id`, `name`, `costCenterCode`.
- `PositionResponse`: `id`, `title`, `level`.
- `EmployeeResponse`: `id`, `name`, `email`, `departmentId`, `positionId`, `status`, `createdAt`.
- `PageResponse<T>`: `content` (list of `T`) and `page` (`number`, `size`, `totalElements`, `totalPages`).

**Pagination and sorting:** `page` starts at 0; `size` defaults to 20, maximum 100. `sort` is `field,direction`; allowed fields are `name`, `email` and `createdAt`; default `name,asc`. Anything else returns `400`.

### 4.2 Errors

Every error is a Problem Details body (`application/problem+json`) with `type`, `title`, `status`, `detail`, `instance` and an extra `code`. Validation errors add `errors`: a list of `{"field", "message"}`.

| `code` | Status | When |
|---|---|---|
| `VALIDATION_ERROR` | `400` | Invalid body, parameter or value object |
| `MALFORMED_REQUEST` | `400` | Unreadable JSON or wrong type (for example, an invalid UUID or level) |
| `RESOURCE_NOT_FOUND` | `404` | Unknown department, position or employee id in the path |
| `DEPARTMENT_NAME_ALREADY_EXISTS` | `409` | BR-04 |
| `COST_CENTER_CODE_ALREADY_EXISTS` | `409` | BR-04 |
| `POSITION_ALREADY_EXISTS` | `409` | BR-05 |
| `EMAIL_ALREADY_EXISTS` | `409` | BR-03 |
| `DEPARTMENT_NOT_FOUND` | `422` | BR-06, when creating an employee |
| `POSITION_NOT_FOUND` | `422` | BR-06, when creating an employee |

A unique-constraint violation from the database (two concurrent requests) is mapped to the same `409` code as the application check.

## 5. Events and messaging

Design in [ADR-0004](adr/0004-event-publishing-with-kafka-and-transactional-outbox.md).

### 5.1 Envelope

```json
{
  "eventId": "3f1c2a9e-5b7d-4c1e-9a2f-8d6b0e4c7a11",
  "eventType": "EmployeeStatusChangedEvent",
  "schemaVersion": 1,
  "occurredAt": "2026-12-08T23:10:00Z",
  "employeeId": "9b2e4f60-1c3a-4d8e-b7f5-2a6c9e0d1b34",
  "payload": {
    "employeeId": "9b2e4f60-1c3a-4d8e-b7f5-2a6c9e0d1b34",
    "previousStatus": "ACTIVE",
    "newStatus": "INACTIVE"
  }
}
```

### 5.2 Outbox relay

- Runs every 500 ms (`app.outbox.relay.interval`), reading up to 50 unpublished rows (`app.outbox.relay.batch-size`) ordered by `sequence_number`.
- Sends each row through `EventTransport`. On success it sets `published_at`. On failure it increments `attempts`, stores `last_error` and stops the batch, so later events are not published before earlier ones.
- Assumes a single application instance. Several instances would need row locking (`FOR UPDATE SKIP LOCKED`); out of scope.

### 5.3 Transports

The transport is chosen by `app.events.transport`; each profile sets it.

| Value | Producer | Consumer |
|---|---|---|
| `kafka` | `KafkaTemplate`, topic `employee.events`, key = `employeeId`, value = envelope JSON. `acks=all`, idempotent producer; the relay waits for the broker's acknowledgment (5 s timeout) | `@KafkaListener`, group `employee-history-recorder`. Three retries with a 1 s backoff, then the dead-letter topic `employee.events.DLT` |
| `in-process` | Spring `ApplicationEventPublisher` | Asynchronous `@EventListener` |

Both consumers live in `interfaces.messaging` and only call `RecordEmployeeEvent`.

### 5.4 Custom log

`EmployeeEventLogger` writes one INFO entry per recorded event, with the message `employee event recorded` and the fields `eventId`, `eventType`, `employeeId`, `occurredAt` and, for status changes, `previousStatus` and `newStatus`. No name or email (NFR-06).

## 6. Database schema

Flyway scripts in `infrastructure/src/main/resources/db/migration`, valid on PostgreSQL and on H2 in PostgreSQL mode ([ADR-0003](adr/0003-persistence-and-database-profiles.md)).

| Table | Columns | Constraints |
|---|---|---|
| `departments` | `id UUID`, `name VARCHAR(100)`, `name_normalized VARCHAR(100)`, `cost_center_code VARCHAR(20)` | PK `id`; unique `name_normalized`; unique `cost_center_code` |
| `positions` | `id UUID`, `title VARCHAR(100)`, `level VARCHAR(10)` | PK `id`; unique (`title`, `level`) |
| `employees` | `id UUID`, `name VARCHAR(150)`, `email VARCHAR(254)`, `department_id UUID`, `position_id UUID`, `status VARCHAR(10)`, `created_at TIMESTAMP WITH TIME ZONE` | PK `id`; unique `email`; FKs to `departments` and `positions`; index (`department_id`, `status`) |
| `employee_events` | `event_id UUID`, `employee_id UUID`, `event_type VARCHAR(100)`, `schema_version INT`, `occurred_at TIMESTAMP WITH TIME ZONE`, `recorded_at TIMESTAMP WITH TIME ZONE`, `payload VARCHAR(4000)` | PK `event_id` (idempotency); index `employee_id` |
| `outbox_events` | `sequence_number BIGINT GENERATED ALWAYS AS IDENTITY`, `event_id UUID`, `aggregate_id UUID`, `event_type VARCHAR(100)`, `schema_version INT`, `payload VARCHAR(4000)`, `occurred_at TIMESTAMP WITH TIME ZONE`, `published_at TIMESTAMP WITH TIME ZONE NULL`, `attempts INT`, `last_error VARCHAR(1000) NULL` | PK `sequence_number`; unique `event_id`; index `published_at` |

`employee_events` has no foreign key to `employees`: history must survive whatever happens to the source record.

## 7. Configuration and profiles

| Profile | Database | Events | Logs |
|---|---|---|---|
| `local` (default) | H2 in memory: `jdbc:h2:mem:employees;MODE=PostgreSQL;DATABASE_TO_LOWER=TRUE` | `in-process` | Plain text |
| `docker` | PostgreSQL from environment variables | `kafka` | JSON (Spring Boot structured logging) |

- Actuator exposes `health` and `info`.
- Swagger UI at `/swagger-ui.html`; OpenAPI document at `/v3/api-docs`.
- Docker Compose starts the app (profile `docker`), PostgreSQL and Kafka (single KRaft broker), with pinned image versions and health checks.

## 8. Testing

| Level | Where | Tools | Needs Docker |
|---|---|---|---|
| Domain unit tests | `domain` | JUnit, AssertJ | No |
| Use case unit tests, with in-memory fakes for the ports | `application` | JUnit, AssertJ | No |
| Controller contract tests (status codes, Problem Details) | `interfaces` | `@WebMvcTest` | No |
| Architecture rules | `bootstrap` | ArchUnit | No |
| Persistence, migrations, outbox relay | `infrastructure` | Testcontainers PostgreSQL | Yes |
| Kafka producer and consumer | `infrastructure`, `interfaces` | Testcontainers Kafka | Yes |
| End to end: create and deactivate an employee and see both events in `employee_events`, including a duplicate delivery | `bootstrap` | `@SpringBootTest`, Testcontainers, Awaitility | Yes |
| Smoke test of the `local` profile (H2 + in-process) | `bootstrap` | `@SpringBootTest` | No |

- Tests that need Docker live in a separate `integrationTest` source set. `./gradlew test` runs without Docker; `./gradlew check` runs everything.
- JaCoCo aggregates coverage across modules; `check` fails below 80% line coverage (NFR-04).
- Test names start with the requirement they verify, for example `BR-02 deactivating an inactive employee changes nothing`.

## 9. Traceability

| Requirement | Endpoint or component | Main tests |
|---|---|---|
| FR-01, BR-04 | `POST /departments`, `DepartmentRegistrationService` | Domain service, controller, persistence (unique constraints) |
| FR-02, BR-05 | `POST /positions`, `PositionRegistrationService` | Domain service, controller, persistence |
| FR-03, BR-03, BR-06, EV-01 | `POST /employees`, `EmployeeRegistrationService`, outbox | Domain, use case, controller, end to end |
| FR-04 | `GET /employees` | Use case, controller, persistence (paging) |
| FR-05 | `GET /employees/search` | Use case, controller, persistence (case-insensitive) |
| FR-06, BR-02, EV-02 | `DELETE /employees/{id}`, `Employee.deactivate` | Domain, use case, controller, end to end |
| FR-07 | `RecordEmployeeEvent`, consumers | Use case (duplicates), Kafka consumer, end to end |
| FR-08 | `GET /{resource}/{id}` | Controller |
| BR-07 | No delete in `EmployeeRepository`; `DELETE` maps to `deactivate` | Use case, end to end |
| NFR-01 | Module dependencies, ArchUnit | Architecture tests |
| NFR-02 | Profiles `local` and `docker` (section 7) | `local` smoke test, end to end with containers |
| NFR-03 | Outbox, relay | Relay tests (failure and retry) |
| NFR-05 | Structured logs, Actuator, `EmployeeEventLogger` | Logger unit test (fields present, no personal data) |
| NFR-07 | springdoc-openapi, README | Smoke test reaches `/v3/api-docs` |

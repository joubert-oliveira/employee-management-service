# Product Requirements Document — Employee Management Service

| | |
|---|---|
| **Status** | Draft for review |
| **Owner** | joubert-oliveira |
| **Last updated** | 2026-12-08 |
| **Related** | [Spec](spec.md) · [ADRs](adr/README.md) · [AI usage diary](../AI_USAGE.md) |

## 1. Context

The People & Management area of the bank needs a backend service to manage employees and the organizational structure they belong to (departments and positions). Changes to employees must be announced as asynchronous events, so other parts of the organization can react without being coupled to this service. The service must be easy to extend, with low coupling between business rules and technology.

## 2. Goals

- **G1.** Register departments, positions and employees through a REST API.
- **G2.** List and search employees, including by department.
- **G3.** Deactivate employees without losing their history.
- **G4.** Announce relevant employee changes as events, reliably, and keep an auditable history of them.
- **G5.** Keep the business rules isolated from frameworks, so the technology can change without rewriting the domain.

## 3. Non-goals

- Authentication and authorization (a production version would require them; see [ADR-0006](adr/0006-rest-api-conventions.md)).
- Updating employee data, departments or positions after creation.
- Deleting or deactivating departments and positions.
- Reactivating employees.
- Payroll, benefits, org charts or reporting.
- A user interface.

## 4. Users

| User | Need |
|---|---|
| HR operator (through an API client) | Register and maintain employees and the org structure |
| Internal systems | React to employee changes through events |
| Auditor | Know what changed for an employee and when |

## 5. Functional requirements

| ID | Requirement | Acceptance (summary) |
|---|---|---|
| FR-01 | Create a department with `name` and `costCenterCode` | Returns the created department. Name (case-insensitive) and cost center code are unique; a duplicate returns a conflict. |
| FR-02 | Create a position with `title` and `level` (`JUNIOR`, `PLENO`, `SENIOR`) | Returns the created position. The pair title + level is unique; a duplicate returns a conflict. |
| FR-03 | Create an employee with `name`, `email`, `departmentId` and `positionId` | The employee starts `ACTIVE` with `createdAt` set by the system. Email is unique. Department and position must exist. An `EmployeeCreatedEvent` is published. |
| FR-04 | List employees | Paginated. Returns only `ACTIVE` employees by default; an optional `status` filter returns `INACTIVE` ones. |
| FR-05 | Search employees by department | `?department=<name>` matches the department name case-insensitively. An unknown department returns an empty result, not an error. Same pagination and status rules as FR-04. |
| FR-06 | Deactivate an employee (`DELETE /employees/{id}`) | Status becomes `INACTIVE` and an `EmployeeStatusChangedEvent` is published. Repeating the call changes nothing and publishes nothing. An unknown id returns not found. See [ADR-0005](adr/0005-employee-deactivation-as-soft-delete.md). |
| FR-07 | Record every employee event | An internal consumer writes a structured log entry and a row in the employee event history (`employee_events`). Processing the same event twice records it once. |
| FR-08 | Get a department, position or employee by id | Supports the `Location` header returned on creation. **Addition beyond the brief.** |

## 6. Business rules

| ID | Rule |
|---|---|
| BR-01 | An employee is always either `ACTIVE` or `INACTIVE`. New employees are `ACTIVE`. |
| BR-02 | Only an `ACTIVE` employee can be deactivated; deactivating an `INACTIVE` one is a no-op. |
| BR-03 | Employee email is unique across all employees, active or not. |
| BR-04 | Department name is unique, ignoring letter case. Cost center code is unique. |
| BR-05 | Position title + level is unique. |
| BR-06 | An employee must reference an existing department and an existing position. |
| BR-07 | Employee records are never physically deleted by the API. |

## 7. Events

| ID | Event | Published when | Consumers |
|---|---|---|---|
| EV-01 | `EmployeeCreatedEvent` | An employee is created (FR-03) | History recorder (FR-07) |
| EV-02 | `EmployeeStatusChangedEvent` | An employee's status changes (FR-06) | History recorder (FR-07) |

Events are published at least once, in order per employee, only after the change is committed. Transport is Kafka when running with containers and in-process when running without them. See [ADR-0004](adr/0004-event-publishing-with-kafka-and-transactional-outbox.md).

## 8. Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-01 | **Architecture.** Hexagonal architecture with DDD; the domain has no framework dependencies, enforced by the build and by automated tests. ([ADR-0001](adr/0001-hexagonal-architecture-and-gradle-modules.md)) |
| NFR-02 | **Portability.** Runs without containers (H2 + in-process events) and with containers (PostgreSQL + Kafka via Docker Compose). ([ADR-0003](adr/0003-persistence-and-database-profiles.md)) |
| NFR-03 | **Event reliability.** No event is lost once the change that produced it is committed. ([ADR-0004](adr/0004-event-publishing-with-kafka-and-transactional-outbox.md)) |
| NFR-04 | **Testing.** Unit tests for domain and application, integration tests against real PostgreSQL and Kafka (Testcontainers), and tests for event publishing and consumption. Line coverage of at least 80%, enforced by the build. |
| NFR-05 | **Observability.** Structured (JSON) logs and health endpoints. Event logs carry `eventId`, `eventType` and `employeeId`. |
| NFR-06 | **Privacy.** Personal data (name, email) is not written to logs. No secrets in the repository. |
| NFR-07 | **Documentation.** OpenAPI with Swagger UI; README covering architecture, build, run, Docker, API examples and events. |

## 9. Assumptions

- The brief does not define status values, validation rules, pagination or delete semantics; these were decided in the ADRs.
- The brief's position level examples (Junior, Pleno, Sênior) are a closed list. `PLENO` keeps the business term instead of translating it.
- The event consumers live inside this service, as the brief asks, to demonstrate the flow. In production, they would usually be other services.

## 10. Open questions

- Retention and anonymization of inactive employees' personal data (LGPD) — out of scope, but the soft delete in [ADR-0005](adr/0005-employee-deactivation-as-soft-delete.md) makes it relevant.
- Cleanup of published outbox rows — out of scope; see [ADR-0004](adr/0004-event-publishing-with-kafka-and-transactional-outbox.md).

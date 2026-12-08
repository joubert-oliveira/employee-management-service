# ADR-0004: Event publishing with Kafka and a transactional outbox

- **Status:** Accepted
- **Date:** 2026-12-08

## Context

Creating an employee must publish `EmployeeCreatedEvent`; deactivating one must publish `EmployeeStatusChangedEvent`. Internal consumers write custom logs and an event history. The brief prefers Kafka, but the application must also run without containers.

Writing to the database and publishing to Kafka are two separate systems. If the service saves the employee and then fails to publish (broker down, crash between the two steps), the event is lost and the history is wrong. This is the dual-write problem.

## Decision

1. **Domain events.** Aggregates record their own events (`EmployeeCreatedEvent`, `EmployeeStatusChangedEvent`) when their state changes.
2. **Transactional outbox.** In the same database transaction that saves the aggregate, the application service appends its events to the `outbox_events` table. Either both are committed or neither is.
3. **Relay.** A scheduled poller in `infrastructure` reads unpublished outbox rows in creation order, sends each through the `EventTransport` port and marks it as published.
4. **Transport, chosen by profile:**
   - `docker`: Kafka. One topic, `employee.events`, with the employee id as the message key, so all events of an employee stay in order.
   - `local`: in-process, through Spring's `ApplicationEventPublisher` with asynchronous listeners. No broker needed.
5. **Consumers.** Inbound adapters (a Kafka listener, or a Spring event listener locally) call the same application use case, which writes a structured log entry and a row in `employee_events`.
6. **At-least-once delivery, idempotent consumers.** A row can be published twice (for example, if the relay crashes after sending and before marking it). `employee_events` has a unique `event_id`, so a duplicate is ignored.
7. **Envelope.** Every event carries `eventId`, `eventType`, `schemaVersion`, `occurredAt`, `employeeId` and a payload, serialized as JSON.

## Consequences

- No event is lost once the change is committed, and the transport can change without touching the domain or the use cases.
- The same flow runs with or without containers; only the transport differs.
- The history is eventually consistent: it appears after the next relay run, not instantly.
- Consumers must be idempotent, and tests must cover duplicates.
- Published outbox rows accumulate; cleanup is out of scope and documented as an open question.
- More moving parts to test: the relay, both transports, and Kafka through Testcontainers.

## Alternatives considered

- **Publish to Kafka after commit, without an outbox:** simpler, but loses events when the broker fails after the commit.
- **Spring Events only:** simplest and runs anywhere, but further from a production setup; the brief prefers Kafka.
- **Change data capture (Debezium):** solves the same problem with heavy infrastructure; too much for this scope.
- **RabbitMQ:** valid, but the brief prefers Kafka.
- **Spring Cloud Stream:** another abstraction over the broker; the `EventTransport` port already provides one.

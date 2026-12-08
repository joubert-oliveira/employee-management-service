# ADR-0005: Employee deactivation as soft delete

- **Status:** Accepted
- **Date:** 2026-12-08

## Context

The brief requires `DELETE /employees/{id}` and an `EmployeeStatusChangedEvent` when an employee is deactivated, but no deactivation endpoint and no status values. HR records in a bank usually must be kept, and an audit trail depends on them.

## Decision

- `Employee.status` is either `ACTIVE` or `INACTIVE`. New employees are `ACTIVE`.
- `DELETE /api/v1/employees/{id}` **deactivates** the employee: `Employee.deactivate()` changes `ACTIVE` to `INACTIVE` and records an `EmployeeStatusChangedEvent` with the previous and the new status. Responds `204 No Content`.
- **Idempotent:** deleting an `INACTIVE` employee responds `204`, changes nothing and publishes no event. An unknown id responds `404`.
- Lists and searches return only `ACTIVE` employees unless a `status` filter is given.
- No reactivation in this version.

## Consequences

- History and audit are preserved, and the status event has a clear meaning.
- Repeating a `DELETE` is safe, as HTTP expects of the method.
- `DELETE` does not remove data; the README and the OpenAPI description must say so.
- Personal data of inactive employees is kept indefinitely. A retention and anonymization policy (LGPD) would be needed in production; it is recorded as an open question in the PRD.

## Alternatives considered

- **Physical delete:** loses history, and the status event no longer makes sense.
- **`409 Conflict` when the employee is already inactive:** breaks the idempotency expected of `DELETE`.
- **Separate `PATCH /employees/{id}/status` endpoint:** cleaner REST, but outside the endpoints the brief lists. It can be added later if reactivation is needed.

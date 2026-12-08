# ADR-0006: REST API conventions

- **Status:** Accepted
- **Date:** 2026-12-08

## Context

The brief lists the endpoints but not their contracts: versioning, errors, status codes, pagination or search semantics.

## Decision

- **Versioning:** in the URI, under `/api/v1`.
- **Errors:** Problem Details (RFC 9457, which replaced RFC 7807), using Spring's native support. Validation errors list the invalid fields.
- **Status codes:**

  | Situation | Code |
  |---|---|
  | Resource created | `201 Created`, with `Location` header and the resource in the body |
  | Read | `200 OK` |
  | Employee deactivated | `204 No Content` |
  | Malformed request or invalid field | `400 Bad Request` |
  | Resource not found | `404 Not Found` |
  | Uniqueness violated (email, department name, cost center, title + level) | `409 Conflict` |
  | Employee references a department or position that does not exist | `422 Unprocessable Content` |

- **Pagination:** `page`, `size` and `sort` query parameters; default size 20, maximum 100. Responses use a stable page DTO, not Spring's internal page class.
- **Listing and search:** `GET /api/v1/employees` and `GET /api/v1/employees/search?department={name}` return only `ACTIVE` employees by default and accept an optional `status`. The search matches the department name exactly, ignoring case; an unknown department returns an empty page.
- **Validation:** Bean Validation on request DTOs in `interfaces`; business invariants in domain value objects, whose errors map to `400` or `422`.
- **JSON:** camelCase fields, UUIDs as strings, timestamps in ISO-8601 UTC.
- **Documentation:** OpenAPI with Swagger UI at `/swagger-ui.html`.
- **Security:** no authentication in this version (PRD non-goal). A production version would need OAuth2 / JWT.

## Consequences

- Clients get standard, predictable errors, and the version is visible in every call (easy to test with curl).
- `422` separates "the request is malformed" (`400`) from "the request is valid but refers to something that does not exist".

## Alternatives considered

- **Header versioning:** less visible and harder to try by hand.
- **`400` for missing references:** loses the distinction above.
- **`404` for missing references:** suggests the employee resource itself was not found.
- **Custom error format:** a standard already exists.

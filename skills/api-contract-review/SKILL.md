---
name: api-contract-review
description: "API contract review: OpenAPI/Swagger, REST and gRPC request and response schemas. Mass assignment, validation gaps, excessive data in responses, pagination and limits, idempotency keys, drift between spec and code. Use when a spec, proto files, DTOs or HTTP history are available."
---

# API contract review

Process, hypothesis passport, routing and stop rule: `watchtower-workflow`.

## 1. Purpose and scope

Find weak spots in what the API promises to accept and return, and gaps between the promise and the implementation.

In scope: mass assignment (including privileged fields), validation, excessive responses, pagination, rate and size limits, idempotency in the contract, errors, versions and undocumented methods, gRPC schemas.

Out of scope: the decision on object access (`authz-rbac-review`), login attempt limits (`authn-session-review`), correctness of the business process and actual duplicate side effects (`business-logic-fsm`).

A spec proves only the contract. A conclusion about behaviour needs code or HTTP history.

## 2. Where to look

**OpenAPI**

| Signal | What it suggests |
|---|---|
| One schema for request and response, no `readOnly` | The client may send service fields |
| `role`, `status`, `balance`, `owner_id`, `tenant_id`, `is_verified` in the request body | Mass assignment candidates |
| No `additionalProperties: false`, `type: object` without properties | Extra fields are not described |
| No `maxLength`, `maximum`, `maxItems`, `pattern`, `enum` | Bounds are not set |
| `limit`, `page_size`, `ids[]` without a maximum | Unlimited resource consumption |
| `POST` for a payment, transfer or order without an idempotency key | Risk of duplicates on retry |
| `security: []`, an operation without `security` | Public access, intended or not |
| `deprecated`, `/v1` next to `/v2`, `internal`, `debug` | Old and service surfaces |

**Code:** body bound straight to an ORM model, `**kwargs`, `Object.assign`, `BeanUtils.copyProperties`, `fields = "__all__"`; a database model returned without a DTO; a decoder that ignores unknown fields; a validator declared but not called.

**gRPC:** internal fields in public messages, `FieldMask` handling, missing validation (proto3 does not distinguish zero from an unset field without `optional`), reflection enabled, message size limits, unbounded streams, HTTP gateway annotations.

**Configs:** body limits and timeouts on the gateway, rate limit and its key, the list of published routes.

**HTTP records (`gray` and `black`):** Response fields the interface does not show; fields returned by `GET` but not offered for editing; lists without a visible limit; different field sets in list, detail and export; responses that contradict the spec; create operations without an idempotency key.

## 3. Hypotheses to build

- Is a service field saved if the client adds it to `POST` or `PATCH`?
- Is the set of writable fields the same for create, update and bulk import?
- Does the response return more than the interface shows: internal ids, hashes, other people's contacts, risk flags?
- Does the amount of data differ between list, detail, export and search?
- Is a limit from the spec enforced on the server or only in documentation and the frontend?
- Is there a server-side maximum for page size, id batch, nesting depth and date range?
- What does the contract promise for a retry with the same key? With the same key and a different body? Is the key bound to the user?
- Are there routes in code that are missing from the spec, and the reverse?
- Are the old API version and the gRPC gateway protected like the main path?
- Does the contract define error bodies that expose internal structure?

## 4. Alternative explanations

- The extra field is accepted but ignored: the server uses a separate DTO or an allowlist. A `200` proves nothing.
- Limits are set in code or on the gateway and simply not reflected in the spec.
- The field in the response is public by design or visible only to the owner.
- The endpoint is open on purpose: health, public catalogue, login.
- Deduplication relies on a unique constraint or a business key, without a header.
- The spec is outdated or generated incorrectly: a documentation problem, not a security one.
- Reflection is enabled only in the internal network.

## 5. Safe manual check

1. **Compare.** Match the schema, DTO, model and existing HTTP history. Build a table: field → who sets it → who sees it.
2. **Mass assignment:** in a test environment, on your own object, add one extra field with a harmless value, then read the object. The criterion is the stored value, not the response code. Do not change privileges or balances in production.
3. **Excessive data:** open your own object under a regular role and compare the response with what the interface needs.
4. **Validation:** a single request with one value just past the boundary. No enumeration or series.
5. **Pagination:** find the server maximum in code. In a test environment one request slightly above the limit is acceptable; do not send large values.
6. **Idempotency:** only in a test environment with a test payment provider, two identical sequential requests and a count of created records.
7. **Rate limit:** check by config and code, not by load.

Rollback: restore the original field value or delete the test object.

## 6. References

- CWE-915 (mass assignment), CWE-20 and CWE-1284 (validation), CWE-213 and CWE-200 (data exposure), CWE-770 (limits), CWE-837 (single action)
- OWASP API Security Top 10 (2023): API3 Broken Object Property Level Authorization, API4 Unrestricted Resource Consumption, API8 Security Misconfiguration, API9 Improper Inventory Management
- OWASP WSTG: WSTG-APIT-01, WSTG-APIT-03, WSTG-APIT-06, WSTG-APIT-07, WSTG-APIT-10
- OWASP ASVS 5.0: V2 Validation and Business Logic, V4 API and Web Service
- OpenAPI Specification: `readOnly`, `writeOnly`, `security`; RFC 9110, section on idempotent methods
- OWASP Cheat Sheets: Mass Assignment, REST Security, gRPC Security

---
name: authz-rbac-review
description: "Authorization and access control analysis: BOLA/IDOR, BFLA, role model bypass, tenant isolation, trust in client-supplied ids and claims. Use when the system has roles, object owners, organisations or administrative functions."
---

# Authorization and role model

Process, hypothesis passport, routing and stop rule: `watchtower-workflow`.

## 1. Purpose and scope

Check that every action is allowed for **this subject** on **this object** in **this tenant** and **this state**.

In scope: access to objects (BOLA/IDOR), functions (BFLA) and individual fields, vertical and horizontal privilege escalation, tenant isolation including cache entries, delegation and revocation of access, role or tenant claims trusted instead of current membership.

Out of scope: authenticity, lifetime and revocation of the token itself (`authn-session-review`), extra fields accepted through binding (`api-contract-review`), order of process steps (`business-logic-fsm`).

Start with a role × action × object matrix of what should be allowed. Without an expected rule you cannot claim it is broken. Cite the source of the rule as a fact, otherwise put the question in `unknowns`.

## 2. Where to look

**Code**

- Lookup by id only: `WHERE id = ?`, `findById(id)`, `get(pk=...)` without owner or tenant.
- Role check without an object check, and the reverse.
- Checks scattered across handlers instead of one policy. Each separate check is a place to forget one.
- Routes registered outside the group with auth middleware; middleware order.
- `user_id`, `tenant_id`, `role` taken from body, query or header (`X-User-Id`, `X-Tenant-Id`).
- A check present in `GET` but missing in `PATCH`, `DELETE`, export, batch operation, search, WebSocket or GraphQL resolver.
- Nested resources: `/orgs/{a}/projects/{b}` where the link between `b` and `a` is not checked.
- Background jobs and queues acting with system rights on an id from the message.
- Cache keys without tenant and role; direct links to files in storage.
- Access allowed by default when no rule is found.

**OpenAPI:** ids in path and body, `/admin`, `/internal`, `bulk`, `export`, `impersonate`, operations without `security`, scopes that differ between neighbouring methods.

**Configs and database:** gateway rules by path prefix, Row-Level Security policies, a database connection under a role that bypasses RLS, headers set by a trusted proxy.

**HTTP records (`gray` and `black`):** Object, owner or tenant ids sent by the client; the same operation used by several roles; different object sets for two accounts of one role; private data in a record with confirmed anonymous access; ids of other people's objects in lists; a role or tenant in a client header or body.

## 3. Hypotheses to build

- Can user A read or change user B's object knowing its id?
- Is the owner checked in every operation on the object or only on read?
- Can a regular role call an administrative function directly if the button is only hidden in the interface?
- Is the child object checked to belong to the parent from the URL?
- Can the client substitute the tenant through a field, header or claim that the server does not compare with membership?
- Is every item of a batch request checked or only the first?
- Can a user grant a role above their own or change their own role through a dedicated operation?
- Does access survive role removal, leaving the organisation or a change of owner: in a cache, an open socket, a background job, a claim?
- Can a cached response built for one user, role or tenant be served to another?
- Do search, counters and export return data hidden in the main list?
- Does the response differ for someone else's object and a non-existent one, revealing that it exists?

## 4. Alternative explanations

- The check is in another layer: middleware, service, RLS, global ORM filter, gateway. Walk the whole path to the database.
- The object is public or shared within the organisation by design.
- The `200` response is empty or contains the user's own data: compare the content, not the code.
- The id from the request is ignored and the real one is taken from the session.
- A trusted proxy sets the id header and drops the client value. A fact from the config is needed.
- A shared cache wrapper adds tenant and role to the key.
- The support role has broad access on purpose, with an audit trail.
- A UUID makes guessing harder but is not access control and does not disprove the hypothesis.

## 5. Safe manual check

Preparation: two of your own test accounts (A and B), in different test organisations if the system is multi-tenant, plus an account with the required role. Each has its own objects with recognisable markers.

1. **By code:** find where the subject, object, tenant and decision are computed for the request. A missing link is a strong fact.
2. **Read:** under A request one object of B known in advance. The hypothesis holds if B's marker is in the response. Do not enumerate ids.
3. **Change:** only in a test environment, only an object of B created for the check, using a reversible field. View the result under B, then restore the value.
4. **Functions:** under a regular role call an administrative read method. Check destructive and bulk functions by code.
5. **Tenant:** use the id of your own second organisation, not someone else's.
6. **Cache:** request the same resource under A and then under B and compare the owner markers.
7. **Revocation:** remove the role from the test account and repeat a safe read; note how long access lasted.

Control: the same request under the legitimate owner must work, otherwise a denial proves nothing.

Stop: real data of other people appeared. Do not save it, record the event without the content, report it.

## 6. References

- CWE-639 (IDOR), CWE-862 and CWE-863 (missing and incorrect authorization), CWE-269 (privilege management), CWE-566 (record access by key), CWE-807 (trust in client data)
- OWASP API Security Top 10 (2023): API1 BOLA, API3 BOPLA, API5 BFLA
- OWASP Top 10:2025: A01 Broken Access Control
- OWASP WSTG: WSTG-ATHZ-02, WSTG-ATHZ-03, WSTG-ATHZ-04, WSTG-ATHZ-06, WSTG-APIT-02, WSTG-APIT-04, WSTG-IDNT-01
- OWASP ASVS 5.0: V8 Authorization
- OWASP Cheat Sheets: Authorization, Insecure Direct Object Reference Prevention, Multi-Tenant Security
- PostgreSQL: Row Security Policies, especially table owner and `BYPASSRLS`

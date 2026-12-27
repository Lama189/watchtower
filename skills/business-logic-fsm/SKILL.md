---
name: business-logic-fsm
description: "Business logic and invariant analysis: state machines (skipped steps, repeated and reverse transitions), race conditions and TOCTOU, negative amounts, overflow and rounding in financial calculations. Use for payments, orders, limits, approvals and any multi-step process."
---

# Business logic, states and invariants

Process, hypothesis passport, routing and stop rule: `watchtower-workflow`.

## 1. Purpose and scope

Find cases where each request is correct on its own but the result breaks a business rule.

In scope: state machines, step order and repetition, duplicate side effects, concurrent access and isolation levels, limits set by business rules, money and units, consistency between services.

Out of scope: object permissions (`authz-rbac-review`), schema validation and idempotency keys in the contract (`api-contract-review`), webhook authenticity (`authn-session-review`), cache or queue diverging from committed data (`data-crypto-secrets`).

Before hypotheses, build from the facts:

1. **State machine:** states, transitions, who initiates, condition, side effect.
2. **Invariants:** for example, "refunds never exceed the payment", "ledger entries sum to zero", "a coupon is applied once", "the author of a request does not approve it".

If a rule was derived from code and not from requirements, say so and ask the product owner.

## 2. Where to look

**States**
- `status` assigned without checking the previous value; `UPDATE` without `AND status = ...`.
- Several places change the same state: API, webhook, admin panel, cron, queue consumer.
- The client sends `status`, `step`, `price`, `total`, `discount`.
- A final state can be entered again. A `default` branch lets the request through.

**Concurrency**
- Read → check → write without a lock, version or atomic condition.
- Check in one transaction, action in another; an external call between them.
- Uniqueness checked by a query, not by a database constraint.
- Isolation level lower than the logic assumes; in-memory lock with several replicas; lock TTL shorter than the operation.
- At-least-once delivery without deduplication; a webhook processed twice or out of order.

**Money and numbers**
- `float` or `double` for amounts; rounding at every step; different modes in different services.
- No check of sign, zero and upper bound; quantity times price in a type that can overflow; narrowing conversion.
- Minor units and currencies mixed up; number of decimals depends on the currency; the rate is taken at different moments.
- The remainder of a split amount is not distributed.

**OpenAPI:** `/confirm`, `/cancel`, `/refund`, `/approve`, `/apply`, `/withdraw`; numbers without `minimum` and `maximum`; `type: number` for money; `status` in the body.
**Database schema:** presence of `CHECK`, `UNIQUE`, foreign keys, a version column.

**HTTP records (`gray` and `black`):** Status values and the requests that change them; price, total, discount or step sent by the client; the same final operation offered by several routes; rounding differences between items and total; limits shown in the interface. Races and isolation levels are `no_data` until tested in a dedicated environment.

## 3. Hypotheses to build

- Can step N+1 be called without completing N?
- What does repeating a transition give: an error, the same result or a second side effect?
- Is a reverse transition possible: cancel after shipping, change after approval?
- Does the server recompute price and discount or trust the client? Is the order content fixed by the time of payment?
- Does the invariant hold if two requests read the same state before writing?
- Is the limit applied atomically and on the same time boundary as in the requirements?
- Can the sum of partial refunds exceed the payment?
- Does a negative or zero value lead to a credit instead of a debit?
- Where does the rounding difference go, and can it be accumulated by splitting operations?
- What remains if the external provider accepted the payment and the local transaction rolled back? And the reverse?
- Does the webhook handler compare amount, currency and current order state?
- Can one person perform both roles in an approval process?

## 4. Alternative explanations

- The database holds the invariant: `UNIQUE`, `CHECK`, a conditional `UPDATE` with a row count check, `SELECT ... FOR UPDATE`, `SERIALIZABLE` with retry.
- Repetition is safe: the operation is idempotent and returns the previous result.
- The transition is allowed by the rules but not documented. Ask the process owner.
- Operations are serialised by a queue partition keyed by object or by a single worker.
- A negative amount is a legitimate correction by an internal role.
- Reconciliation or a compensating operation closes the gap. Find out how soon, and whether funds can be withdrawn before that.
- The price from the client is used only for display or comparison, not for charging.

## 5. Safe manual check

State-changing checks are done **only in a local or dedicated environment**, with a test provider and your own objects. In production only reading code and viewing your own records is acceptable.

1. **Transition table:** fill in "from → to → where it is checked" from code. An empty third column is a hypothesis candidate.
2. **Skipped step:** create a test object and call the next step early once. Look at the state and side effects, not only the response code.
3. **Repeat:** repeat a completed operation sequentially and count records and ledger entries.
4. **Race:** first work through the transactions on paper, writing out the interleaving of two workers. If needed, write an integration test on a local database: two transactions with a synchronisation point between read and write. Do not send parallel requests to shared environments.
5. **Money:** unit tests of the calculation function at the boundaries: zero, smallest unit, negative, type maximum, division with a remainder, a currency without decimals. Compare the sum of parts with the whole.
6. **Failure in the middle:** in a local test replace the external service with a stub that times out and check the final state.

Rollback: delete test objects or recreate the environment database. Record the state before and after.

Stop: the operation touches real money, notifications or partners.

## 6. References

- CWE-841 (step order), CWE-840 (category "Business Logic Errors"), CWE-837 (single action)
- CWE-362 (races), CWE-367 (TOCTOU), CWE-662 (synchronisation)
- CWE-190 (overflow), CWE-681 (numeric conversion), CWE-682 (incorrect calculation), CWE-1339 (precision), CWE-1284 (quantity bounds)
- OWASP API Security Top 10 (2023): API6 Unrestricted Access to Sensitive Business Flows
- OWASP Top 10:2025: A06 Insecure Design
- OWASP WSTG: WSTG-BUSL-01 to WSTG-BUSL-07, WSTG-BUSL-10, WSTG-BUSL-11
- OWASP ASVS 5.0: V2 Validation and Business Logic, V15 Secure Coding and Architecture
- PostgreSQL: Transaction Isolation, Explicit Locking; ISO 4217 (currency minor units)

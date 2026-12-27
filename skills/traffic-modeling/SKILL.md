---
name: traffic-modeling
description: "Build a system model without server source: endpoints, roles, objects and states from sanitized HTTP history, client-side code and OpenAPI, plus the wave 0 observation plan. Use in gray or black mode, before the first wave of hypotheses."
---

# Modeling a system from the outside

Process, passport, routing and stop rule: `watchtower-workflow`. This skill supplies facts and a model. It never owns a card: `domain` is always one of the domain skills.

## 1. Purpose and scope

Turn records of normal use into a map precise enough to build hypotheses on. You only read records; the engineer uses the application and records them.

Read only sanitized history. If you see a live token, password or personal data, stop, name the record and field without the value, and ask for a cleaned copy.

## 2. Wave 0: observation plan

Produce it when the history does not cover the main roles and operations. It contains no hypotheses.

| Field | Content |
|---|---|
| Step | O-001, O-002 ... |
| Role and account | Which of the engineer's own test accounts |
| Action | An ordinary action in the interface |
| What it shows | Which gap in the model it closes |
| Side effects | What it creates or changes, and how to undo it |

- Ask only for actions the interface offers to that role.
- Ask for the same actions under two accounts of one role, and under each different role: the comparison is the main source of facts.
- Payments, notifications and deletion only in a test environment.
- After the plan, stop and wait for the records.

## 3. What to build

1. **Endpoints:** method, path template, parameters, roles seen using it, authentication seen, response fields.
2. **Roles:** which operations each role was seen performing. "Not seen" does not mean "forbidden".
3. **Objects:** identifiers, their format, owner and tenant fields, links between objects.
4. **States:** values seen, transitions seen, which request caused each.
5. **Differences:** the same operation under different accounts: status, set of fields, set of objects.
6. **Expected rules:** each with its source. Mark a rule taken from the interface or from role differences as inferred, and add it to `unknowns` for confirmation.

## 4. Sources and what they prove

| Source | Proves | Does not prove |
|---|---|---|
| HTTP record | This response to this request, role and time | A rule for other roles or objects |
| OpenAPI | The declared contract | That the route is deployed or behaves this way |
| Client-side code | The client knows this route or field | That the server accepts it |
| Interface | What the role is offered | What the server allows |

## 5. Pitfalls

- Some export tools remove credentials. A record without `Authorization` or cookies is not proof of anonymous access: ask how it was exported.
- A cached or `304` response may not reflect the current server decision.
- A proxy or CDN may produce the response instead of the application.
- Equal placeholders mean equal values only if the files were sanitized together.
- Calls between servers, background jobs and administrative tools do not appear in client history. List these as blind spots and ask for documentation.
- An empty list may mean no access or no data.

## 6. Output before the first wave

The endpoint, role and object tables, the coverage matrix with `no_data` cells, the list of blind spots, and the materials that would close them. Then continue with the cycle in `watchtower-workflow`.

---
name: code-review-patterns
description: "Static source review for dangerous patterns: injection, unsafe deserialization, SSRF, path traversal, exception handling errors, sensitive data in logs. Use when source code is available and untrusted data must be traced to a dangerous operation."
---

# Dangerous code patterns

Process, hypothesis passport, routing and stop rule: `watchtower-workflow`.

## 1. Purpose and scope

Find places where untrusted data reaches a dangerous operation without a suitable control. The unit of analysis is a path: **source → transformations → control → sink**.

In scope: injection (SQL/NoSQL, OS commands, templates, LDAP, XSS at the rendering side), deserialization, XXE, SSRF, path traversal, exception handling, everything application code writes to logs and error messages.

Out of scope: object permissions (`authz-rbac-review`), secret storage and PII outside logs (`data-crypto-secrets`), library versions and debug flags (`deps-config-review`).

## 2. Where to look

**Sources:** path and query parameters, body, headers, cookies, file names, queue messages, webhooks, external API responses, and database fields a user filled in earlier (second-order injection).

| Class | Signals in code |
|---|---|
| SQL/NoSQL | Query built by concatenation or formatting, raw ORM methods, dynamic `ORDER BY`, table or column names, a JSON object passed straight into a filter |
| OS commands | Launch through a shell, `shell=True`, `sh -c`, user value in arguments (including one starting with `-`) |
| Templates and HTML | Template built from input; escaping disabled: `\|safe`, `template.HTML`, `dangerouslySetInnerHTML`, `v-html` |
| Deserialization | `pickle`, `yaml.load` without a safe loader, `ObjectInputStream`, `unserialize`, `BinaryFormatter`, polymorphic types in JSON |
| XML | Parser with DTD and external entities enabled |
| SSRF | HTTP client with URL or host from input: webhooks, import by link, previews, PDF rendering, avatars; redirects followed; the string is checked instead of the resolved IP |
| Path traversal | `join` with a name from input, file serving, archive extraction, prefix check before normalisation, symlinks |
| Exceptions | Empty `catch`, ignored `err`, access granted when a check fails, execution continuing after a failure, stack trace in the response, no rollback |
| Logs | Whole request body, `Authorization` header, tokens, cards, documents; input without newline normalisation |

In OpenAPI: fields `url`, `callback`, `webhook`, `file`, `path`, `template`, `filter`, `sort`, `query`; types `application/xml` and `multipart/form-data`.
In configs: log level, egress rules, upload directories.

**HTTP records (`gray` and `black`):** URL, file name, template or sort expression accepted from the client; stack traces, SQL or parser errors and internal paths in responses; a stored value returned without escaping in HTML. Logs and exception handling are `no_data`.

## 3. Hypotheses to build

- Does value X from the request reach sink Y without parameterisation or an allowlist? List every function in between.
- Are only values parameterised, while a column name or sort direction is inserted as a string?
- Can the server reach an internal address if the user sets the URL? Is the address checked after DNS resolution and after each redirect?
- Does the final path stay inside the base directory after normalisation and symlink resolution?
- Can an untrusted source control the deserialised data or the object type?
- What happens on an exception inside a check: is the request denied or let through (fail-open)?
- Is the operation left half done if a failure occurs between two steps?
- Do tokens and personal data reach logs at the level enabled in production?
- Is a stored user value later used elsewhere as trusted?

## 4. Alternative explanations

- The ORM or driver parameterises the query although the code looks like concatenation.
- The value comes from a constant or enum, or a validator higher in the stack restricts it.
- The template engine escapes by default and the opt-out applies to static content.
- The process is started with an argument list and no shell. Argument injection is still possible.
- Only an administrator sets the URL and outbound traffic is restricted. This lowers the risk but does not prove correctness.
- The logger masks fields through middleware or a formatter.
- The code is not called, or belongs to tests, migrations or an internal utility. Check the callers.
- The exception is deliberately suppressed for an optional operation such as metrics.

## 5. Safe manual check

1. **Read first.** Walk the path from handler to sink, find all callers and middleware. Many hypotheses close here.
2. **Unit test in a local environment.** Pass a harmless value with a special character (for example, an apostrophe in a surname) and look at the resulting query, path or argument list. Do not touch the live system.
3. **SQL:** enable the query log of the local database and confirm the value is passed as a parameter.
4. **SSRF:** in the local environment use the URL of your own test server and check the address validation function. Do not request internal addresses or cloud metadata.
5. **Paths:** in a local temporary directory check that the path-building function does not leave the base directory.
6. **Exceptions:** in a test, replace the dependency with a failing stub and check that access is denied and the transaction is rolled back.
7. **Logs:** make a normal request from your own test account with a recognisable marker and look for it in the test environment logs.

Stop: if the check needs other people's data or production, use `blocked` and ask the developers.

## 6. References

- CWE-89 (SQL), CWE-943 (NoSQL), CWE-78 and CWE-88 (commands and arguments), CWE-79 (XSS), CWE-1336 (templates), CWE-90 (LDAP)
- CWE-502 (deserialization), CWE-611 (XXE), CWE-918 (SSRF), CWE-22 (path traversal)
- CWE-755 and CWE-636 (exceptions and fail-open), CWE-209 (data in errors), CWE-532 and CWE-117 (logs)
- OWASP Top 10:2025: A01 (includes SSRF), A05 Injection, A08, A09, A10
- OWASP ASVS 5.0: V1 Encoding and Sanitization, V5 File Handling, V16 Security Logging and Error Handling
- OWASP WSTG: INPV and ERRH sections, WSTG-ATHZ-01
- OWASP Cheat Sheets: Injection Prevention, Query Parameterization, SSRF Prevention, Deserialization, Logging

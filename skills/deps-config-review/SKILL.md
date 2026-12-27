---
name: deps-config-review
description: "Dependency and configuration review: manifests and lock files, Dockerfile and Compose, CI, CORS, security headers, default settings, debug flags. Use when build, deployment, proxy or application config files are available."
---

# Dependencies and configuration

Process, hypothesis passport, routing and stop rule: `watchtower-workflow`.

## 1. Purpose and scope

Find risks that come not from application logic but from what the application is built from and how it is run.

In scope: dependencies and supply chain, images and Compose, CI, CORS, security headers, trusted proxy settings, default values, debug modes, open ports.

Out of scope: secrets, keys and default passwords in any of these files (`data-crypto-secrets`), session cookie flags and CSRF (`authn-session-review`), rate and size limits (`api-contract-review`).

The main question of this domain: **does this file actually apply in production?** A config from the repository proves intent, not the state of the environment.

## 2. Where to look

| Area | Signals |
|---|---|
| Manifests | `package.json`, `go.mod`, `requirements.txt`, `pom.xml`: wide ranges, `latest`, dependencies by git branch or URL |
| Lock files | Missing, out of sync with the manifest, no hashes; installation without strict mode (`npm install` instead of `npm ci`) |
| Package sources | Internal names without a scope together with a public registry; `--extra-index-url`; install scripts |
| Dockerfile | No `USER`, tag without a digest, `COPY . .` without `.dockerignore`, `curl ... \| sh`, dev dependencies in the final image |
| Compose | `privileged`, mounted `docker.sock`, `network_mode: host`, database ports published on all interfaces |
| CI | Third-party actions by tag, broad token rights, fork builds with access to protected variables, unchecked input in steps |
| CORS | Reflected `Origin` together with `credentials`, check by substring or suffix, `null` allowed |
| Headers | No CSP, HSTS, `X-Content-Type-Options`, `frame-ancestors`; `unsafe-inline` |
| Modes | `DEBUG=true`, profiler, Swagger UI, metrics, actuator, database console, verbose errors |
| Proxy | `X-Forwarded-*` trusted from any source; paths parsed differently by the proxy and the application |

**OpenAPI:** `servers` with internal and test addresses, service routes.
**Source precedence:** values in code → file → environment variables → orchestrator settings. Determine which one wins.

**HTTP records (`gray` and `black`):** Security and CORS headers; server and framework versions in headers; source maps, API documentation or debug pages linked from the client; test addresses in client-side code; verbose errors. Versions in headers may be hidden or wrong. Images, CI and lock files are `no_data`.

## 3. Hypotheses to build

- Is the vulnerable version part of the built artifact, and is the affected function called?
- Is the build reproducible, or will the same commit get other versions tomorrow?
- Can an internal package name be resolved from a public registry?
- What does a process with the container's rights get if the application is compromised: root, the Docker socket, neighbouring services?
- Are the database, cache, metrics or a debug route reachable from outside?
- Can a third-party site read an API response on behalf of a logged-in user?
- What value does a security setting take if the variable is not set: safe or permissive?
- Do dev, stage and prod configs match in terms of protection? Which one is actually applied?
- Can a client forge its IP or scheme through a header and bypass a limit or check?
- Can a build from an external pull request get protected variables or publishing rights?

## 4. Alternative explanations

- The vulnerable package is used only in development or tests and does not reach the image.
- The vulnerable function is not called, or the distribution backported the fix without changing the main version.
- Compose is meant for local development and production is described elsewhere.
- The user is set in the orchestrator (`runAsNonRoot`), not in the Dockerfile.
- The CDN or proxy adds headers and CORS.
- `Access-Control-Allow-Origin: *` without credentials is acceptable for public data.
- CSP has almost no effect on a pure JSON API; HSTS only matters over HTTPS.
- The port is published in the file but closed by network policy. A fact is needed.
- For a library, no lock file in the repository may be accepted practice.

A missing header alone is rarely a vulnerability. For high priority, show which attack it would stop in this system.

## 5. Safe manual check

1. **Versions:** take the exact version from the lock file and compare it with OSV or the vendor advisory. Do not state CVE numbers and ranges from memory: without a source, put them in `unknowns`.
2. **Reachability:** find imports and calls of the affected function. Do not run exploits.
3. **Image:** build locally or obtain your own image, look at the user, layers and package list.
4. **Final config:** print the merged Compose configuration (`docker compose config`). The output contains substituted values: mask secrets.
5. **Effective values:** ask the operations engineer for a masked production config.
6. **Headers and CORS:** look at the response to your own normal request in DevTools. Confirm the `Origin` check by code or a unit test of the function.
7. **Ports:** compare Compose, firewall and load balancer rules. Do not scan; ask the infrastructure owner.
8. **Safe default:** start the application locally without the variable and look at the resulting mode.

There are no side effects for the target system: the checks are local or read-only.

## 6. References

- CWE-1395 (vulnerable dependencies), CWE-1104 (unmaintained components), CWE-494 (download without integrity check), CWE-829 (code from an untrusted source)
- CWE-942 (permissive CORS), CWE-1188 (insecure defaults), CWE-489 (debug code), CWE-250 (unnecessary privileges), CWE-1021 (clickjacking), CWE-348 (less trusted data source)
- OWASP Top 10:2025: A02 Security Misconfiguration, A03 Software Supply Chain Failures, A08
- OWASP API Security Top 10 (2023): API8, API9
- OWASP WSTG: CONF section, especially WSTG-CONF-02, WSTG-CONF-06, WSTG-CONF-10; WSTG-CLNT-07, WSTG-CLNT-08
- OWASP ASVS 5.0: V3 Web Frontend Security, V13 Configuration, V15 Secure Coding and Architecture
- OSV.dev, GitHub Advisory Database, SLSA, CIS Docker Benchmark
- MDN: CORS, Content-Security-Policy; OWASP Cheat Sheets: Docker Security, HTTP Headers

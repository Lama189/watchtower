---
name: data-crypto-secrets
description: "Data protection and cryptography review: secret storage, password hashing, weak algorithms and modes, randomness, transactions and cache, PII leaks. Use when analysing handling of keys, passwords, personal and payment data, caches and backups."
---

# Data, cryptography and secrets

Process, hypothesis passport, routing and stop rule: `watchtower-workflow`.

## 1. Purpose and scope

Check that sensitive data is protected along its whole path: input → processing → storage → cache → backup → deletion.

In scope: secrets and keys wherever they are found, including signing keys; password hashing; encryption; randomness and at-rest storage of tokens; TLS between services; cache or queue diverging from committed data; cache lifetime and headers; PII outside logs.

Out of scope: token verification, lifetime and revocation (`authn-session-review`); sensitive data in logs and error messages (`code-review-patterns`); a cache entry served to the wrong user or tenant (`authz-rbac-review`); money invariants and races (`business-logic-fsm`).

Start with a data map: which classes exist (secrets, credentials, PII, payment data), where they are stored, who reads them.

**Never quote a found secret or test whether it works.** Give the location, type and a masked fragment, and recommend rotation.

## 2. Where to look

| Area | Signals |
|---|---|
| Secrets | Literals `password`, `secret`, `token`, `api_key`, `BEGIN PRIVATE KEY`; `.env` in the repository; default value when a variable is empty; `ARG` and `ENV` in Dockerfile; default passwords in Compose; secrets in the frontend bundle; git history, if provided; one key for several environments |
| Passwords | MD5, SHA-1, SHA-256 without a KDF; no salt; low cost of bcrypt, scrypt, Argon2, PBKDF2; truncation of long passwords; comparison not in constant time |
| Encryption | DES, 3DES, RC4, ECB; CBC without an integrity check; constant or repeated IV/nonce, especially in GCM; home-made schemes; key next to the data; key from a password without a KDF |
| Randomness | `Math.random`, `math/rand`, `random` for tokens, codes, links |
| Token storage | Reset, invitation or API tokens stored in clear text |
| TLS | `InsecureSkipVerify`, `verify=False`, `rejectUnauthorized: false`; `http://` between services; `sslmode=disable` |
| Cache | No TTL; personal response without `Cache-Control: private` or `no-store`; sensitive data in a shared cache |
| Transactions | Write to cache or queue before commit; rollback error ignored; reading a lagging replica right after a write |
| PII | Full numbers and documents in responses, URLs, analytics, error trackers; production data in a test environment; soft delete without a retention period |

**OpenAPI:** `password`, `ssn`, `passport`, `card`, `phone` in responses; sensitive values in query; real data in `example`.
**Configs:** source of secrets, rotation, encryption of volumes and backups, bucket access.

**HTTP records (`gray` and `black`):** Full personal or payment data in responses and URLs; caching headers on personal responses; short or sequential codes and links; keys in client-side code; `http://` addresses. Hashing, key storage and backups are `no_data`.

## 3. Hypotheses to build

- Is the secret found in code used in a real environment or is it a placeholder?
- Will the service start with a known default key if the variable is not set?
- Can the key be rotated without downtime and data loss? Is there a key version?
- Do the hashing algorithm and cost match current recommendations? Are old hashes migrated?
- Can a nonce repeat with the same key: in-memory counter, restart, several replicas?
- Will the system detect a modified ciphertext?
- Is an invitation, reset or public link token predictable? Is it stored in clear text?
- Can a browser or intermediate proxy keep a personal response?
- What do the cache and queue consumers see if the transaction rolled back after publication?
- Where else is PII copied: analytics, error tracker, search index, backups? Is it deleted from there?
- Does the support role see full values where a mask is enough?

## 4. Alternative explanations

- The value is a test placeholder, an example or a key that is public by design (publishable key, public half of a pair).
- MD5 or SHA-1 is used for ETag, deduplication or compatibility, not for security.
- A fast hash is acceptable for a random high-entropy token. For a password it is not.
- A non-cryptographic generator is used for jitter, sampling or tests.
- Certificate checking is disabled only in a test build. Confirm with a build condition or production config.
- The mesh, cloud disk or KMS provides encryption. A fact from the infrastructure is needed.
- Data is published through an outbox and the order relative to commit is kept.

## 5. Safe manual check

1. **Secrets:** trace where the variable is read and where it comes from in production. The owner establishes whether it is valid; do not log in with found data.
2. **Default value:** start the service locally without the variable. It should refuse to start.
3. **Passwords:** look at the parameters in code and the hash format of your own test user in the local database. Do not export other people's hashes or crack anything.
4. **Encryption:** unit test: encrypt one value twice and compare the results; change a byte of the ciphertext and check that decryption is refused.
5. **Randomness:** determined by reading code; statistics on live tokens are not needed.
6. **TLS:** check the client config. In a local environment start a server with a self-signed certificate: the connection should be refused.
7. **Cache:** look at the caching headers of your own response and at the TTL in code or config.
8. **PII:** create a test profile with fictional data and trace the marker through responses and indexes of the test environment. Then delete the profile and search again.

Stop: the materials contain real personal data or a live key. Stop copying and notify the owner.

## 6. References

- CWE-798 (secrets in code), CWE-312 and CWE-319 (clear-text storage and transmission), CWE-522 (credential protection)
- CWE-916 (weak password hashing), CWE-327 and CWE-328 (weak algorithms), CWE-323 (nonce reuse), CWE-353 (no integrity check), CWE-338 (weak PRNG), CWE-208 (timing difference)
- CWE-295 (certificate validation), CWE-524 (sensitive data in cache), CWE-359 (PII exposure)
- OWASP Top 10:2025: A04 Cryptographic Failures
- OWASP WSTG: WSTG-CRYP-01 to WSTG-CRYP-04, WSTG-ATHN-05
- OWASP ASVS 5.0: V11 Cryptography, V12 Secure Communication, V14 Data Protection
- OWASP Cheat Sheets: Password Storage, Cryptographic Storage, Secrets Management
- NIST SP 800-38D (GCM), NIST SP 800-57 (key management); PCI DSS if card data is present

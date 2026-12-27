---
name: authn-session-review
description: "Authentication and session review: JWT (alg, exp, claims, key selection), cookies and flags, CSRF, OAuth/OIDC/SAML SSO, password reset, MFA, session revocation. Use when analysing login, token issuance and verification, account recovery and federation."
---

# Authentication and sessions

Process, hypothesis passport, routing and stop rule: `watchtower-workflow`.

## 1. Purpose and scope

Check that the system establishes identity correctly, holds it reliably and stops trusting it in time.

In scope: login and registration, verification, lifetime and revocation of JWTs and server sessions, cookies, CSRF, OAuth/OIDC/SAML, password reset flow, MFA, attempt limits, logout, webhook authenticity.

Out of scope: rights after login and trust in role claims (`authz-rbac-review`); password hashing, storage and rotation of signing keys, randomness and at-rest storage of tokens (`data-crypto-secrets`); tokens written to logs (`code-review-patterns`).

Consider **every** path to a session: password, SSO, reset, invitation, magic link, mobile client, API key, impersonation. Protection equals the weakest of them.

## 2. Where to look

| Area | Signals |
|---|---|
| JWT | `decode` instead of `verify`, algorithm taken from the token header, no list of allowed algorithms, `exp`, `nbf`, `iss`, `aud` not checked; key chosen by `kid`, `jku`, `x5u` from the token |
| Token type | `id_token` accepted as an access token; a reset token works for login; a token from another environment or service is accepted |
| Sessions | Id does not change after login and privilege elevation; no absolute lifetime; logout only clears the cookie |
| Cookies | No `HttpOnly`, `Secure`, `SameSite`; broad `Domain`; no `__Host-` prefix |
| CSRF | Cookie authentication and state-changing methods without a token or Origin check; changes through `GET` |
| OAuth/OIDC | Loose `redirect_uri` comparison; `state`, `nonce`, PKCE missing or not verified; accounts linked by an unverified email |
| SAML | The verified part of the document is not the part used; audience, lifetime and assertion replay not checked |
| Password reset | Token is reusable or has no expiry; link built from the `Host` header; old sessions stay alive |
| MFA | Full session issued before the second factor; no attempt limit; reusable code; MFA reset or disable without re-authentication |
| Webhooks | Signature or timestamp of the sender not verified |

**OpenAPI:** `securitySchemes`, scopes, routes `/login`, `/token`, `/refresh`, `/reset`, `/verify`, `/callback`, `/logout`; tokens in query.
**Configs:** token lifetimes, redirect URI list, allowed clock skew, issuer and audience per environment.

**HTTP records (`gray` and `black`):** Cookie flags in `Set-Cookie`; session id before and after login; claim names and lifetime of your own token; tokens in URLs; presence of `state`, `nonce` and `code_challenge`; responses between the password and the second factor; different replies for known and unknown users.

## 3. Hypotheses to build

- Is the algorithm fixed on the server or determined by the token itself?
- Will the service accept a token issued for another service, environment or purpose?
- What happens to access and refresh tokens after logout, password change and user blocking?
- Is reuse of a refresh token detected after rotation?
- Does the session identifier change at login?
- Are protected routes reachable between the password and the second factor?
- Can MFA be bypassed through password reset, SSO, an old API or "remember this device"?
- Are `state`, `nonce` and PKCE bound to a specific browser session?
- Can someone else's account be linked if the external provider did not verify the email?
- Is the reset token single-use, time-limited and invalidated when a new one is issued?
- Are attempts limited per account and not only per IP?
- Do response and timing differ for an existing and a non-existent user?
- Is the webhook sender verified before the event is processed?

## 4. Alternative explanations

- `decode` without verification is used to read a header or on the client, and the signature was verified earlier, for example on the gateway. Check whether the service is reachable around the gateway.
- The library checks `exp` and the algorithm by default. Compare with the documentation of the **installed** version.
- A cookie without `HttpOnly` is needed by the frontend and is not a session one: CSRF token, theme.
- CSRF does not apply if the token is sent only in the `Authorization` header.
- A short-lived access token without instant revocation is a deliberate trade-off. Weigh the lifetime and how critical the operations are.
- `SameSite` is not set but the browser applies `Lax`. The behaviour depends on the browser; do not count it as a control.
- Attempt limits are implemented in the WAF or at the identity provider.

## 5. Safe manual check

Only your own test accounts. Mask tokens in artifacts.

1. **By code and config:** write out the token verification parameters and compare them with the library documentation.
2. **JWT:** decode your own token locally and look at claims and lifetime. Cover algorithm, `aud` and `exp` checks with a unit test of the verifier in a local environment with test keys.
3. **Cookies:** look at flags in DevTools after your own login; compare the session id before and after.
4. **Revocation:** log out or change the password, then repeat one safe `GET` with your own old token.
5. **Reset:** request it for your own account, use the link, open it again; separately check expiry and invalidation of the previous link.
6. **MFA:** after the password and before the second factor, open one protected read route.
7. **OAuth:** log in and use your own HTTP history to check that `state`, `nonce` and `code_challenge` are present and unique. Review redirect URI comparison in the config.
8. **Attempt limits:** confirm by code and config. Do not guess credentials; check the threshold only in a test environment on your own account.
9. **Webhooks:** unit-test the signature check locally with a test key.

Rollback: restore the password and MFA settings, end test sessions.

## 6. References

- CWE-287 (authentication), CWE-347 (signature verification), CWE-1463 (session lifetime), CWE-1464 (session invalidation), CWE-384 (session fixation), CWE-352 (CSRF)
- CWE-640 (password recovery), CWE-307 (attempt limits), CWE-308 (single factor), CWE-601 (open redirect), CWE-204 (distinguishable responses)
- CWE-1004, CWE-614, CWE-1275 (cookie flags: HttpOnly, Secure, SameSite)
- RFC 8725 (JWT Best Current Practices), RFC 9700 (OAuth 2.0 Security BCP), RFC 7636 (PKCE), OpenID Connect Core
- OWASP API Security Top 10 (2023): API2; OWASP Top 10:2025: A07 Authentication Failures
- OWASP WSTG: ATHN and SESS sections, especially WSTG-SESS-10, WSTG-ATHN-08, WSTG-ATHN-10, WSTG-ATHN-13; WSTG-ATHZ-05, WSTG-APIT-09
- OWASP ASVS 5.0: V6 Authentication, V7 Session Management, V9 Self-contained Tokens, V10 OAuth and OIDC
- NIST SP 800-63B

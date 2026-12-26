# Security Requirements

## Standard
OWASP ASVS v5.0.0 — Level 2 (cumulative L1 + L2)

## Why Level 2
This API handles credentials, PII (email, name) and user-uploaded files for authenticated users. L1 is insufficient for authentication, access control and file upload; L3 is overkill — no financial or health data and no admin or privileged surface: users can only view, upload or delete their own photo.

## Scope
Mapped to the Profile Photo Upload API (`docs/scope.md`), ASVS v5.0.0, L1 and L2 requirements only.

## V1 — Encoding and Sanitization

| ID | Requirement (short) | Level | How verified | What proves it |
|---|---|---|---|---|
| 1.1.1 | Input is decoded/unescaped into canonical form exactly once, before validation; never decoded again after | 2 | Code review | No manual `unquote`/URL-decode of user input; FastAPI parses the JSON body once; Starlette decodes path/query once before the handler |
| 1.1.2 | Output encoding/escaping as final step before the interpreter, or by the interpreter itself | 2 | Code review | Responses are `application/json` via FastAPI serializer; no HTML/template rendering endpoints |
| 1.2.1 | Output encoding matches the context (HTML elements/attributes/comments, CSS, HTTP header fields) | 1 | Code review | API returns JSON only; headers set by the framework; no HTML/XML output surface |
| 1.2.4 | DB queries use parameterized queries / ORM and are protected from SQL injection | 1 | Test + code review | SQLAlchemy ORM for users/tokens; SQLi payloads rejected at login/register/verify |
| 1.2.5 | Protect against OS command injection; OS calls use parameterized queries | 1 | Code review | No `subprocess`/shell calls; image processing stays in-process (Pillow) |
| 1.2.9 | Special characters in regular expressions are escaped to prevent metacharacter misinterpretation | 2 | Code review | Regex patterns are static/anchored (e.g. name `^[A-Za-z0-9]{1,12}$`); untrusted input is never interpolated into a regex |
| 1.3.3 | Data passed to a potentially dangerous context is sanitized: allowlisted characters and length limits | 2 | Test | Name regex `^[A-Za-z0-9]{1,12}$`; overlong and special-character inputs rejected at register |
| 1.3.4 | User-supplied SVG scriptable content is validated/sanitized (no scripts or foreignObject) | 2 | Test | SVG is not accepted at all — PNG/JPG only (magic-byte check); no scriptable SVG can enter |
| 1.3.11 | User input is sanitized before passing to mail systems to protect against SMTP/IMAP injection | 2 | Code review | Email validated; no raw user text in email headers; SendGrid API with JSON payload |
| 1.5.2 | Deserialization of untrusted data enforces safe input handling (allowlist of object types); insecure mechanisms not used | 2 | Code review | Pydantic models with typed fields and extra fields rejected; no pickle/eval |

### V1 — Not applicable

| IDs | Reason |
|---|---|
| 1.2.2, 1.2.3 | No user-supplied data in dynamically built URLs and no JS/HTML output; the JSON serializer performs encoding |
| 1.2.6, 1.2.7, 1.2.8 | No LDAP, XPath or LaTeX |
| 1.2.10, 1.3.12, 1.5.3 | L3 — outside our L2 level |
| 1.3.1, 1.3.2, 1.3.5, 1.3.7, 1.3.8, 1.3.9, 1.3.10 | No WYSIWYG editor, eval, scriptable templates, server-side templating, JNDI, memcache or format strings |
| 1.3.6 | No user-controlled outbound URLs (no SSRF surface) |
| 1.4.1–1.4.3 | Python managed runtime — no raw memory/pointer handling |
| 1.5.1 | No XML parsing, so no XXE surface |

## V4 — API and Web Service

| ID | Requirement (short) | Level | How verified | What proves it |
|---|---|---|---|---|
| 4.1.1 | Every HTTP response with a body has a `Content-Type` header matching the actual content, including charset (IANA media types) | 1 | Test + code review | JSON responses `application/json; charset=utf-8`; photo response exact `image/png` or `image/jpeg` from server-detected format (never client-supplied); 4xx/5xx bodies also `application/json`; test asserts `Content-Type` on every endpoint |
| 4.1.2 | Only user-facing browser endpoints auto-redirect HTTP→HTTPS; other services/endpoints do not implement transparent redirects | 2 | Config review + test | API-only, no browser-facing endpoints; TLS terminated at reverse proxy; plain HTTP request to API returns 400/403 or connection error — never 301/302/307/308 |
| 4.1.3 | HTTP headers set by an intermediary (e.g. `X-Forwarded-*`, `X-Real-IP`, `X-User-ID`) cannot be overridden by the end user | 2 | Code review + test | Identity taken only from JWT `sub`, never from headers; forwarded headers trusted only from configured proxy allowlist (uvicorn `--forwarded-allow-ips`); test: spoofed `X-User-ID` / `X-Forwarded-For` cannot bypass auth or per-IP rate limit |
| 4.2.1 | All components (LB, proxy, app server) determine HTTP message boundaries consistently per HTTP version to prevent request smuggling (HTTP/1.x: if `Transfer-Encoding` present, `Content-Length` is ignored) | 2 | Config review + test | Single HTTP parser stack (uvicorn h11) behind one reverse proxy; smuggling probes (`Transfer-Encoding: chunked` + `Content-Length`, TE.TE, CL.CL) rejected with 400 by proxy and app alike |

### V4 — Not applicable

| IDs | Reason |
|---|---|
| 4.1.4, 4.1.5 | L3 — outside our L2 level |
| 4.2.2, 4.2.3, 4.2.4, 4.2.5 | L3 — outside our L2 level |
| 4.3.1, 4.3.2 | No GraphQL — REST API only |
| 4.4.1, 4.4.2, 4.4.3, 4.4.4 | No WebSocket communication — request/response REST API only |

## V5 — File Handling

| ID | Requirement (short) | Level | How verified | What proves it |
|---|---|---|---|---|
| 5.1.1 | Documentation defines permitted file types, expected extensions and max size per upload feature, and how files are made safe for end users | 2 | Documentation review | `docs/scope.md` (PNG/JPG only, max size, EXIF stripped, owner-only serving) + this checklist |
| 5.2.1 | Accept only files of a size the application can process without performance loss or DoS | 1 | Test + code review | Request body limit (e.g. 2 MB); oversize upload returns 413 |
| 5.2.2 | Check file extension matches expected extension and contents correspond to the type (magic bytes, image re-writing, content validation) | 1 | Test + code review | Magic-byte check + Pillow verify/re-encode; test: `.jpg` named file with PDF content rejected |
| 5.3.1 | Uploaded files stored in a public folder are not executed as server-side code when accessed directly | 1 | Code review | Files stored in private object storage, not a web-served path; served only to owner via JWT with fixed `image/png` or `image/jpeg` content type |
| 5.3.2 | File paths are created from internally generated/trusted data, not user-submitted filenames (path traversal, LFI/RFI, SSRF) | 1 | Code review | Object key is a server-generated UUID; client filename is never stored or used in a path |
| 5.4.1 | Validate or ignore user-submitted filenames and specify a filename in the `Content-Disposition` response header | 2 | Test + code review | `GET /api/xe/me` sets a server-generated filename in `Content-Disposition`; user-supplied filenames ignored |
| 5.4.2 | Filenames served in headers or email attachments are encoded/sanitized (e.g. RFC 6266) to prevent injection | 2 | Code review | Header filename is server-generated ASCII (`photo.png` / `photo.jpg`); no user input in headers |
| 5.4.3 | Files from untrusted sources are scanned by antivirus scanners to prevent serving known malicious content | 2 | Test + code review | **Not yet implemented — tracked in Deviations** (planned: ClamAV scan before accept) |

### V5 — Not applicable

| IDs | Reason |
|---|---|
| 5.2.3 | No compressed/archive uploads — PNG/JPG only |
| 5.2.4, 5.2.5, 5.2.6, 5.3.3 | L3 — outside our L2 level |

## V6 — Authentication

| ID | Requirement (short) | Level | How verified | What proves it |
|---|---|---|---|---|
| 6.1.1 | Documentation defines rate limiting, anti-automation and adaptive response against credential stuffing and brute force, and prevents malicious account lockout | 1 | Documentation review + test | Rate-limit rule in `docs/scope.md`; 6+ login attempts/min returns 429 |
| 6.1.2 | A list of context-specific words is documented to prevent their use in passwords | 2 | Documentation review | Context-word list (app name, domain terms) documented; enforced at register/newpasswd |
| 6.2.1 | Passwords are at least 8 characters (15 strongly recommended) | 1 | Test + code review | Pydantic `min_length=8` (target 15); 7-character password rejected |
| 6.2.4 | Passwords at registration/change are checked against at least the top 3000 common passwords matching policy | 1 | Test + code review | Top-3000 blocklist check; `password123` rejected |
| 6.2.5 | Passwords of any composition allowed — no composition rules (no mandatory upper/lower/number/symbol) | 1 | Code review | Only length check; no character-class rules in validation |
| 6.2.8 | Password verified exactly as received — no truncation or case transformation | 1 | Code review | Raw input hashed directly; no strip/lower/truncate before hashing |
| 6.2.9 | Passwords of at least 64 characters are permitted | 2 | Test | Max length ≥ 64 (e.g. 128); 64-character password accepted |
| 6.2.10 | Password stays valid until compromised or rotated; no periodic credential rotation required | 2 | Code review | No password-expiry field or forced rotation |
| 6.2.11 | Documented context-specific word list is used to prevent easy-to-guess passwords | 2 | Test | Context-word list checked at register/newpasswd |
| 6.2.12 | Passwords at registration/change are checked against a set of breached passwords | 2 | Test + code review | Breached-password check (e.g. HIBP range API) at register/newpasswd |
| 6.3.1 | Controls against credential stuffing and password brute force implemented per documentation | 1 | Test | Per-IP + per-email rate limits; 429 on exceed; tests for login/register/forget/verify |
| 6.3.2 | Default user accounts (root, admin, sa) are not present or are disabled | 1 | Code review | No seeded/default accounts in DB migrations or fixtures |
| 6.4.1 | System-generated activation codes/magic links are securely random (CSPRNG), expire after a short time or after use, and cannot become the long-term password | 1 | Test + code review | `secrets.token_urlsafe(32)`; 600 s expiry; single-use; reissue invalidates old token |
| 6.4.2 | No password hints or knowledge-based authentication (secret questions) | 1 | Code review | Feature not implemented |
| 6.4.3 | Secure forgot-password reset process that does not bypass enabled MFA | 2 | Test | `/api/xe/forget` → magic link → `/api/xe/newpasswd`; single-use 600 s token; old token invalidated |

### V6 — Not applicable

| IDs | Reason |
|---|---|
| 6.1.3 | Single authentication pathway (password login) — nothing else to document |
| 6.2.6, 6.2.7 | Browser form/UI requirements (password masking, paste allowed) — API only, no frontend |
| 6.3.4 | Single authentication pathway — no alternate paths exist |
| 6.4.4 | No MFA factor to lose |
| 6.4.5, 6.4.6 | L3 — outside our L2 level |
| 6.5.x | No MFA — no lookup secrets, TOTP or OOB codes |
| 6.6.1, 6.6.2, 6.6.3, 6.6.4 | No OOB authentication factor; email magic link is used for verification/reset, not as a login factor |
| 6.7.1, 6.7.2 | L3 — outside our L2 level |
| 6.8.1, 6.8.2, 6.8.3 | No external identity provider or federation (JWT is our own session token — see V9) |

## V7 — Session Management

| ID | Requirement (short) | Level | How verified | What proves it |
|---|---|---|---|---|
| 7.1.1 | Session inactivity timeout and absolute maximum session lifetime are documented and justified | 2 | Documentation review | `docs/scope.md` Rules — session lifetime rule (inactivity 30 min, absolute max 30 min) |
| 7.1.2 | Documentation defines max concurrent sessions per account and behaviour when the limit is reached | 2 | Documentation review | `docs/scope.md` Rules — one active session per account; new login invalidates old JWT (401) |
| 7.2.1 | All session token verification is performed by a trusted backend service | 1 | Code review | FastAPI dependency verifies JWT signature and expiry server-side on every protected route; client-side claims never trusted |
| 7.2.2 | Session tokens are dynamically generated (self-contained or reference), not static API secrets/keys | 1 | Code review | JWT issued per login, signed with server secret; no static API keys |
| 7.2.3 | Reference tokens are unique, generated with CSPRNG, at least 128 bits of entropy | 1 | Code review + test | Magic-link/reset tokens from `secrets.token_urlsafe(32)` (256 bits), stored hashed |
| 7.2.4 | New session token generated on authentication; the current session token is terminated | 1 | Test | Login issues new JWT; single-session rule invalidates previous JWT → 401 |
| 7.3.1 | Inactivity timeout enforces re-authentication per documented security decisions | 2 | Test | Documented inactivity timeout = 30 min; expired JWT → 401 |
| 7.3.2 | Absolute maximum session lifetime enforces re-authentication per documented security decisions | 2 | Test | `exp = iat + 30 min`; token after 30 min → 401 |
| 7.4.1 | On termination (logout/expiry) any further use of the session is disallowed; self-contained tokens use a revocation list / per-user cutoff | 1 | Test + code review | `token_version` bump on logout; old JWT → 401 |
| 7.4.3 | Option to terminate all other active sessions after password change or reset | 2 | Test | Password reset/change bumps `token_version`; existing JWT → 401 |

### V7 — Not applicable

| IDs | Reason |
|---|---|
| 7.1.3 | No federated identity/SSO — single local identity system |
| 7.4.2 | No account disable/delete feature in scope |
| 7.4.4 | No authenticated UI pages; API provides `POST /api/xe/me/logout` |
| 7.4.5 | No admin role or admin interface in scope |
| 7.5.1 | No endpoints to modify email/phone/MFA/recovery attributes |
| 7.5.2 | Single concurrent session — logout terminates the only session |
| 7.5.3 | L3 — outside our L2 level |
| 7.6.1, 7.6.2 | No federation / IdP |

## V8 — Authorization

| ID | Requirement (short) | Level | How verified | What proves it |
|---|---|---|---|---|
| 8.1.1 | Authorization documentation defines rules for function-level and data-specific access based on permissions and resource attributes | 1 | Documentation review | `docs/scope.md` Actors + Rules — ownership rule, identity from JWT only, no cross-user access |
| 8.1.2 | Authorization documentation defines field-level access rules (read/write) based on permissions and resource attributes | 2 | Documentation review | `docs/scope.md` Data section + response models — only own photo fields returned; no `user_id`/hash exposed |
| 8.2.1 | Function-level access restricted to consumers with explicit permissions | 1 | Test | No JWT → 401 on `/api/xe/me`, `/api/xe/me/photo`, `/api/xe/me/logout`; anonymous limited to register/login/verify/forget |
| 8.2.2 | Data-specific access restricted to consumers with explicit permission to specific data items (IDOR/BOLA) | 1 | Test | No IDs in URLs; user identity from JWT `sub`; user A cannot read/modify user B's photo |
| 8.2.3 | Field-level access restricted to consumers with explicit permission to specific fields (BOPLA) | 2 | Test + code review | Response models expose only allowed fields (content_type, file_size, photo); password_hash, token hashes never serialized |
| 8.3.1 | Authorization rules enforced at a trusted service layer, not client-side controls | 1 | Code review | Ownership check in FastAPI server dependency; DB query always filtered by `user_id` from JWT |

### V8 — Not applicable

| IDs | Reason |
|---|---|
| 8.1.3, 8.1.4 | L3 — outside our L2 level |
| 8.2.4 | L3 — outside our L2 level |
| 8.3.2, 8.3.3 | L3 — outside our L2 level |
| 8.4.1 | Single-tenant application — no multi-tenant cross-tenant access |
| 8.4.2 | L3 — outside our L2 level |

## V9 — Self-contained Tokens

| ID | Requirement (short) | Level | How verified | What proves it |
|---|---|---|---|---|
| 9.1.1 | Self-contained tokens validated using their digital signature or MAC before the contents are accepted | 1 | Code review + test | PyJWT `decode` verifies signature with server key; tampered token → 401 |
| 9.1.2 | Only algorithms on an allowlist can create and verify tokens; the `none` algorithm is not allowed | 1 | Code review + test | `algorithms=["HS256"]` allowlist; token with `alg=none` rejected |
| 9.1.3 | Key material for token validation comes from trusted preconfigured sources; `jku`/`x5u`/`jwk` headers validated against an allowlist | 1 | Code review + test | Server-side key only; token with `jku`/`jwk` header pointing elsewhere rejected |
| 9.2.1 | Token accepted only within its validity time span (`nbf`/`exp` verified) | 1 | Test | `exp` verified; expired token → 401 |
| 9.2.2 | Receiving service validates token is the correct type and intended for the purpose | 2 | Code review | Access token claim (`type=access`, `purpose=session`); magic-link token never accepted as JWT |
| 9.2.3 | Service accepts only tokens intended for use with that service (audience validated) | 2 | Code review + test | `aud` claim checked against configured audience; wrong `aud` → 401 |

### V9 — Not applicable

| IDs | Reason |
|---|---|
| 9.2.4 | Single issuer with single audience — no shared private key across audiences |

## Deviations

| ID | Requirement | Status | Rationale | Compensating controls | Owner | Review / expiry |
|---|---|---|---|---|---|---|
| 5.4.3 | AV scan of uploaded files | Not implemented | Capstone scope — single image upload, PNG/JPG only | Magic-byte check + Pillow re-encode, EXIF stripped, private storage, owner-only serving | noobAnsh77 | 2027-06-30 |
| 6.2.2, 6.2.3 | Users can change password; change requires current + new password | Not implemented | Current scope has magic-link reset only (6.4.3) | Reset requires email ownership + single-use 600 s token; rate limited | noobAnsh77 | 2027-06-30 |
| 6.3.3 | MFA (or combination of single-factor mechanisms) required at L2 | Accepted deviation | Single-factor password login by design for capstone | Rate limiting, lockout, 30-minute JWT, no refresh, email verification, breached-password check | noobAnsh77 | 2027-06-30 |
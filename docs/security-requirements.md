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

## Deviations

| ID | Requirement | Status | Rationale | Compensating controls | Owner | Review / expiry |
|---|---|---|---|---|---|---|
| 5.4.3 | AV scan of uploaded files | Not implemented | Capstone scope — single image upload, PNG/JPG only | Magic-byte check + Pillow re-encode, EXIF stripped, private storage, owner-only serving | noobAnsh77 | 2027-06-30 |
| 6.2.2, 6.2.3 | Users can change password; change requires current + new password | Not implemented | Current scope has magic-link reset only (6.4.3) | Reset requires email ownership + single-use 600 s token; rate limited | noobAnsh77 | 2027-06-30 |
| 6.3.3 | MFA (or combination of single-factor mechanisms) required at L2 | Accepted deviation | Single-factor password login by design for capstone | Rate limiting, lockout, 30-minute JWT, no refresh, email verification, breached-password check | noobAnsh77 | 2027-06-30 |
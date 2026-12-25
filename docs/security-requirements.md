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
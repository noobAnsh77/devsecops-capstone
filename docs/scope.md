# Capstone Scope

## What it does
An API that allows users to register with email verification, log in, and upload, view, or delete their own profile photos through dedicated API endpoints.

## Actors
- **Anonymous visitor** — can call register, login, verify-email, forgot-password only. No access to any user data.
- **Registered, unverified user** — account exists but cannot log in until email is verified.
- **Verified user** — can log in and can upload, view and delete **their own** profile photo only.
- Ownership rule: identity is taken from the JWT only; no user can read or modify another user's data.

## Endpoints

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | /health | None | Liveness check |
| POST | /api/xe/register | None | Register with name, email, password |
| GET | /api/xe/verify/me | Magic-link token | Verify email via single-use magic link |
| POST | /api/xe/login | None | Authenticate and issue JWT |
| POST | /api/xe/forget | None | Send password-reset magic link |
| POST | /api/xe/newpasswd | Magic-link token | Set new password from reset link |
| POST | /api/xe/me/logout | JWT | Invalidate current JWT |
| GET | /api/xe/me | JWT | View own profile photo |
| POST | /api/xe/me/photo | JWT | Upload own profile photo |
| DELETE | /api/xe/me/photo | JWT | Delete own profile photo |

## Rules
- Registration must accept name, email, and password.
- Name must be alphanumeric, with a maximum of 12 characters. Spaces and special characters are not allowed.
- Email verification and password reset must use single-use magic links that expire after 600 seconds. Generating a new link must invalidate the previous link.
- Magic links must open in the browser for email verification or password reset.
- Email verification must be completed before login.
- All email-related functionalities must be handled through SendGrid.
- All endpoints must use HTTPS only.
- Each endpoint must support only its designated HTTP method. Other methods must return 405 Method Not Allowed.
- JWT validity must be limited to 30 minutes, with no refresh token functionality.
- Users must be automatically logged out after 30 minutes, and manual logout must immediately invalidate the JWT.
- Only authenticated users can view, upload, or delete their own profile photos.
- Only one profile photo per user is allowed. Users must delete their existing photo before uploading a new one.
- Multiple photo uploads must not be supported.
- The /api/xe/me endpoint must retrieve the user's own profile photo based on the identity extracted from the validated JWT.
- Ownership validation must be performed server-side for all profile photo operations.
- Users must not be able to access or perform any CRUD operations on another user's data.
- Rate limits: login, register, forget, and verify must be limited per IP and per email (e.g. 5–10 requests/min). Token attempts must be capped per IP/email. JWT-protected endpoints must also be rate-limited per authenticated user.
- Only one active session per account: a new login invalidates any previously issued JWT; the old token returns 401.
- Session lifetime: inactivity timeout is 30 minutes and absolute maximum session lifetime is 30 minutes; JWTs expire 30 minutes after issue and are never refreshed.
- Password reset or password change invalidates all existing sessions (token version increment). Logout immediately revokes the current JWT.


## Data
user_id, name, email, password_hash, photo file, object key (server-generated UUID — client filename never stored), content_type, file_size, created_at/updated_at, account_status, verified_at, verification/reset token hash + expiry, JWT.

## Data classification & compliance
- Personal: email, name, photo
- Credential/Restricted: password_hash, token hash, JWT
- Internal: user_id, object_key, content_type, file_size, timestamps, account_status, verified_at
- EXIF stripped from uploaded images; password hash never returned or logged; PCI not applicable.
- Compliance: DPDP Act 2023 (India) / GDPR → delete on request (photo via DELETE /api/xe/me/photo), retention period, encryption at rest + in transit, data minimisation.

## Stack & deployment
- API: FastAPI (Python 3.12)
- DB: PostgreSQL — single database; users table holds email + password hash
- Image storage: private object storage; served only to owner
- Email: SendGrid (dev: Mailpit)
- Auth: JWT — 30 min expiry, no refresh token
- Deployment: Docker → kind → Terraform/AWS
- CI: GitHub Actions

## Out of scope
no social login, no video, no multiple photos/albums, no SVG (PNG/JPG only), no public profile pages, no admin panel, no mobile app.
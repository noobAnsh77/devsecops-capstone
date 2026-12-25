# Capstone Scope


## What it does
An API that allows users to register with email verification, log in, and upload, view, or delete their own profile photos through dedicated API endpoints."
## Actors
- **Anonymous visitor** — can call register, login, verify-email, forgot-password only. No access to any user data.
- **Registered, unverified user** — account exists but cannot log in until email is verified.
- **Verified user** — can log in and can upload, view and delete **their own** profile photo only.
- Ownership rule: identity is taken from the JWT only; no user can read or modify another user's data.

## Endpoints
for registration = /api/xe/register post method here name , email , password thing will be taken in name only alpha numeric allow no extra space or extra character and not more than 12 
for verify email = /api/xe/verify/me get method here in emaail magic link will come need to open in browser if new come old expier otherwise expire in 600 sec anyways 
for login = /api/xe/login post method
for forget password = /api/xe/forget post method ,  when forget hit from application before login  
for chnage password = /api/xe/newpasswd post method , user will get email and got magic link open got screen to set new pass 
for view  = /api/xe/me get method
for upload = /api/xe/me/photo post method
for logout = /api/xe/me/logout post 
for delete = /api/xe/me/delete in delete method only 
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
## Data
user_id, name, email, password_hash, photo file, object key (server-generated UUID — client filename never stored), content_type, file_size, created_at/updated_at, account_status, verified_at, verification/reset token hash + expiry, JWT.
## Data classification & compliance
email its personal email only and its required to indentify the user and later torubleshot or resolving customer issue , hash password of customer but there is no api which return the hash passeord or anything , file name , image  this both are getting saved but its will not contain the exif too we will strip it  but there is no optonn to get other data and no payment related daata is there 
Compliance: DPDP Act 2023 (India) / GDPR → delete on request (we have delete apis/api/xe/me/delete  ), retention period, encryption at rest + in transit, data minimisation.
## Stack & deployment
API: FastAPI (Python 3.12)
DB: PostgreSQL — single database; users table holds email + password hash
Image storage: private object storage; served only to owner
Email: SendGrid (dev: Mailpit)
Auth: JWT — 30 min expiry, no refresh token
Deployment: Docker → kind → Terraform/AWS
CI: GitHub Actions
## Rules
All endpoint must be implemented the rate limit on the session like if a apis is handled on jwt so on jwt rate limit be there like session wise 
magic link will be 1 time use 

## Out of scope
no social login, no video, no multiple photos/albums, no SVG (PNG/JPG only), no public profile pages, no admin panel, no mobile app.
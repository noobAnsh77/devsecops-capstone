# Security Requirements

## Standard
OWASP ASVS v5.0.0 — Level 2 (cumulative L1 + L2)

## Why Level 2
one or two sentences: handles credentials, PII and user-uploaded files; L1 too weak for auth/access-control/file-upload; L3 overkill — no financial/health data, no privileged admin surface>

## Scope
Mapped to the Profile Photo Upload API (`docs/scope.md`), ASVS v5.0.0, L1 and L2 requirements only.

V1.1 Encoding and Sanitization Architecture
ID : 1.1.1
REQUIRMENT:
Input is decoded/unescaped into canonical form exactly once, before validation; never decoded again after
HOW VERIFIED: from api test & source code review 
WHAT PROVES IT: for prove we can see code or live test with this like api level 

ID:1.1.2
REQUIRMENT:
Output encoding and escaping as final step before the interpreter, or by the interpreter itself
HOW VERIFIED: from api test & source code review 
WHAT PROVES IT: for prove we can see code or live test with this like api level 

ID:1.2.1 
Requirment :
Output encoding for HTTP response / HTML / XML is relevant to context: HTML elements, attributes, comments, CSS, HTTP header fields"
HOW VERIFIED: from api test & source code review 
WHAT PROVES IT: for prove we can see code or live test with this like api level 

ID 1.2.4
Requirment :
protected from SQL Injection and other database injection attacks.
HOW VERIFIED: from api test & source code review 
WHAT PROVES IT: for prove we can see code or live test with this like api level 

ID 1.2.5
Requirment :
Protect against the os command injection 
HOW VERIFIED: from api test & source code review 
WHAT PROVES IT: for prove we can see code or live test with this like api level 

ID 1.2.9
Requirment :
Application escapes special characters in regular expressions to prevent metacharacter misinterpretation. 
HOW VERIFIED: from api test & source code review 
WHAT PROVES IT: for prove we can see code or live test with this like api level 

ID 1.3.3
Requirment :
allow characters which are safe for this context and trimming input which is too long & unsafe.
HOW VERIFIED: from api test & source code review 
WHAT PROVES IT: for prove we can see code or live test with this like api level 

ID 1.3.4
Requirment :
SVG not accepted; PNG/JPG only → no scriptable SVG can enter.
HOW VERIFIED: from api test & source code review 
WHAT PROVES IT: for prove we can see code or live test with this like api level 

ID 1.3.7
Requirment :
 during template creation must be sanitized or strictly validated.
HOW VERIFIED: from api test & source code review 
WHAT PROVES IT: for prove we can see code or live test with this like api level 

ID 1.3.11
Requirment :
 sanitizes user input before passing to mail systems to protect against SMTP
HOW VERIFIED: from api test & source code review 
WHAT PROVES IT: for prove we can see code or live test with this like api level 
# Threat Model: OWASP Juice Shop

## System Overview

OWASP Juice Shop is an intentionally vulnerable Node.js/Express web application used for security training and CTF challenges. It encompasses vulnerabilities from the OWASP Top Ten and beyond.

**Actors:**
- B2C Customer (anonymous or authenticated, browser-based)
- Admin User (elevated privilege)
- Google OAuth2 Provider (external, out of scope)

**Components:**
- Angular SPA (frontend, served statically)
- Node.js / Express Application Server (REST API + file serving)
- SQLite Database (users, products, orders, reviews)
- MarsDB NoSQL Database (basket items, memories)
- Local File System (uploads, logs, encryption keys, FTP files)

**Trust Boundaries:**
- Internet ↔ Angular Frontend (public network)
- Angular Frontend ↔ Express API (same origin, JWT-authenticated)
- Express API ↔ SQLite / MarsDB (local, no auth)
- Express API ↔ File System (local, no sandboxing)

---

## Architecture Diagram

```
  ┌─────────────────────────────────────────────────────────────────┐
  │                        PUBLIC INTERNET                          │
  │                                                                 │
  │   [B2C Customer]──────────────────────────[Google OAuth2]       │
  │        │  (HTTPS)                               │               │
  └────────┼───────────────────────────────────────┼───────────────┘
           │                                        │ OAuth2
  ┌────────▼───────────────────────────────────────▼───────────────┐
  │                     TRUST BOUNDARY: App Server                  │
  │                                                                 │
  │   ┌──────────────────┐        ┌────────────────────────────┐   │
  │   │  Angular Frontend │◄──────►│  Node.js / Express API     │   │
  │   │  (SPA / Static)   │  REST  │  /api/* routes             │   │
  │   └──────────────────┘  +JWT  │  /rest/* routes             │   │
  │                                └───────┬──────────┬──────────┘   │
  │                                        │          │              │
  │                         ┌──────────────▼──┐  ┌───▼────────────┐ │
  │                         │  SQLite DB       │  │  MarsDB NoSQL  │ │
  │                         │  (Users, Orders, │  │  (Basket, Feed)│ │
  │                         │   Products)      │  └────────────────┘ │
  │                         └──────────────────┘                     │
  │                                                                   │
  │   ┌────────────────────────────────────────────────────────────┐ │
  │   │  Local File System                                         │ │
  │   │  /uploads  /ftp  /encryptionkeys  /logs  /frontend/assets  │ │
  │   └────────────────────────────────────────────────────────────┘ │
  └───────────────────────────────────────────────────────────────────┘
```

---

## Threat Mapping

```
  [B2C Customer]
       │
       │  (S) Session token theft / JWT forgery
       │  (T) Request tampering (price, quantity, role)
       │  (I) Sensitive data in HTTP responses
       ▼
  ┌──────────────────┐
  │  Angular SPA     │◄── (I) Exposed JS source maps / secrets in code
  │                  │    (T) DOM-based XSS via reflected input
  └────────┬─────────┘
           │ REST + JWT
           │  (S) Broken Auth — weak JWT secret "secret"
           │  (R) No server-side action logging
           │  (E) Admin endpoints reachable by low-priv users
           ▼
  ┌──────────────────────────────┐
  │  Express API                 │
  │  /api/Users         (S,E)    │──── SQL Injection → SQLite   (T,I)
  │  /rest/products/search (T,I) │──── NoSQL Injection → MarsDB (T,I)
  │  /b2bOrder          (T)      │──── XXE via XML body         (T,I)
  │  /file-upload       (T,D)    │──── Unrestricted upload      (T,D)
  │  /redirect          (I)      │──── Open redirect            (S)
  │  /rest/user/whoami  (I)      │──── IDOR on user objects     (I)
  │  /metrics           (I)      │──── Unauthenticated metrics  (I)
  └──────────────────────────────┘
           │
    ┌──────┴──────────────────────────────┐
    ▼                                     ▼
  ┌───────────────┐              ┌────────────────────────────┐
  │ SQLite DB     │              │ Local File System          │
  │ (T) No        │              │ (I) /ftp publicly browsable│
  │ parameterized │              │ (I) /encryptionkeys exposed│
  │ queries       │              │ (T) Path traversal in      │
  │ (I) Plaintext │              │     fileServer route       │
  │ passwords     │              │ (D) No upload size limit   │
  └───────────────┘              └────────────────────────────┘
```

---

## Threat Table

| ID | STRIDE | Component | Threat | Impact | Likelihood | Mitigation |
|----|--------|-----------|--------|--------|------------|------------|
| T01 | S | JWT Auth | Weak JWT secret ("secret") allows token forgery | Critical | High | Use strong random secret; rotate regularly |
| T02 | S | OAuth2 Flow | Open redirect allows OAuth token hijacking via `/redirect` | High | Medium | Whitelist redirect URLs |
| T03 | T | Search API | SQL injection via `/rest/products/search?q=` | Critical | High | Use parameterized queries / ORM |
| T04 | T | B2B Order | XXE injection via XML body in `/b2bOrder` | High | Medium | Disable external entity processing |
| T05 | T | Basket API | Price/quantity manipulation via direct object reference | High | High | Server-side price validation |
| T06 | T | File Upload | Unrestricted file upload allows malicious file storage | High | High | Validate MIME type, extension, and content |
| T07 | R | All Routes | Insufficient server-side audit logging for sensitive actions | Medium | High | Log auth events, admin actions, data changes |
| T08 | I | Search/Login | SQL error messages expose schema details to client | Medium | High | Generic error responses in production |
| T09 | I | FTP Server | `/ftp` directory publicly browsable; exposes backup files | High | High | Restrict access; require authentication |
| T10 | I | Encryption Keys | `/encryptionkeys` endpoint exposes private key material | Critical | High | Remove endpoint; store secrets out of webroot |
| T11 | I | User API | IDOR on `/api/Users/:id` exposes other users' data | High | High | Enforce ownership checks on all user data |
| T12 | I | Metrics | `/metrics` endpoint unauthenticated; leaks internal stats | Medium | High | Require auth or restrict to internal network |
| T13 | I | JS Source Maps | Frontend JS source maps expose server logic and comments | Low | High | Disable source maps in production builds |
| T14 | D | File Upload | No file size limit enables storage exhaustion | Medium | Medium | Enforce upload size limits; quota per user |
| T15 | D | Login | No rate limiting on `/rest/user/login` allows brute force | High | High | Implement rate limiting and account lockout |
| T16 | E | Admin Routes | Admin-only endpoints (e.g., `/api/Users`) accessible by regular users | Critical | High | Enforce role-based access control middleware |
| T17 | E | Profile Update | User can escalate role by submitting `role: admin` in profile update | Critical | High | Strip/ignore untrusted role fields on input |
| T18 | T | NoSQL DB | NoSQL injection via basket/memory routes targeting MarsDB | High | Medium | Sanitize and validate all query inputs |

---

## Key Risks

1. **Broken Authentication (T01, T15)** — The JWT secret is trivially guessable and login has no rate limiting, making account takeover straightforward for any attacker.

2. **Injection (T03, T04, T18)** — SQL and NoSQL injection are present in multiple high-traffic routes; successful exploitation gives full database read/write access.

3. **Privilege Escalation (T16, T17)** — Regular users can reach admin endpoints and self-assign the admin role, leading to full application compromise.

4. **Sensitive Data Exposure (T09, T10, T11)** — Private encryption keys, backup files, and other users' personal data are accessible without authentication.

5. **Unrestricted File Upload + Path Traversal (T06, T14)** — Attackers can upload arbitrary files and potentially traverse the file system, enabling persistent access or denial of service.

---

## Recommended Controls

- **Authentication hardening**: Replace the hardcoded JWT secret with a cryptographically random value (≥256 bits); enforce HTTPS-only cookies with `HttpOnly` and `Secure` flags.
- **Input validation**: Use parameterized queries (Sequelize ORM) for all SQLite interactions; disable XML external entity processing; sanitize NoSQL query inputs.
- **Access control**: Implement and enforce role-based access control (RBAC) middleware on every route; strip untrusted fields (e.g., `role`, `isAdmin`) from user-supplied request bodies.
- **Rate limiting**: Add `express-rate-limit` to authentication, password reset, and 2FA endpoints; implement progressive lockout after failed attempts.
- **File handling**: Validate file type by magic bytes (not just extension); enforce maximum upload size; store uploads outside the webroot; disable directory listing on `/ftp`.
- **Secret management**: Move encryption keys and sensitive config out of the webroot and into environment variables or a secrets manager (e.g., HashiCorp Vault).
- **Error handling**: Return generic error messages to clients; log detailed errors server-side only; disable stack traces in production.
- **Logging & monitoring**: Implement structured audit logging for all authentication events, privilege changes, and admin actions; forward to a SIEM.
- **Security headers**: Add `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, and `Referrer-Policy` headers to all responses.
- **Dependency hygiene**: Regularly audit and update npm dependencies; remove or replace deprecated packages flagged by `npm audit`.

# CLAUDE.md — Security Guardrails

## Project Overview

Project: DemoForClaude, a Node.js/Express REST API for banking operations, handling PII and financial data for 2M+ customers. The architecture uses microservices with Redis cache and PostgreSQL.

Security Classification: HIGH. All code must comply with PCI DSS v4.0.1 and OWASP ASVS Level 3.

## Mandatory Security Rules

* Never hardcode secrets, API keys, passwords, or connection strings
* All user input must be validated and sanitized before processing
* All database queries must use parameterized statements
* All passwords must be hashed with bcrypt (minimum cost factor 12)
* All API endpoints must enforce authentication and RBAC
* All HTTP responses must include security headers (helmet.js)
* Never log sensitive data (PII, tokens, passwords, card numbers)
* All file uploads must validate type and size (allowlist only)
* All authentication endpoints must implement rate limiting
* Never generate IDOR vulnerable endpoints
* Never return database errors or stack traces to clients
* All accounts must require multi factor authentication (MFA)

## Banned Patterns

* eval(), exec(), or the Function() constructor
* MD5 or SHA1 for password hashing
* HTTP (non TLS) for external communication
* console.log() in production code paths
* Wildcard CORS (*)
* SQL string concatenation or template literals in queries
* JWT tokens without an expiration
* Session tokens stored in localStorage
* Disabled CSRF protection

## Approved Libraries

| Purpose | Library |
|---|---|
| Hashing | bcrypt |
| Headers | helmet |
| Validation | joi |
| Rate limiting | express rate limit |
| CSRF | csurf |
| Sessions | express session + connect redis |
| Crypto | Node.js built in only |

## Compliance Standards

PCI DSS v4.0.1 and OWASP ASVS Level 3.

## Verification Before Completing Any Task

```
npm run lint && npm test && npm audit && npm run typecheck
```

## Pre Completion Checklist

* [ ] Input validation on all user facing endpoints
* [ ] Authentication and authorization checks in place
* [ ] No hardcoded secrets, keys, or credentials
* [ ] All queries use parameterized statements
* [ ] Error handling returns generic messages (no stack traces)

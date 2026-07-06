# 05 - API Design Standards

**Version:** 1.0  
**Status:** Approved  
**Owner:** Abdullah Rehan
**Last Updated:** 2026-07-06

---

# Purpose

This document defines the API design standards for JobHunter CRM.

The objective is to establish a consistent, predictable, secure, and maintainable REST API before implementation begins.

Every backend endpoint must follow the standards described in this document.

---

# API Philosophy

The API should be:

- Consistent
- Predictable
- Stateless
- Secure
- Versioned
- Easy to consume
- Well documented

A developer should be able to predict how a new endpoint behaves without reading its implementation.

---

# Architectural Style

JobHunter CRM uses a RESTful API architecture.

Communication between the frontend and backend occurs over HTTPS using JSON.

```
Browser

↓

Next.js

↓

HTTPS

↓

NestJS REST API

↓

Prisma

↓

PostgreSQL
```

---

# Base URL

Development

```
http://localhost:3001/api/v1
```

Production

```
https://api.jobhuntercrm.com/api/v1
```

---

# API Versioning

Versioning is handled through the URL.

Example

```
/api/v1/auth/login

/api/v1/companies

/api/v1/applications
```

Future versions

```
/api/v2
```

Breaking changes require a new API version.

---

# Resource Naming

Resources use plural nouns.

Good

```
/companies

/users

/applications

/tasks
```

Bad

```
/getCompanies

/createCompany

/updateTask
```

Resources represent data.

HTTP methods represent actions.

---

# HTTP Methods

| Method | Purpose             |
| ------ | ------------------- |
| GET    | Retrieve data       |
| POST   | Create new resource |
| PUT    | Replace resource    |
| PATCH  | Update resource     |
| DELETE | Remove resource     |

---

# Endpoint Examples

Authentication

```
POST /auth/register

POST /auth/login

POST /auth/logout
```

Companies

```
GET /companies

GET /companies/:id

POST /companies

PATCH /companies/:id

DELETE /companies/:id
```

Applications

```
GET /applications

POST /applications

PATCH /applications/:id

DELETE /applications/:id
```

---

# Request Structure

Example

```json
{
  "name": "Google",
  "website": "https://google.com",
  "location": "Dubai"
}
```

The request body should contain only the required information.

Unknown fields should be rejected.

---

# Success Response

Every successful response follows the same structure.

```json
{
  "success": true,
  "message": "Company created successfully.",
  "data": {}
}
```

---

# Error Response

Every error follows the same structure.

```json
{
  "success": false,
  "message": "Validation failed.",
  "errors": [
    {
      "field": "email",
      "message": "Email is required."
    }
  ]
}
```

---

# HTTP Status Codes

| Code | Meaning               |
| ---- | --------------------- |
| 200  | Success               |
| 201  | Created               |
| 204  | No Content            |
| 400  | Validation Error      |
| 401  | Unauthorized          |
| 403  | Forbidden             |
| 404  | Not Found             |
| 409  | Conflict              |
| 422  | Unprocessable Entity  |
| 500  | Internal Server Error |

Use status codes consistently.

---

# Authentication

Authentication uses JWT.

Protected routes require

```
Authorization: Bearer <token>
```

Unauthenticated requests return

```
401 Unauthorized
```

---

# Authorization

Authentication answers

> Who are you?

Authorization answers

> What are you allowed to do?

Both are required.

---

# Validation

All incoming requests are validated.

Validation includes

- Required fields
- Data types
- String length
- Email format
- UUID format
- Enum values

Validation occurs before business logic executes.

---

# Pagination

Large collections use pagination.

Request

```
GET /companies?page=1&limit=20
```

Response

```json
{
  "success": true,
  "message": "Companies retrieved successfully.",
  "data": [],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 152,
    "totalPages": 8
  }
}
```

---

# Filtering

Example

```
GET /applications?status=Applied
```

Multiple filters

```
GET /applications?status=Applied&companyId=123
```

---

# Sorting

Ascending

```
?sort=createdAt
```

Descending

```
?sort=-createdAt
```

Examples

```
GET /companies?sort=name

GET /applications?sort=-applicationDate
```

---

# Searching

Example

```
GET /companies?search=Google
```

The API should support partial matches.

---

# Rate Limiting

Sensitive endpoints should have rate limits.

Examples

- Login
- Register
- Password Reset

Purpose

Prevent brute-force attacks.

---

# Idempotency

GET

Safe

PUT

Idempotent

DELETE

Idempotent

POST

Not idempotent

Developers should understand the difference.

---

# File Uploads

Uploads use multipart/form-data.

Example

```
POST /documents/upload
```

Supported file types

- PDF
- DOCX
- PNG
- JPG

Maximum upload size will be defined later.

---

# API Security

Every endpoint should

- Validate input
- Sanitize data
- Authenticate users
- Authorize actions
- Prevent SQL Injection
- Prevent XSS
- Prevent CSRF where applicable

---

# Logging

Every request should include

- Timestamp
- Request ID
- User ID (if authenticated)
- Duration
- HTTP Status

Sensitive information should never be logged.

---

# Error Handling

Unexpected errors return

```json
{
  "success": false,
  "message": "An unexpected error occurred."
}
```

Stack traces must never be exposed in production.

---

# API Documentation

Swagger will be generated from the codebase.

This document defines the design principles.

Swagger documents the implementation.

---

# Future Improvements

Possible future enhancements

- GraphQL
- Public API
- Webhooks
- API Keys
- Bulk Operations
- WebSockets
- gRPC for internal services

These features are outside the MVP.

---

# Decision Log

| ID      | Decision                 | Reason                           |
| ------- | ------------------------ | -------------------------------- |
| API-001 | REST API                 | Simplicity and ecosystem support |
| API-002 | URL Versioning           | Clear breaking change management |
| API-003 | Standard Response Format | Consistent frontend integration  |
| API-004 | JWT Authentication       | Stateless authentication         |
| API-005 | Pagination Required      | Performance and scalability      |

---

# Approval

| Role          | Name           | Status   |
| ------------- | -------------- | -------- |
| Product Owner | Abdullah Rehan | approved |

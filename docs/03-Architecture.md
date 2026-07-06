# 03 - Architecture

**Version:** 1.0  
**Status:** Approved  
**Owner:** Abdullah Rehan
**Last Updated:** 2026-07-06

---

# Purpose

This document defines the overall software architecture for JobHunter CRM.

It explains how the application is structured, how its components communicate, and the architectural principles that guide development.

The objective is to ensure that every future feature follows a consistent, scalable, and maintainable architecture.

---

# Architectural Goals

The architecture is designed around the following objectives.

- Scalability
- Maintainability
- Modularity
- Security
- Performance
- Testability
- Developer Experience

Every architectural decision should support one or more of these goals.

---

# High-Level Overview

JobHunter CRM follows a modern client-server architecture using a monorepo.

The project separates responsibilities into independent applications while sharing common packages.

```

                    +----------------------+
                    |      User Browser    |
                    +----------+-----------+
                               |
                               |
                        HTTPS / REST API
                               |
                               ▼
                    +----------------------+
                    |     Next.js Web App  |
                    +----------+-----------+
                               |
                               |
                         HTTP Requests
                               |
                               ▼
                    +----------------------+
                    |     NestJS API       |
                    +----------+-----------+
                               |
             +-----------------+----------------+
             |                                  |
             ▼                                  ▼
      Authentication                     Business Logic
             |                                  |
             +-----------------+----------------+
                               |
                               ▼
                        Prisma ORM
                               |
                               ▼
                        PostgreSQL
```

---

# Architectural Style

The application follows a layered architecture.

Presentation Layer

↓

Application Layer

↓

Domain Layer

↓

Data Access Layer

Each layer has a single responsibility.

Business logic should never exist inside controllers.

Database queries should never exist inside controllers.

UI components should never communicate directly with the database.

---

# Monorepo Architecture

The project uses Turborepo to organize multiple applications and shared packages.

```

jobhunter-crm/

apps/
├── api/
└── web/

packages/
├── ui/
├── types/
├── config/
├── utils/
└── constants/

prisma/

docs/

```

---

# Why Monorepo?

Advantages

- Shared TypeScript types
- Shared validation schemas
- Shared UI components
- Easier refactoring
- Unified tooling
- Single dependency management

Trade-offs

- Larger repository
- Build configuration complexity
- Requires disciplined organization

The advantages outweigh the disadvantages for this project.

---

# Technology Stack

Frontend

- Next.js
- React
- Tailwind CSS
- TanStack Query
- React Hook Form

Backend

- NestJS
- Prisma
- PostgreSQL
- JWT Authentication

Infrastructure

- Vercel
- Railway
- Neon PostgreSQL
- Upstash Redis

---

# Request Lifecycle

A typical request follows this flow.

```

Browser

↓

Next.js

↓

HTTP Request

↓

NestJS Controller

↓

Validation Pipe

↓

Service

↓

Prisma

↓

PostgreSQL

↓

Prisma

↓

Service

↓

Controller

↓

HTTP Response

↓

Next.js

↓

User

```

This separation ensures business logic remains independent from transport and persistence.

---

# Backend Architecture

Each feature module follows the same structure.

```

company/

controller.ts

service.ts

dto/

entities/

repository/

interfaces/

validators/

tests/

```

Responsibilities

Controller

- Accept requests
- Validate input
- Return responses

Service

- Business logic

Repository

- Database interaction

DTO

- Validation
- Request contracts

Entity

- Response models

---

# Frontend Architecture

The frontend follows feature-based organization.

```

dashboard/

companies/

contacts/

applications/

shared/

components/

hooks/

services/

```

Each feature owns its components.

Avoid large global folders whenever possible.

---

# Shared Packages

Shared code belongs inside packages.

Examples

packages/ui

Reusable components

packages/types

Shared interfaces

packages/utils

Utility functions

packages/config

ESLint

TypeScript

Prettier

packages/constants

Application constants

---

# Authentication Flow

Authentication follows JWT.

```

Login

↓

Validate Credentials

↓

Generate JWT

↓

Return Token

↓

Store Securely

↓

Authenticated Requests

↓

Authorization Guard

↓

Protected Route

```

Refresh tokens may be introduced in a future version.

---

# Error Handling

Every API should return a standardized response.

Success

```json
{
  "success": true,
  "message": "Operation completed successfully.",
  "data": {}
}
```

Failure

```json
{
  "success": false,
  "message": "Validation failed.",
  "errors": []
}
```

This keeps frontend integration predictable.

---

# Logging Strategy

The application should log important events.

Examples

- User Login
- Failed Login
- Application Created
- Company Updated
- File Uploaded
- Unexpected Exceptions

Logs should never expose sensitive information.

---

# Security Principles

- Validate all input
- Never trust client data
- Hash passwords
- Protect secrets
- Rate limiting
- Secure HTTP headers
- Authorization Guards

Security is considered during design, not after implementation.

---

# Performance Strategy

Performance goals include.

- Lazy loading
- Efficient database queries
- Pagination
- Caching
- Code splitting
- Optimized images

Performance should be measured rather than assumed.

---

# Scalability Strategy

The architecture should allow future expansion without major restructuring.

Future improvements may include.

- Background Jobs
- Event Queue
- WebSockets
- Microservices
- Multi-tenancy

These are intentionally excluded from the MVP.

---

# Engineering Principles

The architecture follows these principles.

- SOLID
- DRY
- KISS
- Separation of Concerns
- Composition over Inheritance
- Single Responsibility

---

# Non-Goals

The following are intentionally excluded.

- Microservices
- CQRS
- Event Sourcing
- GraphQL
- Kubernetes

These technologies increase complexity without providing immediate value for the MVP.

---

# Future Improvements

Potential architectural enhancements.

- Redis Cache
- Background Workers
- AI Service
- File Storage Service
- Audit Logs
- Real-time Notifications

---

# Decision Log

| ID      | Decision             | Reason                               |
| ------- | -------------------- | ------------------------------------ |
| ADR-001 | Monorepo             | Shared code and tooling              |
| ADR-002 | NestJS               | Structured backend architecture      |
| ADR-003 | Prisma               | Type-safe ORM                        |
| ADR-004 | PostgreSQL           | Mature relational database           |
| ADR-005 | Layered Architecture | Clear separation of responsibilities |

---

# Approval

| Role          | Name           | Status   |
| ------------- | -------------- | -------- |
| Product Owner | Abdullah Rehan | Approved |

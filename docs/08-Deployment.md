# 08 - Deployment

**Version:** 1.0  
**Status:** Approved  
**Owner:** Abdullah Rehan  
**Last Updated:** 2026-07-07

---

# Purpose

This document defines how JobHunter CRM is built, tested, deployed, monitored, and maintained across different environments.

The objective is to ensure deployments are automated, predictable, secure, and repeatable.

No production deployment should require manual code changes on a server.

---

# Deployment Philosophy

Deployment should be:

- Automated
- Predictable
- Repeatable
- Secure
- Observable
- Rollback Friendly

Every deployment should be reproducible from source control.

---

# Infrastructure Overview

The MVP infrastructure consists of the following services.

| Component             | Platform        |
| --------------------- | --------------- |
| Frontend              | Vercel          |
| Backend API           | Railway         |
| Database              | Neon PostgreSQL |
| ORM                   | Prisma          |
| Source Control        | GitHub          |
| CI/CD                 | GitHub Actions  |
| Cache (Future)        | Upstash Redis   |
| File Storage (Future) | Cloudflare R2   |

---

# High-Level Deployment Architecture

```

Developer

↓

GitHub Repository

↓

GitHub Actions

↓

Quality Checks

↓

Build

↓

Deploy

↓

Frontend (Vercel)

Backend (Railway)

↓

Neon PostgreSQL

```

---

# Environment Strategy

The application uses three environments.

## Development

Purpose

Local development.

Characteristics

- Local machine
- Local database
- Debug logging
- Hot Reload
- Fast iteration

---

## Staging

Purpose

Quality Assurance.

Characteristics

- Mirrors production
- Used for manual testing
- Shared among developers
- Feature validation

---

## Production

Purpose

Public release.

Characteristics

- Stable
- Optimized
- Monitored
- Secure

Only reviewed and approved code reaches production.

---

# Environment Variables

Sensitive information must never exist inside the repository.

Examples

```
DATABASE_URL

JWT_SECRET

NEXT_PUBLIC_API_URL

GOOGLE_CLIENT_ID

GOOGLE_CLIENT_SECRET

OPENAI_API_KEY
```

Environment variables are managed by the hosting provider.

---

# Build Process

Frontend

```
Install Dependencies

↓

Lint

↓

Type Check

↓

Build

↓

Deploy
```

Backend

```
Install Dependencies

↓

Generate Prisma Client

↓

Run Tests

↓

Build

↓

Deploy
```

---

# Continuous Integration (CI)

Every Pull Request automatically performs:

- Install dependencies
- ESLint
- TypeScript validation
- Unit tests
- Build verification

If any step fails, merging should be blocked.

---

# Continuous Deployment (CD)

After merging into the `main` branch:

- Frontend deploys to Vercel.
- Backend deploys to Railway.
- Database migrations execute (when required).
- Health checks run.
- Deployment status is reported.

---

# Database Migration Workflow

Every schema change follows this process.

```
Update Prisma Schema

↓

Generate Migration

↓

Review Migration

↓

Commit

↓

Deploy

↓

Run Migration

↓

Verify
```

Direct changes to the production database are prohibited.

---

# Health Checks

After every deployment verify:

- Frontend loads successfully.
- API responds with HTTP 200.
- Database connection is healthy.
- Authentication works.
- Critical endpoints respond within acceptable time.

Deployment is considered successful only after these checks pass.

---

# Rollback Strategy

If a deployment introduces a critical issue:

1. Identify the failed release.
2. Revert the offending commit.
3. Redeploy the previous stable version.
4. Verify system health.
5. Investigate root cause.
6. Create a corrective Pull Request.

Rollback procedures should be documented and practiced.

---

# Logging

Applications should log:

- Startup events
- Deployment version
- API errors
- Database errors
- Authentication failures
- Unexpected exceptions

Logs must never contain:

- Passwords
- JWT tokens
- API keys
- Personal information

---

# Monitoring

The following metrics should eventually be monitored.

Application

- Uptime
- Response Time
- Error Rate

Infrastructure

- CPU
- Memory
- Disk
- Database Connections

Business

- User Signups
- Job Applications Created
- Active Users

---

# Backup Strategy

Production databases require:

- Daily backups
- Point-in-Time Recovery
- Backup verification
- Disaster recovery plan

Backups should be tested regularly.

---

# Security During Deployment

The deployment pipeline should enforce:

- HTTPS
- Secure headers
- Secret management
- Dependency scanning
- Branch protection
- Signed releases (future)

Secrets must never be committed to Git.

---

# Release Strategy

Versioning follows Semantic Versioning.

Examples

```
v0.1.0

v0.2.0

v1.0.0
```

Patch

```
0.0.X
```

Minor

```
0.X.0
```

Major

```
X.0.0
```

---

# Deployment Checklist

Before every production release:

- All tests passing
- Build successful
- Documentation updated
- No TypeScript errors
- No ESLint errors
- Database migrations reviewed
- Environment variables verified
- Release notes prepared

---

# Disaster Recovery

If production becomes unavailable:

1. Detect outage.
2. Notify stakeholders.
3. Restore latest healthy deployment.
4. Restore database if necessary.
5. Verify application health.
6. Perform root cause analysis.
7. Document lessons learned.

---

# Future Improvements

Possible future enhancements.

- Docker
- Kubernetes
- Blue-Green Deployment
- Canary Releases
- Multi-region Deployment
- CDN
- Auto Scaling

These are intentionally excluded from the MVP.

---

# Decision Log

| ID      | Decision            | Reason                                        |
| ------- | ------------------- | --------------------------------------------- |
| DEP-001 | Vercel              | Excellent support for Next.js                 |
| DEP-002 | Railway             | Simple and reliable NestJS hosting            |
| DEP-003 | Neon PostgreSQL     | Serverless PostgreSQL with generous free tier |
| DEP-004 | GitHub Actions      | Native CI/CD integration                      |
| DEP-005 | Semantic Versioning | Predictable releases                          |

---

# Approval

| Role          | Name           | Status   |
| ------------- | -------------- | -------- |
| Product Owner | Abdullah Rehan | Approved |

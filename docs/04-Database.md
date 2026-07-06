# 04 - Database

**Version:** 1.0  
**Status:** Approved  
**Owner:** Abdullah Rehan  
**Last Updated:** 2026-07-06

---

# Purpose

This document defines the database architecture for JobHunter CRM.

It describes the entities, relationships, constraints, naming conventions, and design principles that will be used throughout the application.

The objective is to create a scalable and maintainable relational database before implementation begins.

This document acts as the single source of truth for the Prisma schema.

---

# Database Philosophy

The database should be designed around the following principles.

- Normalize data where appropriate.
- Avoid duplicate information.
- Preserve data integrity.
- Optimize for readability first.
- Optimize for performance when necessary.
- Prefer explicit relationships over implicit assumptions.

---

# Database Technology

| Component      | Technology     |
| -------------- | -------------- |
| Database       | PostgreSQL     |
| ORM            | Prisma         |
| Migration Tool | Prisma Migrate |

---

# Design Principles

The database follows these principles.

- Every table has a single responsibility.
- Every table has a primary key.
- Foreign keys maintain relationships.
- Nullable columns are minimized.
- Soft deletes are preferred over permanent deletion where appropriate.
- Timestamps exist on all major entities.

---

# Core Entities

The MVP consists of the following primary entities.

| Entity      | Purpose                        |
| ----------- | ------------------------------ |
| User        | Application account            |
| Company     | Company being tracked          |
| Contact     | Recruiters and hiring managers |
| Application | Job application                |
| Task        | Follow-up reminders            |
| Note        | General notes                  |
| Document    | Uploaded files                 |

---

# Entity Relationship Diagram

```
User
 │
 ├──────────────┐
 │              │
 ▼              ▼
Company       Document
 │
 ├──────────────┐
 │              │
 ▼              ▼
Contact     Application
                  │
         ┌────────┴────────┐
         ▼                 ▼
       Task              Note
```

---

# Entity Overview

## User

Represents a registered user of JobHunter CRM.

### Fields

- id
- firstName
- lastName
- email
- password
- avatar
- createdAt
- updatedAt

### Relationships

One User has many Companies.

One User has many Applications.

One User has many Documents.

---

## Company

Represents an organization where the user is interested in working.

### Fields

- id
- name
- website
- industry
- location
- description
- logo
- createdAt
- updatedAt

### Relationships

Belongs to one User.

Has many Contacts.

Has many Applications.

---

## Contact

Represents an HR representative, recruiter, or hiring manager.

### Fields

- id
- fullName
- designation
- email
- phone
- linkedinUrl
- notes

### Relationships

Belongs to one Company.

---

## Application

Represents a single job application.

### Fields

- id
- position
- status
- salary
- applicationDate
- interviewDate
- resumeVersion
- coverLetterVersion
- source
- createdAt
- updatedAt

### Relationships

Belongs to one User.

Belongs to one Company.

Has many Tasks.

Has many Notes.

---

## Task

Represents reminders or follow-up activities.

### Fields

- id
- title
- dueDate
- priority
- status
- completedAt

### Relationships

Belongs to one Application.

---

## Note

Represents free-form notes.

### Fields

- id
- content
- createdAt
- updatedAt

### Relationships

Belongs to one Application.

---

## Document

Represents uploaded files.

### Fields

- id
- fileName
- fileType
- fileSize
- storagePath
- uploadedAt

### Relationships

Belongs to one User.

May belong to one Application.

---

# Relationship Summary

| Parent      | Child       | Type        |
| ----------- | ----------- | ----------- |
| User        | Company     | One-to-Many |
| User        | Document    | One-to-Many |
| Company     | Contact     | One-to-Many |
| Company     | Application | One-to-Many |
| Application | Task        | One-to-Many |
| Application | Note        | One-to-Many |

---

# Naming Conventions

Tables use singular names.

Examples

- User
- Company
- Contact

Columns use camelCase.

Examples

- createdAt
- updatedAt
- applicationDate

Primary Keys

```
id
```

Foreign Keys

```
userId

companyId

applicationId
```

---

# Common Columns

Every primary entity should contain.

```
id

createdAt

updatedAt
```

Future support may include.

```
deletedAt
```

for soft deletes.

---

# Data Integrity Rules

- Email addresses must be unique.
- Foreign keys are enforced.
- Required fields cannot be null.
- Cascade deletes should be carefully evaluated.
- Validation occurs at both the API and database layers.

---

# Indexing Strategy

Indexes should exist on frequently queried fields.

Examples.

- email
- companyId
- userId
- applicationDate
- status

Indexes will be refined based on application usage.

---

# Application Status Values

The application lifecycle uses predefined statuses.

- Wishlist
- Applied
- Screening
- Technical Interview
- HR Interview
- Final Interview
- Offer
- Accepted
- Rejected
- Withdrawn

These values will eventually become a database enum.

---

# Task Priority

- Low
- Medium
- High
- Critical

---

# Task Status

- Pending
- In Progress
- Completed
- Cancelled

---

# Future Database Expansion

Potential future entities include.

- Interview
- Offer
- Email Template
- Activity Log
- Notification
- AI Conversation
- Browser Extension Sync
- Calendar Event

These entities are intentionally excluded from the MVP.

---

# Backup Strategy

The production database should support.

- Automated Backups
- Point-in-Time Recovery
- Migration History
- Rollback Procedures

Development databases should never be treated as production.

---

# Migration Strategy

Every schema change must be performed using Prisma migrations.

Direct database modifications are prohibited.

Migration history must remain in version control.

---

# Performance Considerations

As data volume grows.

The following optimizations may be introduced.

- Composite indexes
- Query optimization
- Read replicas
- Redis cache
- Connection pooling

These optimizations should only be introduced when required.

---

# Database Security

- Passwords are hashed.
- Sensitive information is encrypted where necessary.
- Database credentials are stored in environment variables.
- Principle of least privilege applies to database users.

---

# Decision Log

| ID     | Decision                               | Reason                                  |
| ------ | -------------------------------------- | --------------------------------------- |
| DB-001 | PostgreSQL                             | Mature relational database              |
| DB-002 | Prisma ORM                             | Type-safe database access               |
| DB-003 | UUID Primary Keys                      | Better distributed system compatibility |
| DB-004 | One Application belongs to one Company | Simplifies reporting                    |
| DB-005 | Soft Deletes planned                   | Preserve historical information         |

---

# Approval

| Role          | Name           | Status   |
| ------------- | -------------- | -------- |
| Product Owner | Abdullah Rehan | Approved |

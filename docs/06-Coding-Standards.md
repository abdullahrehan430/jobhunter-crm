# 06 - Coding Standards

**Version:** 1.0  
**Status:** Approved  
**Owner:** Abdullah Rehan  
**Last Updated:** 2026-07-06

---

# Purpose

This document defines the coding standards for JobHunter CRM.

The goal is to ensure that every part of the codebase follows a consistent style, making the project easier to understand, maintain, review, and extend.

Code quality is considered a feature of the product.

---

# Engineering Philosophy

We believe that code should be:

- Readable
- Predictable
- Maintainable
- Testable
- Simple
- Consistent

We optimize for the developer reading the code six months later, not for the developer writing it today.

---

# Core Principles

The following principles guide every engineering decision.

## SOLID

Every class and module should have a clear responsibility.

---

## DRY

Avoid duplicated business logic.

Shared logic belongs in reusable functions or shared packages.

---

## KISS

Choose the simplest solution that correctly solves the problem.

Avoid unnecessary abstraction.

---

## YAGNI

Do not build features for hypothetical future requirements.

Implement functionality only when there is a real need.

---

## Composition Over Inheritance

Prefer composing smaller modules instead of building large inheritance hierarchies.

---

# General Rules

- TypeScript Strict Mode must always remain enabled.
- ESLint warnings should be resolved before merging.
- Prettier formatting is mandatory.
- Code must compile without warnings.
- Dead code should be removed immediately.
- Console logs are prohibited in production code.
- TODO comments require an owner or issue reference.

---

# Naming Conventions

## Variables

Use camelCase.

Good

```ts
const applicationStatus = "Applied";
```

Bad

```ts
const application_status = "Applied";
```

---

## Functions

Functions describe actions.

Good

```ts
createCompany();

updateApplication();

calculateResponseRate();
```

Bad

```ts
company();

handle();

process();
```

---

## Components

React components use PascalCase.

```
CompanyCard.tsx

ApplicationTable.tsx

DashboardHeader.tsx
```

---

## Interfaces

Prefix interfaces with "I" is prohibited.

Good

```ts
interface User {}
```

Bad

```ts
interface IUser {}
```

---

## Types

Use descriptive names.

```ts
type ApplicationStatus

type UserRole
```

---

## Enums

Use PascalCase.

```ts
enum UserRole
```

Enum values use UPPER_CASE.

```ts
ADMIN;

USER;

RECRUITER;
```

---

# File Naming

React Components

```
CompanyCard.tsx
```

Hooks

```
useCompanies.ts
```

Utilities

```
date.ts

currency.ts
```

Services

```
company.service.ts
```

Repositories

```
company.repository.ts
```

DTOs

```
create-company.dto.ts
```

---

# Folder Organization

Feature-first organization.

Good

```
companies/

components/

hooks/

services/

types/

pages/
```

Avoid

```
components/

hooks/

services/

EverythingMixedTogether/
```

Each feature owns its implementation.

---

# Import Order

Imports follow this order.

1. Node modules

2. External libraries

3. Internal packages

4. Absolute imports

5. Relative imports

6. Styles

Example

```ts
import React from "react";

import { useQuery } from "@tanstack/react-query";

import { Button } from "@jobhunter/ui";

import { CompanyCard } from "@/features/company";

import "./styles.css";
```

---

# TypeScript Rules

Avoid

```ts
any;
```

Prefer

```ts
unknown;
```

or

proper interfaces.

Enable

```
strict

noImplicitAny

strictNullChecks
```

Always type public APIs.

---

# Functions

Functions should perform one task.

Good

```ts
calculateSalary();
```

Bad

```ts
calculateSalaryAndSendEmailAndUpdateDatabase();
```

---

# Function Length

Target

20–30 lines

Maximum

50 lines

If a function becomes difficult to read, split it into smaller functions.

---

# Component Guidelines

Components should be small.

Recommended

150 lines

Maximum

300 lines

If larger, extract child components.

---

# React Best Practices

- Functional components only.
- Prefer hooks.
- Avoid prop drilling.
- Keep state as local as possible.
- Memoize only when profiling shows a benefit.
- Separate UI from business logic.

---

# NestJS Best Practices

Controllers

- Receive requests
- Validate input
- Return responses

Services

- Business logic only

Repositories

- Database interaction only

Never place business logic inside controllers.

---

# Error Handling

Never swallow exceptions.

Bad

```ts
try {
} catch {}
```

Good

```ts
try {
} catch (error) {
  logger.error(error);

  throw error;
}
```

---

# Logging

Use the application logger.

Never use

```ts
console.log();
```

Log

- Errors
- Warnings
- Important business events

Never log

- Passwords
- Tokens
- Personal information

---

# Comments

Code should explain itself.

Use comments only when explaining:

- Why something exists
- Business rules
- Complex algorithms

Avoid comments that describe obvious code.

Bad

```ts
// increment i

i++;
```

---

# Constants

Magic numbers are prohibited.

Bad

```ts
if (status === 7)
```

Good

```ts
if (status === ApplicationStatus.REJECTED)
```

---

# Environment Variables

Never hardcode

- URLs
- Secrets
- API Keys
- Database Credentials

All configuration belongs in `.env`.

---

# Code Reviews

Every Pull Request should verify:

- Naming
- Simplicity
- Performance
- Security
- Error Handling
- Tests
- Documentation

Code reviews should focus on improving the code, not criticizing the developer.

---

# Git Commit Messages

Follow Conventional Commits.

Examples

```
feat: add company management

fix: resolve login issue

refactor: simplify application service

docs: update roadmap

test: add authentication tests

chore: update dependencies
```

---

# Documentation

Public functions should include documentation where appropriate.

Major architectural decisions belong in ADRs.

README files should remain current.

---

# Definition of Done

A feature is complete only if:

- Requirements implemented
- Code reviewed
- Tests passing
- Documentation updated
- No lint errors
- No TypeScript errors
- No known critical bugs

---

# Decision Log

| ID     | Decision                    | Reason                 |
| ------ | --------------------------- | ---------------------- |
| CS-001 | Feature-first architecture  | Better scalability     |
| CS-002 | Strict TypeScript           | Improve reliability    |
| CS-003 | Conventional Commits        | Consistent Git history |
| CS-004 | Functional React Components | Modern React practices |
| CS-005 | Layered NestJS Architecture | Separation of concerns |

---

# Approval

| Role          | Name           | Status   |
| ------------- | -------------- | -------- |
| Product Owner | Abdullah Rehan | Approved |

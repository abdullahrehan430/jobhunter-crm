# 07 - Git Workflow

**Version:** 1.0  
**Status:** Approved  
**Owner:** Abdullah Rehan  
**Last Updated:** 2026-07-06

---

# Purpose

This document defines the Git workflow for JobHunter CRM.

The objective is to maintain a clean, understandable, and traceable Git history while enabling safe collaboration between developers.

Every change to the codebase should be tracked, reviewed, and documented through Git.

---

# Philosophy

Git is not just a backup tool.

Git is the complete history of the project.

Every commit should explain **why** a change was made, not only **what** changed.

A clean Git history makes debugging, reviewing, and maintaining the project significantly easier.

---

# Branch Strategy

The project follows a simplified GitHub Flow.

```

main
│
├── feature/authentication
├── feature/company-management
├── feature/dashboard
├── feature/tasks
├── bugfix/login-validation
├── hotfix/security-patch
└── docs/api-update

```

The `main` branch must always remain stable and deployable.

Development is performed in feature branches.

---

# Branch Naming Convention

Feature

```
feature/<feature-name>
```

Examples

```
feature/authentication

feature/company-management

feature/application-tracking
```

Bug Fix

```
bugfix/<description>
```

Examples

```
bugfix/login-error

bugfix/company-search
```

Hotfix

```
hotfix/<description>
```

Examples

```
hotfix/security-patch

hotfix/token-expiry
```

Documentation

```
docs/<document-name>
```

Examples

```
docs/database

docs/api

docs/readme
```

Refactoring

```
refactor/<description>
```

Examples

```
refactor/application-service

refactor/prisma-module
```

---

# Branch Lifecycle

```

main

↓

Create Feature Branch

↓

Development

↓

Commit Frequently

↓

Push Branch

↓

Pull Request

↓

Code Review

↓

Merge

↓

Delete Branch

```

Feature branches should be deleted after merging.

---

# Commit Philosophy

A commit should represent **one logical change**.

Avoid mixing unrelated work in a single commit.

Good Example

```
feat: add company creation endpoint
```

Bad Example

```
fix everything
```

---

# Conventional Commits

The project follows the Conventional Commits specification.

| Type     | Purpose                  |
| -------- | ------------------------ |
| feat     | New feature              |
| fix      | Bug fix                  |
| docs     | Documentation            |
| refactor | Internal improvement     |
| test     | Tests                    |
| chore    | Maintenance              |
| style    | Formatting               |
| perf     | Performance improvements |
| build    | Build system             |
| ci       | Continuous Integration   |

---

# Commit Examples

```
feat: add authentication module

feat: implement company repository

fix: resolve JWT expiration bug

docs: update architecture diagram

refactor: simplify application service

test: add authentication unit tests

chore: upgrade NestJS dependencies
```

---

# Commit Message Rules

- Use lowercase commit types.
- Use the imperative mood.
- Keep the subject under 72 characters.
- Do not end the subject with a period.
- Explain **why** in the body if necessary.

Example

```
feat: add recruiter contact management

Allows users to save recruiter information
for each company to improve follow-up tracking.
```

---

# Pull Requests

Every Pull Request should:

- Have a descriptive title.
- Link to an issue (when applicable).
- Explain the purpose.
- Include screenshots for UI changes.
- Pass all automated checks.
- Receive review before merging.

---

# Pull Request Template

```
## Summary

Brief description.

---

## Changes

- Added ...
- Updated ...
- Removed ...

---

## Testing

- [ ] Unit Tested
- [ ] Manual Testing
- [ ] Build Successful

---

## Checklist

- [ ] Documentation Updated
- [ ] No TypeScript Errors
- [ ] No ESLint Errors
```

---

# Code Review Guidelines

Reviews should focus on improving the software, not criticizing the developer.

Reviewers should verify:

- Correctness
- Readability
- Security
- Performance
- Naming
- Architecture
- Documentation

Feedback should be respectful and constructive.

---

# Merge Strategy

Use **Squash and Merge** for feature branches.

Benefits:

- Cleaner Git history
- Easier rollback
- One commit per completed feature

Avoid merge commits unless required.

---

# Release Tags

Every production release must be tagged.

Examples

```
v0.1.0

v0.2.0

v1.0.0
```

Tags make releases traceable and simplify rollback.

---

# Protected Branches

The `main` branch should be protected.

Rules:

- No direct pushes
- Pull Requests required
- Passing CI checks required
- Review required before merge

Even when working alone, following these rules builds good habits.

---

# Git Ignore

The repository should never include:

- node_modules
- .env
- build output
- coverage reports
- IDE configuration
- OS-generated files

---

# Large Files

Large binary files should not be committed to Git.

Examples:

- Videos
- Database backups
- Build artifacts

If large assets are required, store them externally.

---

# Conflict Resolution

Merge conflicts should be resolved immediately.

Do not leave unresolved conflicts in the repository.

When conflicts occur:

1. Pull latest changes.
2. Resolve conflicts locally.
3. Test the application.
4. Commit the resolution.

---

# Release Workflow

```

Feature Complete

↓

Merge into main

↓

CI Pipeline

↓

Version Tag

↓

Production Deployment

↓

Release Notes

```

---

# Emergency Hotfix Workflow

```

Production Issue

↓

hotfix/* Branch

↓

Fix

↓

Review

↓

Merge

↓

Deploy Immediately

↓

Tag New Version

```

---

# Repository Hygiene

Maintain a clean repository.

- Delete merged branches.
- Keep commit history meaningful.
- Avoid unnecessary files.
- Update documentation with code changes.

---

# GitHub Standards

Every repository should include:

- README
- LICENSE
- .gitignore
- CONTRIBUTING
- CODEOWNERS (future)
- Issue Templates (future)
- Pull Request Template

---

# Definition of Done

A branch is ready to merge only if:

- Feature complete
- Tests passing
- Documentation updated
- Code reviewed
- Build successful
- No lint errors
- No TypeScript errors

---

# Decision Log

| ID     | Decision              | Reason                               |
| ------ | --------------------- | ------------------------------------ |
| GW-001 | GitHub Flow           | Simpler than GitFlow for small teams |
| GW-002 | Conventional Commits  | Consistent history                   |
| GW-003 | Squash Merge          | Clean commit history                 |
| GW-004 | Protected Main Branch | Prevent accidental changes           |
| GW-005 | Feature Branches      | Isolate development work             |

---

# Approval

| Role          | Name           | Status   |
| ------------- | -------------- | -------- |
| Product Owner | Abdullah Rehan | Approved |

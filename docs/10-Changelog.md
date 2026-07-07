# 10 - Changelog

**Version:** 1.0  
**Status:** Approved  
**Owner:** Abdullah Rehan  
**Last Updated:** 2026-07-07

---

# Purpose

This document records significant changes made to JobHunter CRM over time.

The objective is to provide a clear, human-readable history of the project's evolution.

The changelog complements Git history by summarizing meaningful releases instead of individual commits.

---

# Changelog Philosophy

A changelog should answer:

- What changed?
- Why did it change?
- Which version contains the change?

Every release should update this document.

---

# Versioning

The project follows Semantic Versioning.

```
MAJOR.MINOR.PATCH
```

Example

```
1.4.2
```

Meaning

- MAJOR → Breaking changes
- MINOR → New features
- PATCH → Bug fixes

---

# Release Categories

Changes are grouped into the following categories.

## Added

New functionality.

---

## Changed

Updated existing behavior.

---

## Fixed

Bug fixes.

---

## Removed

Deprecated or deleted functionality.

---

## Security

Security improvements.

---

## Performance

Performance optimizations.

---

# Release Format

Every release follows this structure.

```markdown
## [Version] - YYYY-MM-DD

### Added

-

### Changed

-

### Fixed

-

### Removed

-

### Security

-

### Performance

-
```

---

# Releases

## [0.1.0] - 2026-07-07

### Added

- Initial project repository.
- Engineering documentation.
- Product Requirements Document.
- Project Roadmap.
- Software Architecture.
- Database Design.
- API Design Standards.
- Coding Standards.
- Git Workflow.
- Deployment Strategy.
- Testing Strategy.

### Changed

- Initial project structure established.

### Fixed

- N/A

### Removed

- N/A

### Security

- Environment variable strategy documented.

### Performance

- Deployment pipeline optimized on paper.

---

# Future Releases

Example

## [0.2.0]

### Added

- Authentication Module
- Company CRUD
- Dashboard

### Changed

- Improved API response format

### Fixed

- Login validation issue

---

## [1.0.0]

### Added

- MVP completed

### Security

- Production secrets rotation

### Performance

- Database query optimization

---

# Release Rules

Every release should:

- Increment version correctly.
- Update this changelog.
- Create a Git tag.
- Publish release notes.

---

# Semantic Versioning Guide

| Change          | Version Example |
| --------------- | --------------- |
| Bug Fix         | 0.1.1           |
| New Feature     | 0.2.0           |
| Breaking Change | 1.0.0           |

---

# GitHub Releases

Every tagged release should include:

- Version number
- Summary
- Major changes
- Upgrade notes (if required)

---

# Decision Log

| ID     | Decision                 | Reason               |
| ------ | ------------------------ | -------------------- |
| CL-001 | Semantic Versioning      | Predictable releases |
| CL-002 | Human-readable changelog | Easier communication |
| CL-003 | Categorized releases     | Better organization  |

---

# Approval

| Role          | Name           | Status   |
| ------------- | -------------- | -------- |
| Product Owner | Abdullah Rehan | Approved |

# Contributing to JobHunter CRM

First of all, thank you for taking the time to contribute to JobHunter CRM.

We appreciate every contribution, whether it's fixing a bug, improving documentation, or implementing a new feature.

---

# Before You Start

Please read the following documents before contributing:

- README.md
- Coding Standards
- Git Workflow
- API Standards
- Testing Strategy

Understanding these documents will help maintain consistency across the project.

---

# Development Setup

Clone the repository.

```bash
git clone https://github.com/abdullahrehan430/jobhunter-crm.git

cd jobhunter-crm
```

Install dependencies.

```bash
npm install
```

Create your environment variables.

```bash
cp .env.example .env
```

Start development.

```bash
npm run dev
```

---

# Branches

Never develop directly on `main`.

Create a feature branch.

Example

```bash
git checkout -b feature/company-management
```

---

# Coding Standards

All contributions must follow:

- TypeScript Strict Mode
- ESLint
- Prettier
- Feature-first architecture
- Clean code principles

Avoid:

- any
- console.log
- duplicated code

---

# Commit Messages

We follow Conventional Commits.

Examples

```
feat: add company CRUD

fix: resolve login validation

docs: update testing guide
```

---

# Pull Requests

Before opening a Pull Request ensure:

- Code builds successfully
- Tests pass
- Documentation updated
- Changelog updated (if applicable)

Include a summary explaining:

- What changed
- Why it changed
- Any screenshots (UI changes)

---

# Testing

Every new feature should include appropriate tests.

Verify:

- Unit Tests
- Integration Tests
- Manual Testing

---

# Code Review

Reviews focus on:

- Correctness
- Readability
- Security
- Performance
- Maintainability

Feedback should always remain respectful and constructive.

---

# Reporting Bugs

When reporting a bug, include:

- Steps to reproduce
- Expected behavior
- Actual behavior
- Screenshots (if applicable)
- Environment information

---

# Suggesting Features

Feature requests should include:

- Problem statement
- Proposed solution
- Benefits
- Possible alternatives

---

# Definition of Done

A feature is considered complete only if:

- Requirements implemented
- Tests passing
- Documentation updated
- No TypeScript errors
- No ESLint errors
- Code reviewed

---

# Thank You

Thank you for helping make JobHunter CRM better.

Every contribution, no matter how small, helps improve the project.

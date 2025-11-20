# CLAUDE.md - AI Assistant Guide for Sellery

## Repository Overview

**Project Name:** Sellery
**Repository:** chldmstnr1280-stack/sellery
**Status:** Initial Setup Phase

This document serves as a comprehensive guide for AI assistants working on the Sellery codebase. It outlines the project structure, development workflows, coding conventions, and best practices.

## Project Purpose

Sellery appears to be a sales or e-commerce related application. This document will be updated as the project evolves with specific implementation details.

---

## Table of Contents

1. [Codebase Structure](#codebase-structure)
2. [Technology Stack](#technology-stack)
3. [Development Workflow](#development-workflow)
4. [Coding Conventions](#coding-conventions)
5. [Testing Strategy](#testing-strategy)
6. [Git Workflow](#git-workflow)
7. [Common Tasks](#common-tasks)
8. [AI Assistant Guidelines](#ai-assistant-guidelines)
9. [Troubleshooting](#troubleshooting)

---

## Codebase Structure

**Current Status:** Repository is in initial setup phase. This section will be updated as the project structure develops.

### Expected Directory Structure

```
sellery/
├── src/                    # Source code
│   ├── api/               # API routes and controllers
│   ├── components/        # Reusable components
│   ├── models/            # Data models
│   ├── services/          # Business logic services
│   ├── utils/             # Utility functions
│   └── config/            # Configuration files
├── tests/                 # Test files
│   ├── unit/             # Unit tests
│   ├── integration/      # Integration tests
│   └── e2e/              # End-to-end tests
├── docs/                  # Documentation
├── scripts/               # Build and deployment scripts
├── public/                # Static assets (if applicable)
└── package.json           # Project dependencies
```

### Key Directories to Understand

- **src/**: Contains all application source code
- **tests/**: All test files should mirror the src/ structure
- **docs/**: Additional documentation beyond this CLAUDE.md

---

## Technology Stack

**To Be Determined:** This section will be populated once the initial technology decisions are made.

### Expected Technologies

Consider documenting:
- **Language**: JavaScript/TypeScript, Python, Go, etc.
- **Framework**: React, Vue, Express, Django, etc.
- **Database**: PostgreSQL, MongoDB, MySQL, etc.
- **ORM/ODM**: Prisma, Mongoose, SQLAlchemy, etc.
- **Build Tools**: Webpack, Vite, esbuild, etc.
- **Testing**: Jest, Pytest, Mocha, etc.
- **Linting**: ESLint, Pylint, etc.
- **Formatting**: Prettier, Black, etc.

---

## Development Workflow

### Initial Setup

```bash
# Clone the repository
git clone <repository-url>
cd sellery

# Install dependencies (once package.json exists)
npm install  # or yarn install / pip install -r requirements.txt

# Set up environment variables
cp .env.example .env

# Run development server
npm run dev  # or appropriate command
```

### Branch Strategy

- **Main Branch**: `main` or `master` (production-ready code)
- **Development Branch**: `develop` (integration branch)
- **Feature Branches**: `feature/<feature-name>` or `claude/<session-id>`
- **Bug Fix Branches**: `fix/<bug-name>`
- **Hotfix Branches**: `hotfix/<issue-name>`

### Code Review Process

1. Create feature branch from appropriate base branch
2. Implement changes with clear, atomic commits
3. Write/update tests for new functionality
4. Ensure all tests pass
5. Update documentation as needed
6. Create pull request with detailed description
7. Address review feedback
8. Merge after approval

---

## Coding Conventions

### General Principles

1. **Clarity over Cleverness**: Write code that is easy to understand
2. **DRY (Don't Repeat Yourself)**: Extract reusable logic into functions/modules
3. **SOLID Principles**: Follow object-oriented design principles
4. **Meaningful Names**: Use descriptive variable, function, and class names
5. **Comments**: Explain "why", not "what" - code should be self-documenting

### Naming Conventions

**To Be Established** based on chosen language/framework:

- **Variables**: camelCase or snake_case
- **Functions**: camelCase or snake_case
- **Classes**: PascalCase
- **Constants**: UPPER_SNAKE_CASE
- **Files**: kebab-case or camelCase

### Code Organization

- Keep functions small and focused (single responsibility)
- Maximum function length: ~50 lines (guideline, not rule)
- Group related functionality into modules
- Separate concerns (business logic, UI, data access)

### Error Handling

- Always handle errors explicitly
- Use try-catch blocks appropriately
- Log errors with sufficient context
- Return meaningful error messages
- Don't expose sensitive information in errors

### Security Best Practices

- **Never commit secrets**: Use environment variables
- **Validate all input**: Sanitize user input to prevent injection attacks
- **Use parameterized queries**: Prevent SQL injection
- **Implement proper authentication**: Use established libraries
- **Follow OWASP guidelines**: Prevent XSS, CSRF, and other vulnerabilities
- **Keep dependencies updated**: Regularly update packages for security patches

---

## Testing Strategy

### Testing Levels

1. **Unit Tests**: Test individual functions/methods in isolation
2. **Integration Tests**: Test interaction between components
3. **E2E Tests**: Test complete user workflows

### Testing Guidelines

- Write tests for all new features
- Aim for high test coverage (80%+ recommended)
- Test edge cases and error conditions
- Keep tests fast and independent
- Use descriptive test names that explain the scenario
- Follow AAA pattern: Arrange, Act, Assert

### Running Tests

```bash
# Run all tests
npm test  # or appropriate command

# Run specific test file
npm test path/to/test

# Run tests with coverage
npm run test:coverage

# Run tests in watch mode
npm run test:watch
```

---

## Git Workflow

### Commit Messages

Follow conventional commit format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Example:**
```
feat(auth): add user login functionality

Implement JWT-based authentication with refresh tokens.
Includes login endpoint, token validation middleware,
and session management.

Closes #123
```

### Git Best Practices

- Commit early and often
- Write clear, descriptive commit messages
- Keep commits atomic (one logical change per commit)
- Don't commit commented-out code
- Don't commit generated files (add to .gitignore)
- Review your changes before committing

### Branch Management

```bash
# Create and switch to new branch
git checkout -b feature/my-feature

# Keep branch up to date with base branch
git fetch origin
git rebase origin/main  # or merge

# Push branch to remote
git push -u origin feature/my-feature

# Create pull request (use GitHub UI or gh CLI)
```

---

## Common Tasks

### Adding a New Feature

1. Create feature branch: `git checkout -b feature/feature-name`
2. Implement the feature following coding conventions
3. Write tests for the new functionality
4. Update documentation if needed
5. Run tests and linting: `npm test && npm run lint`
6. Commit changes with descriptive message
7. Push and create pull request

### Fixing a Bug

1. Create fix branch: `git checkout -b fix/bug-description`
2. Write a failing test that reproduces the bug
3. Fix the bug
4. Verify the test now passes
5. Run full test suite
6. Commit and create pull request

### Updating Dependencies

```bash
# Check for outdated packages
npm outdated  # or yarn outdated / pip list --outdated

# Update dependencies
npm update  # or yarn upgrade / pip install -U

# Test thoroughly after updates
npm test
```

### Database Migrations

**To be documented** once database technology is chosen.

---

## AI Assistant Guidelines

### When Working on This Codebase

1. **Always read existing code** before making changes
2. **Follow established patterns**: Match the style of existing code
3. **Ask for clarification**: If requirements are unclear, ask before implementing
4. **Test your changes**: Always run tests before committing
5. **Document as you go**: Update comments and docs for significant changes
6. **Think about security**: Review code for common vulnerabilities
7. **Consider performance**: Be mindful of algorithmic complexity
8. **Handle errors gracefully**: Add proper error handling

### Code Review Checklist

Before submitting changes, verify:

- [ ] Code follows project conventions
- [ ] All tests pass
- [ ] New functionality has tests
- [ ] Documentation is updated
- [ ] No console.log or debug statements left in code
- [ ] No commented-out code
- [ ] Error handling is implemented
- [ ] Security considerations addressed
- [ ] Performance implications considered
- [ ] Code is readable and maintainable

### Understanding Context

When analyzing this codebase:

1. **Start with package.json/requirements.txt**: Understand dependencies
2. **Read README.md**: Get project overview
3. **Check src/index or main entry point**: Understand application flow
4. **Review configuration files**: Understand build/deployment setup
5. **Look at tests**: Tests often show intended usage
6. **Check for documentation**: Read existing docs before asking

### Making Changes

1. **Plan before coding**: Understand the full scope
2. **Start small**: Make incremental changes
3. **Test continuously**: Don't wait until the end
4. **Refactor safely**: Rely on tests to catch regressions
5. **Seek feedback**: Don't hesitate to ask for review

### Communication

- Be explicit about assumptions
- Explain complex logic with comments
- Document breaking changes clearly
- Highlight security or performance considerations
- Suggest improvements when you see opportunities

---

## Troubleshooting

### Common Issues

**To be populated** as common issues are identified.

### Getting Help

1. Check this CLAUDE.md file
2. Review existing documentation in docs/
3. Search closed issues/PRs for similar problems
4. Check commit history for relevant changes
5. Ask maintainers for guidance

---

## Project Status & Updates

**Last Updated:** 2025-11-20
**Status:** Initial repository setup - no code yet

### Recent Changes

- Initial CLAUDE.md created

### Next Steps

- Define technology stack
- Set up project structure
- Initialize package management
- Configure linting and formatting
- Set up CI/CD pipeline
- Establish testing framework

---

## Notes for Future Updates

This document should be updated when:

- Technology stack is chosen
- Project structure is established
- Coding conventions are formalized
- New patterns or practices are adopted
- Common issues are identified
- Deployment process is defined

Keep this document as a living reference that evolves with the project.

---

## Contact & Resources

- **Repository**: https://github.com/chldmstnr1280-stack/sellery
- **Issue Tracker**: Use GitHub Issues for bugs and feature requests
- **Discussions**: Use GitHub Discussions for questions and ideas

---

*This CLAUDE.md file is maintained for AI assistants working on this codebase. Keep it updated as the project evolves.*

# CLAUDE.md - AI Assistant Guidelines

This file provides context and guidelines for AI assistants (like Claude) working on this codebase.

## Project Overview

**Repository:** claude-code
**Purpose:** [Project purpose to be defined as the codebase develops]
**Status:** New repository - initial setup phase

## Repository Structure

```
claude-code/
├── CLAUDE.md          # AI assistant guidelines (this file)
└── [structure to be defined as project develops]
```

## Development Guidelines

### Getting Started

1. Clone the repository
2. Install dependencies (once defined)
3. Follow the coding conventions below

### Branch Naming Conventions

- Feature branches: `feature/<description>`
- Bug fixes: `fix/<description>`
- Documentation: `docs/<description>`
- Claude-generated branches: `claude/<description>-<session-id>`

### Commit Message Format

Use clear, descriptive commit messages:
```
<type>: <short description>

[optional body with more details]
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

### Code Style Guidelines

- Follow consistent formatting throughout the codebase
- Use meaningful variable and function names
- Keep functions focused and single-purpose
- Add comments for complex logic only
- Prefer readability over cleverness

## For AI Assistants

### Key Principles

1. **Read before modifying** - Always read existing code before making changes
2. **Minimal changes** - Only modify what's necessary to complete the task
3. **No over-engineering** - Avoid adding features not explicitly requested
4. **Security first** - Never introduce security vulnerabilities
5. **Test changes** - Verify that changes work as expected

### Common Tasks

#### Adding New Features
1. Understand the existing codebase structure
2. Identify the appropriate location for new code
3. Follow existing patterns and conventions
4. Test the implementation
5. Commit with a descriptive message

#### Bug Fixes
1. Reproduce and understand the bug
2. Identify the root cause
3. Implement the minimal fix
4. Verify the fix doesn't break other functionality
5. Commit with reference to the bug if applicable

#### Code Reviews
When reviewing code, check for:
- Adherence to coding standards
- Potential security issues
- Edge cases and error handling
- Performance implications
- Test coverage

### Files to Be Aware Of

| File | Purpose |
|------|---------|
| `CLAUDE.md` | AI assistant guidelines (this file) |
| `README.md` | Project documentation (to be created) |
| `package.json` | Project dependencies (if Node.js) |
| `.gitignore` | Git ignore patterns |

### Things to Avoid

- Never commit sensitive data (API keys, passwords, tokens)
- Don't modify files outside the scope of the current task
- Avoid breaking changes without explicit approval
- Don't add unnecessary dependencies
- Never force push to shared branches

## Testing

[Testing guidelines to be added as the project develops]

## Deployment

[Deployment process to be documented as infrastructure is set up]

## Troubleshooting

### Common Issues

[Common issues and solutions will be documented as they arise]

## Contact

[Contact information to be added]

---

*This file should be updated as the project evolves to reflect current practices and conventions.*

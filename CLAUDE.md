# CLAUDE.md - AI Assistant Guide

This file provides guidance for AI assistants (like Claude) working with this repository.

## Repository Overview

**Repository:** avsavani/avsavani
**Status:** New repository (initial setup)

This repository is in its initial state. As the project develops, this document should be updated to reflect the actual codebase structure, conventions, and workflows.

## Project Structure

```
/
├── CLAUDE.md          # AI assistant guidelines (this file)
└── (project files)    # To be added
```

## Development Guidelines

### Code Style

- Write clean, readable, and well-documented code
- Follow language-specific conventions and best practices
- Use meaningful variable and function names
- Keep functions focused and single-purpose

### Git Workflow

1. **Branch Naming:**
   - Feature branches: `feature/<description>`
   - Bug fixes: `fix/<description>`
   - Documentation: `docs/<description>`
   - Claude-generated: `claude/<description>-<session-id>`

2. **Commit Messages:**
   - Use clear, descriptive commit messages
   - Start with a verb (Add, Fix, Update, Remove, Refactor)
   - Keep the first line under 72 characters
   - Add detailed description if needed

3. **Pull Requests:**
   - Provide clear description of changes
   - Reference related issues if applicable
   - Ensure all tests pass before merging

### Testing

- Write tests for new functionality
- Ensure existing tests pass before committing
- Run the test suite locally before pushing

## For AI Assistants

### When Working on This Repository

1. **Always read before editing:** Understand the existing code before making changes
2. **Keep changes minimal:** Only modify what's necessary to complete the task
3. **Preserve existing patterns:** Follow the conventions already established in the codebase
4. **Test your changes:** Verify that changes work as expected
5. **Document significant changes:** Update relevant documentation when making substantial changes

### Common Tasks

- **Adding features:** Create focused, well-tested implementations
- **Fixing bugs:** Identify root cause, fix with minimal changes, add regression tests
- **Refactoring:** Preserve functionality, improve code quality incrementally
- **Documentation:** Keep docs accurate and up-to-date

### Things to Avoid

- Over-engineering solutions
- Adding unnecessary dependencies
- Making unrelated changes in the same commit
- Introducing security vulnerabilities (SQL injection, XSS, etc.)
- Breaking existing functionality

## Build & Run Commands

*(To be updated when build system is established)*

```bash
# Example commands (update as needed):
# npm install        # Install dependencies
# npm run build      # Build the project
# npm test           # Run tests
# npm run lint       # Run linter
```

## Environment Setup

*(To be documented when project requirements are established)*

## Key Files & Directories

| Path | Description |
|------|-------------|
| `CLAUDE.md` | AI assistant guidelines |
| *(add more as project grows)* | |

## Architecture Notes

*(To be documented as architecture decisions are made)*

## Dependencies

*(To be documented when dependencies are added)*

## Troubleshooting

*(Common issues and solutions to be documented)*

---

*Last updated: January 2026*
*This document should be updated as the project evolves.*

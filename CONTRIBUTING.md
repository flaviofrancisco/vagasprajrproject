# Contributing to Vagas Pra JR

Thank you for your interest in contributing to Vagas Pra JR! This document provides guidelines and instructions for contributing to the project.

## Code of Conduct

- Be respectful and inclusive
- Welcome newcomers and help them learn
- Provide constructive feedback
- Focus on what is best for the community
- Show empathy towards other community members

## How Can I Contribute?

### Reporting Bugs

Before reporting a bug:

1. **Check existing issues** to see if the bug has already been reported
2. **Verify the bug** is reproducible in the latest version
3. **Gather information** about your environment

When reporting a bug, please include:

- **Clear description** of the bug
- **Steps to reproduce** the issue
- **Expected behavior** vs **actual behavior**
- **Screenshots** or logs if applicable
- **Environment information** (OS, browser, versions, etc.)
- **Minimal reproduction** if possible

### Suggesting Enhancements

Before suggesting an enhancement:

1. **Check existing issues** to see if the enhancement has already been suggested
2. **Consider the scope** and impact of the enhancement
3. **Think about alternatives** and trade-offs

When suggesting an enhancement, please include:

- **Clear description** of the enhancement
- **Use case** or problem it solves
- **Proposed solution** or approach
- **Alternatives considered** if applicable
- **Mockups or examples** if relevant

### Pull Requests

Before submitting a pull request:

1. **Fork the repository** you want to contribute to
2. **Create a branch** for your changes:
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/your-bug-fix
   ```
3. **Make your changes** following the project's standards
4. **Test your changes** thoroughly
5. **Update documentation** if needed
6. **Write clear commit messages**

When submitting a pull request:

- **Use a clear, descriptive title**
- **Reference related issues** (e.g., "Fixes #123")
- **Describe your changes** in the PR description
- **Explain why** you made the changes
- **Include screenshots** for UI changes
- **Ensure all tests pass** and add tests for new features
- **Keep PRs focused** - one feature or fix per PR
- **Respond to feedback** and update your PR as needed

### Commit Messages

Follow these guidelines for commit messages:

- Use the present tense ("Add feature" not "Added feature")
- Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
- Limit the first line to 72 characters or less
- Reference issues and pull requests liberally after the first line
- Use conventional commit format when applicable:
  - `feat:` New feature
  - `fix:` Bug fix
  - `docs:` Documentation changes
  - `style:` Code style changes (formatting, etc.)
  - `refactor:` Code refactoring
  - `test:` Adding or updating tests
  - `chore:` Maintenance tasks

Example:
```
feat: Add user authentication endpoint

Implements JWT-based authentication for the API.
Adds login and register endpoints with password hashing.

Fixes #42
```

## Development Process

### Setting Up Development Environment

1. **Fork and clone** the repository you want to contribute to
2. **Install dependencies** as specified in the repository's README
3. **Set up environment variables** (use `.env.example` as a template)
4. **Run the development server** and verify everything works
5. **Make your changes** and test them locally

### Coding Standards

- **Follow the existing code style** in each repository
- **Write self-documenting code** with clear variable and function names
- **Add comments** for complex logic or business rules
- **Keep functions small** and focused on a single responsibility
- **Avoid code duplication** - extract common functionality
- **Write tests** for new features and bug fixes
- **Update documentation** when adding new features or changing APIs

### Testing

- **Write tests** for new features before implementation (TDD if possible)
- **Ensure all existing tests pass** before submitting your PR
- **Add tests** for bug fixes to prevent regression
- **Test edge cases** and error conditions
- **Test on multiple platforms** if applicable

### Documentation

- **Update README** if you've changed setup or installation steps
- **Add JSDoc/TSDoc comments** for new functions and classes
- **Update API documentation** if you've changed endpoints or data structures
- **Include examples** when adding new features
- **Update CHANGELOG** if the repository has one

## Review Process

1. **Automated checks** will run on your PR (CI/CD)
2. **Maintainers will review** your code and provide feedback
3. **Address feedback** and update your PR
4. **Once approved**, maintainers will merge your PR

### Review Criteria

Your PR will be reviewed for:

- **Functionality**: Does it work as intended?
- **Code quality**: Is the code clean, readable, and maintainable?
- **Tests**: Are there adequate tests covering the changes?
- **Documentation**: Is documentation updated as needed?
- **Performance**: Does it introduce any performance issues?
- **Security**: Are there any security concerns?

## Questions?

- Check the README in the repository you're contributing to
- Open an issue with the `question` label
- Reach out to maintainers if needed

## Recognition

Contributors will be recognized in:
- The project's README (if applicable)
- Release notes (if applicable)
- GitHub contributors list

Thank you for contributing to Vagas Pra JR! 🎉


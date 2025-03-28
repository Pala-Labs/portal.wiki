# Contributing Guidelines

Thank you for your interest in contributing to the Portal JB project! This document provides guidelines and instructions for contributing.

## Code of Conduct

Please read and follow our [Code of Conduct](https://github.com/yourusername/portal-jb-backend/blob/main/CODE_OF_CONDUCT.md).

## How to Contribute

### Reporting Bugs

1. Ensure the bug was not already reported by searching on GitHub under [Issues](https://github.com/yourusername/portal-jb-backend/issues).
2. If you're unable to find an open issue addressing the problem, [open a new one](https://github.com/yourusername/portal-jb-backend/issues/new). Be sure to include:
   - A clear title
   - A detailed description
   - Steps to reproduce the issue
   - Expected behavior
   - Actual behavior
   - Environment details (OS, Node.js version, etc.)

### Suggesting Enhancements

1. Open a new issue with the "enhancement" label.
2. Clearly describe the enhancement and the motivation behind it.
3. Provide examples of how the enhancement would work.

### Pull Requests

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Commit your changes (`git commit -m 'Add some amazing feature'`)
5. Push to the branch (`git push origin feature/amazing-feature`)
6. Open a Pull Request

## Development Process

### Branching Strategy

- `main`: Production-ready code
- `develop`: Development branch for integration
- `feature/*`: Feature branches
- `bugfix/*`: Bug fix branches
- `release/*`: Release preparation branches
- `hotfix/*`: Hotfix branches for critical production issues

### Commit Message Guidelines

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

Types:
- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation changes
- `style`: Changes that do not affect the meaning of the code
- `refactor`: Code changes that neither fix a bug nor add a feature
- `perf`: Performance improvements
- `test`: Adding or correcting tests
- `chore`: Changes to the build process or tools

Example:
```
feat(api): add endpoint for task submission

- Added POST /api/task/submit endpoint
- Added validation middleware
- Added test cases

Closes #123
```

### Code Review Process

All pull requests require:
1. Passing tests
2. Code review by at least one maintainer
3. Adherence to coding standards
4. Updated documentation

## Development Environment Setup

1. Install Node.js (v14 or higher) and npm
2. Fork and clone the repository
3. Install dependencies: `npm install`
4. Create a .env file with the required environment variables
5. Run the development server: `npm run dev`

## Testing

Always write tests for your code:

1. Unit tests for services and utils
2. Integration tests for API endpoints
3. Make sure all tests pass before submitting a PR: `npm test`

## Documentation

Update documentation when making changes:

1. Update API documentation for endpoint changes
2. Update README.md for project-level changes
3. Add JSDoc comments to new functions and classes

## Code Style

We use ESLint and Prettier to enforce code style:

1. Run linting: `npm run lint`
2. Fix linting issues: `npm run lint:fix`
3. Format code: `npm run format`

## Continuous Integration

We use GitHub Actions for CI/CD:

1. Tests run automatically on pull requests
2. Code quality checks run automatically
3. Ensure all CI checks pass before merging

## License

By contributing to Portal JB, you agree that your contributions will be licensed under the project's [MIT License](https://github.com/yourusername/portal-jb-backend/blob/main/LICENSE).

## Getting Help

If you need help, you can:
1. Ask questions in the GitHub issues
2. Reach out to the maintainers
3. Check the documentation

Thank you for contributing to the Portal JB project!
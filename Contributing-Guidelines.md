# Contributing Guidelines

Thank you for your interest in contributing to DIU Result Lookup! This document provides guidelines and instructions for contributing to the project.

## Code of Conduct

Please read and follow our Code of Conduct to foster an open and welcoming environment.

- Be respectful and inclusive
- Focus on constructive feedback
- Maintain a harassment-free experience for everyone
- Show empathy towards other community members

## How to Contribute

There are several ways you can contribute to DIU Result Lookup:

1. **Code Contributions**: Bug fixes, new features, performance improvements
2. **Documentation**: Improving or extending the wiki, inline code comments, README updates
3. **Design**: UI/UX improvements, accessibility enhancements, responsive design fixes
4. **Testing**: Writing tests, manual testing, reporting issues
5. **Feedback**: Feature requests, usability feedback, general suggestions

## Getting Started

### Prerequisites

- Node.js (v14+)
- npm or yarn
- Git

### Setup for Development

1. Fork the repository on GitHub
2. Clone your fork locally:
   ```bash
   git clone https://github.com/YOUR-USERNAME/diu-result-lookup-react.git
   cd diu-result-lookup-react
   ```
3. Add the original repository as an upstream remote:
   ```bash
   git remote add upstream https://github.com/joynalbokhsho/diu-result-lookup-react.git
   ```
4. Install dependencies:
   ```bash
   npm install
   ```
5. Start the development server:
   ```bash
   npm start
   ```

## Development Workflow

### Creating a New Feature or Fix

1. Sync your fork with upstream:
   ```bash
   git checkout main
   git pull upstream main
   git push origin main
   ```

2. Create a new branch for your feature/fix:
   ```bash
   git checkout -b feature/your-feature-name
   ```
   
   Use prefixes like `feature/`, `bugfix/`, `docs/`, or `refactor/` for clarity.

3. Make your changes and commit them:
   ```bash
   git add .
   git commit -m "Descriptive message about your changes"
   ```

4. Push your branch to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```

5. Create a Pull Request from your fork to the original repository

### Pull Request Guidelines

When submitting a pull request:

1. **Keep it focused**: Each PR should address a single concern (feature, bug fix, etc.)
2. **Provide context**: Explain what the PR accomplishes and why it's needed
3. **Include tests**: Add tests for new features or bug fixes
4. **Update documentation**: If your changes affect the API or user experience
5. **Follow existing code style**: Maintain the project's coding conventions
6. **Verify CI passes**: Ensure all checks and tests pass before requesting review

## Coding Standards

### JavaScript/React

- Follow the existing code style
- Use functional components with hooks
- Prefer const/let over var
- Use async/await for asynchronous operations
- Document complex logic with comments
- Follow React best practices (avoid direct DOM manipulation, use keys for lists, etc.)

### CSS/Styling

- Use consistent naming conventions
- Keep selectors specific but not overly complex
- Avoid inline styles except for dynamic values
- Prefer relative units (rem, em, %) over pixels when appropriate

### Git Commit Messages

- Use present tense ("Add feature" not "Added feature")
- Be descriptive but concise
- Reference issue numbers when applicable
- Format: `[Type] Short description of changes`
  - Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`
  - Example: `[feat] Add dark mode toggle`

## Testing

Before submitting a PR, ensure:

1. Existing tests pass: `npm test`
2. New tests are added for new functionality
3. The application builds successfully: `npm run build`
4. The application works in different browsers and screen sizes

## Issue Reporting

If you find a bug or want to request a feature:

1. Check if the issue already exists in the GitHub issues
2. Use the issue template to provide all necessary information
3. For bugs, include:
   - Steps to reproduce
   - Expected behavior
   - Actual behavior
   - Browser/environment details
   - Screenshots if applicable

## Documentation

If you're updating documentation:

1. Ensure accuracy and clarity
2. Follow the existing formatting style
3. Use relative links for internal references
4. Include screenshots when helpful

## Review Process

All submissions require review before being merged:

1. Automated CI/CD checks must pass
2. At least one maintainer must approve changes
3. Feedback must be addressed before merging
4. Large changes may require multiple reviewers

## Recognition

All contributors will be acknowledged in the project:

- Automatically included in GitHub's contributors list
- Mentioned in release notes when appropriate
- Credited in the README for significant contributions

## Questions?

If you have questions about contributing:

1. Open an issue with the "question" label
2. Contact the project maintainer directly
3. Ask in the project's discussion forums if available

Thank you for contributing to DIU Result Lookup!

---

Go back to [Home](Home) | Previous: [User Guide](User-Guide)
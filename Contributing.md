# Contributing

This page provides guidelines for contributing to ExpoScholar. We welcome contributions from the community and appreciate your interest in improving the project.

## Getting Started

### Prerequisites

Before contributing, ensure you have:

- **Git**: Version control system
- **Python 3.11+**: For server development
- **Flutter 3.38.3+**: For mobile development
- **Development Environment**: See [[Installation]] for setup instructions

### Fork and Clone

1. **Fork the repository** on GitHub: https://github.com/mkhellat/exposcholar

2. **Clone your fork:**
```bash
git clone git@github.com:YOUR_USERNAME/exposcholar.git
cd exposcholar
```

3. **Add upstream remote:**
```bash
git remote add upstream git@github.com:mkhellat/exposcholar.git
```

4. **Create a topic branch:**
```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/your-bug-fix
```

## Contribution Workflow

### 1. Make Your Changes

- Write clear, maintainable code following project standards
- Add or update tests for new functionality
- Update documentation as needed
- Ensure your code passes all tests and linting

### 2. Test Your Changes

**Server Tests:**
```bash
cd server
python manage.py test
# or from root
./setup test-server
```

**Mobile Tests:**
```bash
cd mobile
flutter test
# or from root
./setup test-mobile
```

**Infrastructure Tests:**
```bash
# Validate Docker configurations
make docker-test

# Validate Kubernetes manifests
make infra-test-k8s
```

### 3. Commit Your Changes

Use clear, descriptive commit messages following the project's commit message format.

**Commit Message Format:**
```
Overview: Brief one-line summary (≤72 chars)

Details: More detailed explanation of what changed and why.
Can span multiple lines, but keep each line ≤72 characters.
Explain the rationale and any important considerations.

Testing: Describe how the changes were tested.
Include test commands, test cases, or manual testing steps.

Files: List key files that were modified (optional but helpful).
```

**Example Commit Message:**
```
Overview: Add pagination support to booth list API endpoint

Details: Implement pagination for the booth list endpoint to
improve performance when users have many booths. Uses Django
REST Framework's PageNumberPagination with a default page
size of 20 and maximum of 100 items per page.

Testing: Added unit tests for pagination behavior, tested with
various page sizes, verified backward compatibility with
existing mobile client.

Files: server/apps/exposcholar/api_views.py,
server/apps/exposcholar/tests/test_pagination.py
```

### 4. Keep Your Branch Updated

Before submitting, ensure your branch is up to date with the upstream main branch:

```bash
git fetch upstream
git rebase upstream/main
```

### 5. Push and Create Pull Request

```bash
git push origin feature/your-feature-name
```

Then create a Pull Request on GitHub with:
- Clear title and description
- Reference to related issues (if any)
- Description of changes and rationale
- Testing information

## Coding Standards

### Python (Server)

**Style Guide**: PEP 8

**Key Requirements:**
- Maximum line length: 79 characters (80 for comments)
- Use 4 spaces for indentation (no tabs)
- Follow Django coding style conventions
- Use type hints where appropriate
- Write docstrings for all functions and classes

**Linting:**
```bash
cd server
flake8 .
black --check .
mypy .
```

**Example:**
```python
def create_booth(user: User, name: str, country_id: int) -> Booth:
    """
    Create a new booth for the specified user.
    
    Args:
        user: The user creating the booth
        name: Name of the booth
        country_id: ID of the country
        
    Returns:
        The created Booth instance
        
    Raises:
        ValidationError: If booth creation fails validation
    """
    # Implementation
```

### Dart/Flutter (Mobile)

**Style Guide**: Flutter/Dart style guidelines with enhanced analyzer

**Key Requirements:**
- Maximum line length: 80 characters
- Use 2 spaces for indentation
- Follow Flutter widget conventions
- Use meaningful variable and function names
- Write documentation comments for public APIs

**Linting:**
```bash
cd mobile
flutter analyze
./tools/analyze_enhanced.sh comprehensive
```

**Example:**
```dart
/// Creates a new booth with the specified parameters.
///
/// [name] must not be empty.
/// [countryId] must be a valid country ID.
Future<Booth> createBooth({
  required String name,
  required int countryId,
}) async {
  // Implementation
}
```

### Shell Scripts

**Style Guide**: GNU coding standards

**Key Requirements:**
- Use `#!/bin/bash` or `#!/usr/bin/env bash` shebang
- Quote all variables: `"$variable"`
- Use `set -euo pipefail` for error handling
- Write clear comments explaining complex logic
- Follow POSIX compatibility where possible

**Example:**
```bash
#!/usr/bin/env bash
# Script to deploy ExpoScholar to production
# Copyright (C) 2025 ExpoScholar contributors

set -euo pipefail

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly PROJECT_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

main() {
    echo "Deploying ExpoScholar..."
    # Implementation
}

main "$@"
```

## Testing Requirements

### Test Coverage

- **New features**: Must include tests
- **Bug fixes**: Must include regression tests
- **Code changes**: Should maintain or improve test coverage

### Test Types

**Unit Tests:**
- Test individual functions and methods in isolation
- Mock external dependencies
- Test edge cases and error conditions

**Integration Tests:**
- Test component interactions
- Test API endpoints
- Test database operations

**End-to-End Tests:**
- Test complete user workflows
- Test synchronization behavior
- Test mobile-server interactions

### Running Tests

**Server:**
```bash
cd server
python manage.py test
python manage.py test --coverage
```

**Mobile:**
```bash
cd mobile
flutter test
flutter test --coverage
```

**All Tests:**
```bash
./setup test
```

## Documentation

### Code Documentation

- Write docstrings for all public functions and classes
- Include parameter descriptions and return values
- Document complex algorithms and business logic
- Add inline comments for non-obvious code

### User Documentation

- Update wiki pages when adding features
- Update README files when changing setup procedures
- Add examples and usage instructions
- Document breaking changes

### API Documentation

- Document all new API endpoints
- Include request/response examples
- Document authentication requirements
- Update API reference documentation

## Pull Request Guidelines

### Before Submitting

- [ ] Code follows project coding standards
- [ ] All tests pass locally
- [ ] Code is properly formatted and linted
- [ ] Documentation is updated
- [ ] Commit messages follow the format
- [ ] Branch is up to date with upstream/main

### Pull Request Description

Include the following in your PR description:

1. **Summary**: Brief overview of changes
2. **Rationale**: Why these changes are needed
3. **Changes**: Detailed list of what changed
4. **Testing**: How the changes were tested
5. **Screenshots**: If UI changes are involved
6. **Related Issues**: Link to related issues

### Review Process

- Maintainers will review your PR
- Address review comments promptly
- Make requested changes in new commits (or amend existing commits)
- Keep discussions focused and constructive

## License and Copyright

### License Compliance

All contributions must comply with the GNU General Public License version 3 (GPLv3+). By contributing, you agree that your contributions will be licensed under GPLv3+.

### Copyright

- Contributions are copyrighted by their authors
- Copyright notices use "ExpoScholar contributors" for consistency
- Individual contributors are recognized in the `AUTHORS` file
- You retain copyright to your contributions while licensing them under GPLv3+

### Attribution

When your contribution is accepted:

- Your name will be added to the `AUTHORS` file (for significant contributions)
- Your commits will be preserved in the project history
- You will be credited in release notes for major contributions

## Types of Contributions

### Code Contributions

- **Bug Fixes**: Fix issues reported in the issue tracker
- **Features**: Implement new functionality (discuss in issues first)
- **Refactoring**: Improve code structure and maintainability
- **Performance**: Optimize code for better performance
- **Security**: Fix security vulnerabilities

### Documentation Contributions

- **Wiki Pages**: Improve or create wiki documentation
- **Code Comments**: Add or improve code documentation
- **Examples**: Add usage examples and tutorials
- **Translations**: Translate documentation (if applicable)

### Testing Contributions

- **Test Cases**: Add missing test coverage
- **Test Infrastructure**: Improve testing tools and frameworks
- **Bug Reports**: Report bugs with reproduction steps

### Infrastructure Contributions

- **Docker**: Improve containerization configurations
- **Kubernetes**: Enhance deployment manifests
- **CI/CD**: Improve continuous integration pipelines
- **Monitoring**: Add monitoring and alerting configurations

## Getting Help

### Questions and Discussions

- **GitHub Issues**: Use for bug reports and feature requests
- **Documentation**: Check wiki pages and README files
- **Code Review**: Ask questions in pull request comments

### Reporting Bugs

When reporting bugs, include:

1. **Description**: Clear description of the bug
2. **Steps to Reproduce**: Detailed steps to reproduce the issue
3. **Expected Behavior**: What should happen
4. **Actual Behavior**: What actually happens
5. **Environment**: OS, Python version, Flutter version, etc.
6. **Logs**: Relevant error messages and logs
7. **Screenshots**: If applicable

### Feature Requests

When requesting features, include:

1. **Use Case**: Why this feature is needed
2. **Proposed Solution**: How you envision it working
3. **Alternatives**: Other solutions you've considered
4. **Impact**: Who would benefit from this feature

## Code of Conduct

### Our Standards

- Be respectful and inclusive
- Welcome newcomers and help them learn
- Focus on constructive feedback
- Respect different viewpoints and experiences

### Unacceptable Behavior

- Harassment or discriminatory language
- Personal attacks or trolling
- Publishing others' private information
- Other conduct that could reasonably be considered inappropriate

## Recognition

Contributors are recognized in:

- **AUTHORS File**: Significant contributors are listed
- **Git History**: All contributors are visible in commit history
- **Release Notes**: Major contributions are mentioned in releases

## Additional Resources

- **GNU Coding Standards**: https://www.gnu.org/prep/standards/
- **PEP 8 (Python)**: https://pep8.org/
- **Flutter Style Guide**: https://flutter.dev/docs/development/ui/widgets-intro
- **Django Documentation**: https://docs.djangoproject.com/
- **Git Documentation**: https://git-scm.com/doc

Thank you for contributing to ExpoScholar!

---

*Last Updated: 2025-01-25*  
*ExpoScholar Version: v0.9.3-beta+3*


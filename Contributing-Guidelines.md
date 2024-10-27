# Contributing Guidelines

## Code Standards

### Swift Style Guide
- Use Swift's standard naming conventions
- Follow Apple's Swift API Design Guidelines
- Maintain consistent spacing and indentation
- Use clear, descriptive names

### Architecture
- Follow MVVM-C pattern
- Keep views lightweight
- Use protocols for abstractions
- Implement dependency injection

## Git Workflow

### Branches
- `main`: Production-ready code
- `develop`: Integration branch
- `feature/*`: New features
- `bugfix/*`: Bug fixes
- `hotfix/*`: Urgent production fixes

### Commit Messages
```
type(scope): description

[optional body]
[optional footer]
```
Types:
- feat: New feature
- fix: Bug fix
- refactor: Code change
- docs: Documentation
- test: Test addition/modification

## Pull Requests

### Requirements
1. Update tests
2. Update documentation
3. Follow code standards
4. Pass CI/CD checks
5. Complete code review

### Template
```markdown
## Description
[Description of changes]

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Unit tests added/updated
- [ ] UI tests added/updated
- [ ] Manual testing completed

## Screenshots
[If applicable]
```

## Documentation

### Required Updates
- Code documentation
- Wiki updates
- README changes
- API documentation
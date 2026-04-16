---
title: Development Standards
inclusion: always
---

# Development Standards

## Dependency Management
- Use latest stable versions of all libraries and dependencies
- Leverage Context7 MCP server to verify Flutter/Dart package compatibility before adding dependencies
- Justify each new dependency with clear business or technical value
- Prefer well-maintained packages with high pub.dev scores and active communities
- Document version constraints in `pubspec.yaml`
- Remove unused dependencies regularly — run `flutter pub deps` to audit
- Commit `pubspec.lock` to ensure consistent installations across environments
- For offline apps: verify packages do not make network calls at runtime

## Code Quality Standards
- Never create duplicate files with suffixes like `_fixed`, `_clean`, `_backup`, etc.
- Work iteratively on existing files
- Include relevant documentation links in code comments
- Follow language-specific conventions (Dart/Flutter for this project)
- Use meaningful variable and function names
- Keep functions small and focused on single responsibilities
- Implement proper error handling and logging
- Run `dart analyze` and `dart format` before committing

## File Management
- Maintain clean directory structures
- Use consistent naming conventions across the project
- Avoid temporary or backup files in version control
- Organize code logically by feature or domain
- Keep configuration files at appropriate levels (project vs user)

## Documentation Approach
- Maintain a single comprehensive README covering setup, build, and usage
- Use Context7 MCP server to pull up-to-date Flutter/Dart/Riverpod docs when needed
- Update documentation when upgrading dependencies
- Keep documentation close to relevant code
- Use inline comments for complex business logic (especially ML model integration)
- Document provider state shapes and data flow
- Include Flutter setup and build instructions (Android/iOS)

## Version Control Integration
- Commit frequently with meaningful messages
- Use feature branches for development
- Keep main branch deployable at all times
- Tag releases appropriately
- Use .gitignore to exclude generated files and secrets

## Quality Assurance
- Write tests for new functionality
- Run tests before committing changes
- Use linting and formatting tools consistently
- Perform code reviews for all changes
- Monitor code coverage and maintain high standards
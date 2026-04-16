---
title: Dart Best Practices
inclusion: always
---

# Dart Best Practices

## Code Style
- Follow the official [Dart style guide](https://dart.dev/guides/language/effective-dart/style)
- Use `dart format` to auto-format all code
- Use `dart analyze` and fix all warnings before committing
- Enable strict analysis in `analysis_options.yaml`:
  ```yaml
  include: package:flutter_lints/flutter.yaml
  analyzer:
    strong-mode:
      implicit-casts: false
      implicit-dynamic: false
  linter:
    rules:
      - always_declare_return_types
      - prefer_const_constructors
      - prefer_final_fields
      - avoid_dynamic_calls
  ```

## Type Safety
- Always declare return types for functions and methods
- Avoid `dynamic` — use generics or union types instead
- Use null safety features: `?`, `!`, `??`, `?.`, `late`
- Prefer `required` named parameters over positional for clarity
- Use `sealed` classes for exhaustive pattern matching (Dart 3+)

## Immutability
- Use `final` for all fields that don't change
- Use `const` for compile-time constants
- Use `freezed` for immutable data classes with `copyWith`, `==`, and `toString`
- Avoid mutating collections — use spread operators or `List.of()` to create new ones

## Error Handling
- Use typed exceptions — create domain-specific exception classes
- Use `Result<T, E>` pattern for operations that can fail predictably
- Avoid bare `catch (e)` — always specify the exception type
- Use `try/catch` at the boundary (UI layer), not deep in business logic

## Async/Await
- Always `await` futures — never fire-and-forget unless intentional
- Use `Future.wait` for parallel async operations
- Handle `CancellationException` for long-running operations
- Use `Stream` for continuous data (camera frames, sensor readings)

## Collections
- Prefer collection literals over constructors: `[]` over `List()`
- Use `where`, `map`, `fold`, `any`, `every` for functional collection operations
- Use `const []` for empty constant collections
- Avoid `List.forEach` when you need to `await` inside — use a regular `for` loop

## Naming Conventions
- `UpperCamelCase` for classes, enums, typedefs, extensions
- `lowerCamelCase` for variables, functions, parameters
- `_lowerCamelCase` for private members
- `SCREAMING_SNAKE_CASE` for constants defined with `const`
- File names use `snake_case.dart`

## Dependency Management (pubspec.yaml)
- Pin exact versions for stability: `some_package: 1.2.3`
- Use `^` only for packages you actively track: `some_package: ^1.2.3`
- Run `flutter pub outdated` regularly to check for updates
- Remove unused dependencies — keep `pubspec.yaml` clean
- Separate `dependencies` from `dev_dependencies` correctly

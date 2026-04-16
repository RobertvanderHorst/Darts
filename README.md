# Darts

A Flutter darts scoring app built with Riverpod for state management.

## Tech Stack

| Concern | Package |
|---|---|
| State management | `flutter_riverpod` + `riverpod_annotation` |
| Navigation | `go_router` |
| Immutable state | `freezed` |
| Code generation | `build_runner` + `riverpod_generator` |

## Getting Started

### Prerequisites

- Flutter 3.41+ / Dart 3.11+
- Run `flutter pub get` to install dependencies

### Code Generation

Riverpod and Freezed use code generation. Run once:

```bash
dart run build_runner build --delete-conflicting-outputs
```

Or watch for changes during development:

```bash
dart run build_runner watch --delete-conflicting-outputs
```

### Running the App

```bash
flutter run
```

### Running Tests

```bash
flutter test --reporter compact
```

## Project Structure

```
lib/
  core/
    router/       # GoRouter setup (app_router.dart)
    theme/        # AppTheme
    widgets/      # Shared reusable widgets
  features/
    home/
      data/       # Repositories, data sources
      domain/     # Models, use cases
      presentation/
        screens/  # Screen widgets
        providers/ # Riverpod providers
test/
  features/       # Mirrors lib/features structure
assets/
  images/
```

## Development Notes

- All providers use `@riverpod` annotation — run build_runner after changes
- Generated files (`*.g.dart`, `*.freezed.dart`) are committed to version control
- Use `ref.watch` in `build()`, `ref.read` in callbacks

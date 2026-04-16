---
title: Flutter Best Practices
inclusion: always
---

# Flutter Best Practices

## Project Structure
- Follow feature-first folder structure: `lib/features/{feature_name}/`
- Each feature contains: `data/`, `domain/`, `presentation/` layers
- Shared code lives in `lib/core/` (utils, constants, theme, widgets)
- Assets in `assets/` with sub-folders: `images/`, `models/` (ML models), `fonts/`
- Tests mirror the `lib/` structure under `test/`

## Dart Code Style
- Use `dart format` and `dart analyze` consistently
- Prefer `const` constructors wherever possible for performance
- Use named parameters for clarity in widget constructors
- Keep widgets small and focused — extract sub-widgets aggressively
- Use `final` for all fields that don't change after initialization
- Avoid `dynamic` — use proper types or generics

## Widgets
- Prefer `StatelessWidget` over `StatefulWidget` when state is managed externally (Riverpod)
- Use `const` widgets to prevent unnecessary rebuilds
- Extract reusable widgets into `lib/core/widgets/`
- Use `Theme.of(context)` for consistent styling — avoid hardcoded colors/sizes
- Implement proper `key` usage for list items and dynamic widget trees

## Navigation
- Use `go_router` for declarative routing
- Define all routes in a central `AppRouter` class
- Use named routes for type-safe navigation

## Assets and Offline Support
- Bundle all required assets (ML models, images) in the app — no runtime downloads
- Declare all assets in `pubspec.yaml` under `flutter.assets`
- Use `rootBundle` to load bundled assets at runtime
- Test offline behavior explicitly — no network calls should be required

## Performance
- Use `ListView.builder` / `GridView.builder` for long lists
- Avoid rebuilding large widget trees — use `select` on Riverpod providers
- Profile with Flutter DevTools before optimizing
- Use `RepaintBoundary` to isolate expensive paint operations
- Compress and resize images appropriately for mobile

## Error Handling
- Use `AsyncValue` from Riverpod for loading/error/data states
- Show user-friendly error messages — never expose stack traces in UI
- Handle camera/permission errors gracefully with fallback UI
- Log errors with context for debugging

## Testing
- Write widget tests for all screens
- Write unit tests for all business logic (providers, use cases)
- Use `flutter_test` and `mocktail` for mocking
- Run tests with: `flutter test --reporter compact`
- Integration tests for critical user flows

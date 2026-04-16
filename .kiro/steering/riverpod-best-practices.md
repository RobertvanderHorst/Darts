---
title: Riverpod Best Practices
inclusion: always
---

# Riverpod Best Practices

## Provider Types — When to Use Each
- `Provider` — synchronous, read-only values (constants, computed values)
- `StateProvider` — simple state that can be set directly (toggles, counters)
- `StateNotifierProvider` — complex state with business logic (use `StateNotifier`)
- `NotifierProvider` — preferred modern alternative to `StateNotifierProvider` (Riverpod 2.x)
- `AsyncNotifierProvider` — async state with loading/error handling (Riverpod 2.x)
- `FutureProvider` — one-shot async data (app init, config loading)
- `StreamProvider` — reactive streams (sensor data, camera frames)

## Code Generation
- Use `riverpod_annotation` and `@riverpod` / `@Riverpod(keepAlive: true)` annotations
- Run `dart run build_runner watch` during development
- Generated files (`*.g.dart`) should be committed to version control
- Keep provider definitions in the same file as the notifier class

## Provider Organization
- Co-locate providers with the feature they belong to
- Place shared/global providers in `lib/core/providers/`
- Use `ref.watch` in build methods, `ref.read` in callbacks/event handlers
- Never use `ref.read` inside `build()` — always `ref.watch`

## State Management Patterns
- Keep state immutable — use `copyWith` or `freezed` for state classes
- Use `freezed` for complex state objects with union types
- Separate UI state from domain state
- Use `AsyncValue.guard` to wrap async operations safely

## Dependency Injection
- Pass dependencies through provider `ref` — avoid global singletons
- Override providers in tests using `ProviderContainer` with `overrides`
- Use `family` modifier for parameterized providers

## Performance
- Use `ref.watch(provider.select(...))` to listen to only part of state
- Use `keepAlive: true` sparingly — only for truly global, long-lived state
- Dispose providers that are no longer needed (default behavior for scoped providers)
- Avoid creating providers inside widget `build` methods

## Testing
- Use `ProviderContainer` for unit testing providers without Flutter
- Use `ProviderScope` with `overrides` for widget testing
- Test `AsyncValue` states: loading, data, and error cases
- Use `mocktail` to mock repository/service dependencies

## Example Provider Structure
```dart
// lib/features/scoring/presentation/providers/score_provider.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';

part 'score_provider.g.dart';

@riverpod
class ScoreNotifier extends _$ScoreNotifier {
  @override
  ScoreState build() => const ScoreState.initial();

  void updateScore(DetectionResult result) {
    state = state.copyWith(/* ... */);
  }
}
```

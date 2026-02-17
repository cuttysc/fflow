# CLAUDE.md - Radiance App (fflow)

## Project Overview

Radiance is a luxury wellness mobile application built with Flutter. It uses Google ML Kit (Face Mesh) for facial reflexology features, with a strong emphasis on user privacy through on-device processing and encrypted data storage.

## Tech Stack

- **Framework:** Flutter (Dart)
- **AI/ML:** Google ML Kit — Face Mesh for reflexology mapping
- **Security:** `flutter_secure_storage` for PII; all sensitive data encrypted at rest
- **State Management:** TBD (Riverpod or Bloc recommended for Clean Architecture)

## Architecture

### Clean Architecture (Feature-based)

```
lib/
├── core/                     # Shared utilities, themes, constants, error handling
│   ├── constants/
│   ├── error/
│   ├── theme/
│   ├── usecases/
│   └── utils/
├── features/
│   └── <feature_name>/
│       ├── data/
│       │   ├── datasources/  # Remote and local data sources
│       │   ├── models/       # Data models (serialization layer)
│       │   └── repositories/ # Repository implementations
│       ├── domain/
│       │   ├── entities/     # Business objects
│       │   ├── repositories/ # Repository contracts (abstract)
│       │   └── usecases/     # Business logic
│       └── presentation/
│           ├── pages/        # Full-screen widgets
│           ├── widgets/      # Feature-specific widgets
│           └── bloc/         # or providers/ — state management
├── injection_container.dart  # Dependency injection setup
└── main.dart
```

### Layer Rules

- **Domain** has zero dependencies on other layers or external packages.
- **Data** implements domain contracts; depends only on domain.
- **Presentation** depends on domain (usecases/entities); never imports data layer directly.
- Dependencies flow inward: presentation -> domain <- data.

## Brand & Design

- **Aesthetic:** Luxury, wellness, high-end but obtainable
- **Primary palette:** Creams, Golds (`#D4AF37`), minimalist whites
- **Design system:** Follow Apple Human Interface Guidelines
- **Typography:** Clean, elegant, generous whitespace
- **Animations:** Subtle, smooth transitions that reinforce the premium feel

## Development Standards

### Code Style

- Follow [Effective Dart](https://dart.dev/effective-dart) guidelines
- Use `analysis_options.yaml` with strict lint rules (recommended: `flutter_lints` or `very_good_analysis`)
- Maximum line length: 80 characters
- Use trailing commas for better formatting and diffs
- Prefer `const` constructors wherever possible

### Naming Conventions

- **Files:** `snake_case.dart`
- **Classes:** `PascalCase`
- **Variables/functions:** `camelCase`
- **Constants:** `camelCase` (Dart convention, not SCREAMING_CASE)
- **Feature directories:** `snake_case` matching the feature name

### Privacy & Security

- **On-device processing is mandatory** for all facial data — never send raw facial mesh data to remote servers
- Encrypt all PII at rest using `flutter_secure_storage`
- No analytics or telemetry should capture facial data or biometric identifiers
- Follow platform-specific privacy guidelines (App Tracking Transparency on iOS)

### Testing

- Unit tests for all usecases and repository implementations
- Widget tests for presentation layer components
- Integration tests for critical user flows
- Test files mirror source structure under `test/`
- Target meaningful coverage on business logic (domain and data layers)

```bash
# Run all tests
flutter test

# Run tests with coverage
flutter test --coverage

# Run a specific test file
flutter test test/features/<feature>/domain/usecases/<usecase>_test.dart
```

### Build & Run

```bash
# Get dependencies
flutter pub get

# Run code generation (if using freezed/json_serializable)
dart run build_runner build --delete-conflicting-outputs

# Run the app (debug)
flutter run

# Build release APK
flutter build apk --release

# Build release iOS
flutter build ios --release

# Analyze code
flutter analyze

# Format code
dart format .
```

### Git Conventions

- **Branch naming:** `feature/<name>`, `fix/<name>`, `chore/<name>`
- **Commit messages:** Use imperative mood, concise summary line
  - `feat: add face mesh scanning page`
  - `fix: correct gold color hex in theme`
  - `chore: update dependencies`
- Keep commits atomic — one logical change per commit

## Key Dependencies (Expected)

| Package | Purpose |
|---------|---------|
| `google_mlkit_face_mesh_detection` | Facial reflexology mapping |
| `flutter_secure_storage` | Encrypted PII storage |
| `get_it` / `injectable` | Dependency injection |
| `dartz` / `fpdart` | Functional error handling (Either type) |
| `equatable` | Value equality for entities |
| `freezed` + `json_serializable` | Immutable models and serialization |
| `bloc` / `flutter_bloc` or `riverpod` | State management |
| `camera` | Camera access for face scanning |
| `go_router` | Declarative routing |

## AI Assistant Guidelines

- Always follow Clean Architecture boundaries — do not let presentation import from data.
- When creating a new feature, scaffold all three layers (data, domain, presentation) together.
- Prefer creating usecases as individual classes with a single `call()` method.
- Never store or log raw facial mesh data outside the device.
- When writing UI code, use the brand color palette and maintain the luxury aesthetic.
- Always run `flutter analyze` before considering work complete.
- Write tests alongside implementation — not as an afterthought.

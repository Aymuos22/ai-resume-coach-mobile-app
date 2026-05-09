# AI Resume Analyzer & Career Coach Mobile App

Flutter mobile client for the Spring Boot backend documented in `../Backend/API_README.md`.

## Flutter Version

Use the latest stable Flutter SDK with Dart 3.4 or newer.

## Setup

```bash
flutter pub get
flutter analyze
flutter test
```

## Backend URL Configuration

The app uses environment-based configuration via Dart defines:

```bash
flutter run --dart-define=APP_ENV=dev --dart-define=API_BASE_URL=http://10.0.2.2:8080
```

Defaults:

- Android emulator: `http://10.0.2.2:8080`
- iOS simulator: `http://localhost:8080`
- Web/debug desktop fallback: `http://localhost:8080`
- Staging/prod deployed backend: `https://ai-resume-coach-ohc4.onrender.com`

Supported `APP_ENV` values are `dev`, `staging`, and `prod`. Do not put production secrets in Dart defines or source control.

## Run

```bash
flutter run
```

For Android emulator against a local backend:

```bash
flutter run --dart-define=APP_ENV=dev --dart-define=API_BASE_URL=http://10.0.2.2:8080
```

For iOS simulator:

```bash
flutter run --dart-define=APP_ENV=dev --dart-define=API_BASE_URL=http://localhost:8080
```

Against the deployed Render backend:

```bash
flutter run --dart-define=APP_ENV=staging
```

## Build APK

```bash
flutter build apk --release --dart-define=APP_ENV=prod
```

## Features

- JWT auth with register, login, session restore, current user, logout, secure token storage
- Dio API client with bearer token attachment, timeout handling, safe debug logging, typed backend errors, multipart upload, and 401 logout
- Dashboard with score cards, recent analysis, and quick actions
- Resume upload, list, detail, delete, parsed preview, and score display
- Job description create, list, search/filter, and delete
- Resume-only and resume-vs-JD analysis flow with detailed result screen
- AI coach sessions and markdown chat messages
- Resume rewrite for section, bullet, and full resume with copy support
- Interview prep generation grouped by technical, project, behavioral, and system design questions
- Settings with profile, theme toggle, API config display, and logout

## Backend Dependency

The client request and response models follow `../Backend/API_README.md`, including the shared API error envelope:

```json
{
  "message": "Invalid credentials",
  "fieldErrors": {
    "email": "must not be blank"
  }
}
```

The app displays `message` for general failures and maps `fieldErrors` into form-level validation messages.

## Notes

This repository was scaffolded in an environment where `flutter` and `dart` were not available on `PATH`, so the Flutter commands above must be run after installing or exposing the Flutter SDK.

# ai-resume-coach-mobile-app

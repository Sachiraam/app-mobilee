# Datacheck Implementation Plan

## Goal

Build **Datacheck**, an educational personal data sharing checklist app in Flutter that helps everyday users understand where and how they share personal information, assess their sharing habits, and complete prioritized privacy follow-up actions.

When opened, users sign in through a clean Material 3 auth flow (light + dark theme) and land on a dashboard showing their latest risk/readiness score, top follow-up actions, and bottom navigation across core checklist workflows.

> **Educational notice:** Datacheck provides general privacy-awareness guidance, not legal or professional security advice.

---

## Screens & Bottom Navigation

### Auth Flow (unauthenticated)
- **Login** *(reuse existing)*: email/password sign-in, password visibility toggle, inline validation, error/warning banners.
- **Sign Up** *(reuse existing; fix post-signup pop race)*: optional display name, email, password, confirm password.
- **Reset Password** *(reuse existing)*: pre-filled email, Firebase reset link request, success/error feedback.

### Main App Shell (authenticated — 4 bottom-nav tabs)
- **Home (Dashboard)**: greeting with signed-in user label, sign-out button, readiness score card, counts by priority (High / Medium / Low), and quick-start action to run or resume an assessment.
- **Assess**: guided personal data sharing checklist grouped by category (e.g., Accounts & Logins, Social & Public Profiles, Apps & Permissions, Financial & Shopping, Location & Device, Backups & Sharing), with plain-language educational "why it matters" notes and simple status responses (`Yes` / `No` / `Unsure` or `Shared` / `Protected` / `Not sure`).
- **Follow-Up**: prioritized action list auto-generated from risky or unsure answers, sorted High → Medium → Low, filterable by priority/status, with mark-done toggles and educational remediation steps.
- **History / Profile**: past completed assessments (date, score, summary) plus user account info, theme toggle (system / light / dark), privacy notice, **Export/Delete my data**, and sign-out.

*(Bottom navigation labels: `Home` · `Assess` · `Follow-Up` · `History`)*

---

## Firebase Auth & Cloud Firestore

### Firebase Authentication (reusing existing foundation)
- Keep `AuthService` abstraction, `FirebaseAuthService`, `UnconfiguredAuthService`, `AuthUser`, `AuthValidators`, `AuthScaffold`, `AuthStatusBanner`, and `initializeFirebase()`.
- Run `flutter pub get` to lock `firebase_core` and `firebase_auth`, then `flutterfire configure` to generate `lib/firebase_options.dart`, `android/app/google-services.json`, and Gradle plugin config.
- Keep `UnconfiguredAuthService` fallback so UI/tests run cleanly before Firebase credentials are configured.
- Fix `LoginScreen._openSignUp` pop edge case so `SignUpScreen` closes cleanly even if `authStateChanges` fires before `onAuthenticated`.

### Cloud Firestore Schema (per-user isolation)
Add `cloud_firestore` dependency and store only checklist metadata and answers—never raw personal secrets:

- `users/{uid}`: `displayName`, `themeMode`, `createdAt`, `updatedAt`
- `users/{uid}/assessments/{assessmentId}`:
  - `createdAt`, `completedAt`, `score`, `riskLevel` (`low` / `moderate` / `high`)
  - `answers`: map of `questionId -> status` (`yes` / `no` / `unsure`)
  - `categoryScores`: summary map by category
- `users/{uid}/followUps/{itemId}`:
  - `questionId`, `assessmentId`, `category`, `title`, `actionSteps`
  - `priority` (`high` / `medium` / `low`), `status` (`open` / `done`), `updatedAt`

### Offline-First Approach
- Enable Firestore offline persistence where supported (and cache lightweight preferences such as `themeMode` in `shared_preferences`).
- Provide a `ChecklistRepository` interface with a `FirestoreChecklistRepository` implementation and an in-memory/fake implementation for widget tests and unconfigured local previews.

---

## Privacy Protections & Security Controls

- **Data minimization:** Store only checklist selections, priority statuses, scores, and timestamps. Never prompt for or store SSNs, government IDs, passwords, banking numbers, home addresses, or uploaded personal documents.
- **Strict Firestore security rules:** Deny all access by default; allow `read`/`write` under `users/{uid}/**` only when `request.auth != null && request.auth.uid == uid`, plus basic schema/type checks on write.
- **User control & deletion:** Include an in-app **Delete all my data** action (removes user Firestore docs and local prefs) and **Delete account** option (re-authenticate + delete auth user).
- **No third-party tracking:** No ad SDKs, analytics trackers, or silent data sharing. Keep `INTERNET` permission scoped to Firebase Auth/Firestore calls.
- **Safe logging & errors:** Never log user emails, passwords, tokens, or raw answers in console output; map auth/Firestore errors to plain-language messages.
- **Clear educational disclaimer:** Prominently note inside the app and on the assessment screen that responses stay tied to the user's private account and recommendations are educational checklists, not legal advice.

---

## Theme & Folder Structure (`Source-Code/lib/`)

Reuse `AppTheme` (Material 3, light + dark, teal seed `0xFF177B86`) and keep feature folders clean:

```text
lib/
  main.dart                    # Firebase init, repository wiring, runApp
  app.dart                     # DatacheckApp, AuthGate, 4-tab shell, theme state
  theme/app_theme.dart         # Material 3 light & dark themes (reuse)
  models/
    auth_user.dart             # (reuse)
    checklist_question.dart    # Question, category, weight, educational tip
    assessment.dart            # Assessment record, scores, serialization
    follow_up_item.dart        # Priority, status, actionable guidance
  data/
    checklist_catalog.dart     # Curated educational personal data sharing questions
  services/
    auth_service.dart          # (reuse)
    firebase_init.dart         # (reuse)
    checklist_repository.dart  # Interface + Firestore + local fallback/preferences
  utils/
    auth_validators.dart       # (reuse)
    assessment_scorer.dart     # Risk scoring & prioritized follow-up generator
  widgets/
    auth_scaffold.dart         # (reuse)
    auth_error_banner.dart     # (reuse)
    priority_badge.dart        # High / Medium / Low chip
    score_summary_card.dart    # Dashboard & assessment score display
  screens/
    login_screen.dart          # (reuse + fix sign-up pop edge case)
    signup_screen.dart         # (reuse)
    reset_password_screen.dart # (reuse)
    dashboard_screen.dart      # Replace rainwater hero with Datacheck summary
    assessment_screen.dart     # Replaces calculator_screen.dart
    follow_up_screen.dart      # Prioritized checklist actions
    history_screen.dart        # Past assessments, theme toggle, privacy & delete controls
```

*(Also rename legacy `rainwater_calculator` branding in `pubspec.yaml`, test imports, Android `applicationId`/`namespace`/`label`/`MainActivity.kt`, and web `index.html`/`manifest.json`.)*

---

## Milestones

| Milestone | Deliverable | Screenshot |
|---|---|---|
| **M1 — Foundation & Rebrand** | Lock `firebase_core`/`firebase_auth`, add `cloud_firestore`, rename app/package branding to `datacheck`, fix sign-up pop edge case, update `app.dart` nav shell (`Home`, `Assess`, `Follow-Up`, `History`) and `DashboardScreen` header/placeholder. | `assets/screenshots/01-auth-shell.png` |
| **M2 — Checklist Catalog & Assessment Engine** | Build `checklist_question.dart`, curated educational `checklist_catalog.dart`, `assessment_scorer.dart` (risk scoring + priority mapping), and unit tests. | `assets/screenshots/02-assessment-model.png` *(or first Assess UI)* |
| **M3 — Assessment Flow Screen** | Implement interactive `assessment_screen.dart` with category grouping, educational "why it matters" hints, progress bar, validation, and live score summary. | `assets/screenshots/03-assess.png` |
| **M4 — Prioritized Follow-Up & Dashboard** | Implement `follow_up_screen.dart` (High/Medium/Low sorting, filters, mark-done toggles) and upgrade `dashboard_screen.dart` with score card, priority counts, and quick CTA. | `assets/screenshots/04-follow-up.png` |
| **M5 — Firestore Sync & Privacy Controls** | Add `ChecklistRepository` + `FirestoreChecklistRepository`, offline caching, `firestore.rules`, `history_screen.dart` (past assessments, theme switcher, privacy notice, delete data/account). | `assets/screenshots/05-history-privacy.png` |
| **M6 — Polish, Tests & Release Prep** | Complete test coverage, verify light/dark + wide layouts, run `flutter analyze`, `flutter test`, and release APK/AAB builds (after Firebase config is added). | `assets/screenshots/06-dashboard-final.png` |

---

## Verification & Testing Plan

Run `flutter analyze` and `flutter test` at every milestone (once Flutter SDK is available on PATH).

- **Unit tests:**
  - `assessment_scorer_test.dart`: score calculation, risk band thresholds, High/Medium/Low follow-up generation, edge cases (all safe, all risky, all unsure).
  - `auth_validators_test.dart`: email, password length, confirm-password matching.
  - `auth_error_mapping_test.dart`: `FirebaseAuthService.mapFirebaseErrorCode` user-friendly messages.
  - Model serialization (`toMap` / `fromMap`) for `Assessment` and `FollowUpItem`.
- **Widget tests:**
  - Existing `login_screen_test.dart` (6 tests) + `widget_test.dart` (2 tests), updated to `package:datacheck/...`.
  - Add `signup_screen_test.dart` & `reset_password_screen_test.dart` (validation, mismatch, success/error banners).
  - Add `assessment_screen_test.dart` (answering items, progress updates, completing assessment).
  - Add `follow_up_screen_test.dart` (priority ordering, filter chips, toggling done state).
  - Add `navigation_test.dart` (switching across all 4 bottom-nav tabs + theme toggle).
- **Security & privacy checks:**
  - Firestore rules review ensuring `request.auth.uid == userId` isolation and deny-by-default fallback.
  - Manual check confirming no PII-collecting fields exist and delete-data flow clears user records.
- **Release builds (M6):**
  - `flutter build apk --release` and `flutter build appbundle --release`.

---

## Risks & Open Questions

1. **Tooling missing on PATH:** `flutter` and `adb` are currently not recognized on PATH, so `pub get`, `analyze`, `test`, and builds are blocked until Flutter SDK is installed/configured.
2. **Firebase project setup:** `lib/firebase_options.dart`, `android/app/google-services.json`, and the Google Services Gradle plugin are not yet present (`flutterfire configure` needed). Note `firebase_core: ^5.3.0` and `firebase_auth: ^7.1.0` are also not yet resolved in `pubspec.lock`.
3. **Package rename scope:** Renaming `rainwater_calculator` → `datacheck` (and `com.example.rainwater_calculator` → final application ID) should be done carefully in M1 before configuring Firebase so `google-services.json` matches the final Android package name.
4. **Release signing:** `android/app/build.gradle.kts` currently uses debug signing for release builds; a real keystore is needed before store distribution.
5. **Open question:** Should users be able to preview a sample/demo checklist without signing in, or strictly require login first (current `AuthGate` behavior)?

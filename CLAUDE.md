# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Common Commands

### Build and Development
- `./gradlew build` - Build the entire project
- `./gradlew assembleDebug` - Build debug APK
- `./gradlew assembleRelease` - Build release APK
- `./gradlew installDebug` - Build and install debug APK on connected device/emulator

### Testing
- `./gradlew test` - Run unit tests
- `./gradlew testDebugUnitTest` - Run debug unit tests specifically
- `./gradlew connectedAndroidTest` - Run instrumented tests on connected device/emulator
- `./gradlew testDebugUnitTest --tests "*.ExampleUnitTest"` - Run specific unit test

### Code Quality
- `./gradlew lint` - Run Android lint checks
- `./gradlew lintDebug` - Run lint on debug variant

## Architecture

This is an Android application built with:
- **Kotlin** as the primary language
- **Jetpack Compose** for modern declarative UI
- **Material Design 3** for UI components and theming
- **Single Activity Architecture** with MainActivity as the entry point

### Key Structure
- Package: `com.capricallctx.playaphotobooth`
- Main Activity: `MainActivity.kt` - Single activity hosting Compose UI
- Theme: Custom `PlayaPhotoboothTheme` in `ui.theme` package
- Target SDK: 37, Min SDK: 24

### Build Configuration
- Uses Gradle Version Catalogs (`libs.versions.toml`) for dependency management
- Kotlin target: JVM 11
- Compose BOM manages all Compose library versions
- ProGuard configured for release builds (currently disabled)

The project follows standard Android project structure with separate source sets for main code, unit tests, and instrumented tests.

## GitHub Actions & Deployment

### Workflows
- **android.yml** - CI/testing pipeline that builds APKs + AABs and uploads artifacts
- **auto-release.yml** - Production pipeline that creates GitHub releases and deploys to Google Play Store

### Required GitHub Secrets
The following secrets must be configured in GitHub repository settings for automated deployment:

#### Android Signing
- `KEYSTORE_BASE64` - Base64 encoded Android keystore file
- `KEY_ALIAS` - Signing key alias
- `KEY_PASSWORD` - Key password
- `KEYSTORE_PASSWORD` - Keystore password

#### Google Play Store Integration
- `PLAY_STORE_SERVICE_ACCOUNT_JSON` - Google Play Console service account JSON key

### Deployment Strategy
- **Push to main branch** → Triggers auto-release workflow
- **Builds signed AAB** → Uploads to Google Play Store internal track as draft
- **Creates GitHub release** → With comprehensive release notes and AAB download
- **Manual promotion required** → Draft releases must be manually promoted in Play Console

## CI / Release Notes

- Play Store auto-upload (`auto-release.yml`, internal track) needs the Android
  Publisher API enabled on the GCP project behind `PLAY_STORE_SERVICE_ACCOUNT_JSON`,
  and the app's *first* release must be uploaded manually through the Play Console
  web UI (as an AAB, not APK) before the API can push further releases - it can't
  bootstrap an app's first release. See the same issue documented in the CampCrap
  repo's CLAUDE.md (fixed there 2026-07-23) if this fails with "The caller does
  not have permission" or "has not been used in project ... or it is disabled".
- If that upload step fails, it won't fail the workflow (`continue-on-error:
  true`) - check the job summary's "Play Store Status" section instead of
  trusting the green checkmark.
- `versionCode`/`versionName` are already correctly wired from `GITHUB_RUN_NUMBER`
  via `getVersionCode()`/`getVersionName()` in `app/build.gradle.kts` - unlike
  CampCrap, this repo never had the "every build ships as versionCode 1" bug.
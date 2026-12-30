# JARVIS — iPhone starter

A native SwiftUI starter for an iPhone voice assistant.

## Included

- Dark sci-fi-inspired SwiftUI interface.
- Explicit microphone and speech-recognition permission requests.
- Speech-to-text using Apple's Speech framework.
- Spoken replies using AVSpeechSynthesizer.
- A basic App Intent integration point for Shortcuts.
- GitHub Actions workflow that builds the app for the iOS Simulator on a hosted macOS runner.
- No background microphone recording, hidden monitoring, or unrestricted device access.

## Current status

This is a starter scaffold, not a finished AI assistant. The chat response is currently a local placeholder. It does not control other apps, read private messages, or access all phone data. The cloud workflow checks that the project compiles for the simulator; it does not create a signed, installable IPA.

## Build locally

1. Use a Mac with Xcode installed.
2. Install XcodeGen: `brew install xcodegen`.
3. Run `xcodegen generate` in this folder.
4. Open `JARVIS.xcodeproj` in Xcode.
5. Select the JARVIS target > Signing & Capabilities and choose your own Apple development team.
6. Change `com.example.jarvis` in `project.yml` to a unique bundle identifier.
7. Select your iPhone and press Run.

## GitHub cloud build

The workflow at `.github/workflows/ios-build.yml` runs on GitHub-hosted macOS whenever code is pushed to `main`/`master`, on pull requests, or when manually started. It builds for the iOS Simulator without code signing. View results in the repository's **Actions** tab.

A signed device build / IPA is a separate step and requires Apple signing certificates, a provisioning profile, and appropriate Apple developer account access. Never put credentials or signing files in the repository. Use GitHub Actions encrypted secrets only after understanding the signing setup and getting the account owner's permission.

## Privacy and iOS limitations

- Ask only for permissions needed for a feature.
- Keep voice capture user-initiated and visibly indicated.
- Do not request Contacts, Photos, Calendar, or other access until a feature actually needs it.
- Require confirmation before actions that send messages, delete data, or make purchases.
- Store credentials in Keychain; never commit secrets to GitHub.
- iOS does not allow third-party apps unrestricted access to the phone or other apps. Use supported APIs, App Intents, and Shortcuts with user authorization.

## Planned development stages

1. Add a secure AI service connection (never embed a private API key in the app).
2. Add a permission and privacy dashboard.
3. Add specific App Intents for user-approved tasks, such as creating reminders.
4. Add command history and user-controlled local preferences.
5. Add tests and review dependencies/licenses before distribution.

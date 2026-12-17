# XAUUSD Smart SMC Pro — Android build project

This project has a valid Android Gradle layout and GitHub Actions workflow.
It builds a debug APK without requiring Android Studio on your computer.

## Important: restore your existing dashboard HTML
The GitHub repository's original `index.html` is currently at the repository root.
Copy that existing file over:
`app/src/main/assets/index.html`

The included HTML is only a starter placeholder. Replacing it with your existing dashboard preserves your SMC interface and analysis logic.

## GitHub upload
Upload the contents of this folder (including hidden `.github`) to the repository root.
Choose to replace existing files when GitHub asks. Remove old misplaced root files
`AndroidManifest.xml` and `MainActivity.java` only after the new copies are present
inside `app/src/main/`.

## Build
Open GitHub → Actions → Build Android APK. The workflow runs on push and can also
be started with Run workflow. Download `XAUUSD-Smart-SMC-debug-apk` from Artifacts.

Market data and signal limitations remain as described in the app's own disclaimer.
This app does not place trades.

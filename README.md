# PLMS Android Wrapper

This Android project wraps the existing deployed PLMS Google Apps Script Web App in an Android WebView.

## Existing backend

The app loads the deployed `/exec` URL configured in:
`app/src/main/java/com/plms/app/MainActivity.kt`

The Apps Script project and Google Sheets database are not copied or modified by this Android wrapper.

## Build APK with GitHub Actions

1. Upload the contents of this project to the root of a GitHub repository (not just this ZIP).
2. Commit the files to the `main` branch.
3. Open the repository's **Actions** tab.
4. Select **Build PLMS APK** and run the workflow, or wait for the automatic build after pushing to `main`.
5. Open the completed workflow run and download the `PLMS-debug-apk` artifact.
6. Extract the artifact ZIP and install `app-debug.apk` on Android.

## Important deployment/authentication notes

- The phone needs internet access because the app loads the hosted Apps Script Web App.
- The Apps Script deployment must be accessible to the intended account/users.
- Google sign-in and OAuth flows may be blocked inside embedded WebViews. If this deployment requires interactive Google sign-in, test that flow before relying on the APK. A deployment configured to execute as the owner and accessible to the intended audience may avoid an interactive sign-in screen, depending on the app's data/security requirements.
- Do not make a personal PLMS deployment public merely to make the wrapper work.
- This project creates a debug APK for personal testing. A distributable release APK should be signed with a securely stored signing key.

VEYRA Android app project

This is an Android WebView app package containing the latest VEYRA website file.
It requests Android 13+ notification permission when the app first opens.

IMPORTANT ABOUT PUSH NOTIFICATIONS:
The Android permission only allows the app to show notifications. Real remote push alerts (friend requests/messages while the app is closed) still require Firebase Cloud Messaging (FCM), a Firebase Android app configuration file (google-services.json), and server-side event sending. Those credentials are not present in the supplied website project, so this starter project does not pretend remote push is already configured.

BUILD APK ON GITHUB:
1. Create/open a GitHub repository for this project and upload all files/folders from this ZIP (keep .github/workflows/build-apk.yml).
2. Open the repository's Actions tab.
3. Select "Build VEYRA APK" and tap "Run workflow" (or push to main).
4. When complete, open the workflow run and download the "VEYRA-Android-APK" artifact.
5. Extract the artifact ZIP and install app-debug.apk on your Android phone. If Android asks, allow installation from that source.

App ID: com.veyra.app
Minimum Android: 6.0 (API 23)
Target SDK: 35

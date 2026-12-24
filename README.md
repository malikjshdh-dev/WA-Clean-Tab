# WA Clean Tab

Prototype Android app that attempts to cover WhatsApp's Updates tab with a blank overlay using an Accessibility Service.

## Important limitations
- This is a prototype, not a guaranteed working blocker.
- WhatsApp is proprietary and changes its accessibility tree between app versions and languages.
- The current detector looks for common labels such as `Updates`, `Pembaruan`, and `Status`. It may mistake other screens for Updates or fail to detect the tab.
- Accessibility and overlay permissions are powerful. This app processes the visible accessibility labels locally and does not send them anywhere.
- No root and no modification of the official WhatsApp APK are required.

## Build
Open this folder in Android Studio, allow Gradle sync, then Build > Build APK(s).

Requirements: JDK 17, Android Gradle Plugin 8.7.3, compile SDK 35.

## Install and test
1. Install the APK on the Android 12 device.
2. Open WA Clean Tab.
3. Grant "Display over other apps".
4. Enable "WA Clean Tab detector" under Android Accessibility settings.
5. Open WhatsApp and tap Updates.
6. If the blank overlay appears on the wrong tab or does not appear, the detector needs calibration for that WhatsApp version and language.

## GitHub Actions
A workflow is included at `.github/workflows/android.yml` to build a debug APK when pushed to GitHub.

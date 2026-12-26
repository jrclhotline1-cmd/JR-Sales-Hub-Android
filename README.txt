JR SALES HUB - ANDROID APK PROJECT

This project wraps your supplied JR_Sales_Hub.html in an Android WebView app.
It includes Android file-picker support for Excel uploads and download handling.

BUILD APK USING GITHUB (no Android Studio required):
1. Create a new GitHub repository.
2. Upload all files/folders from this project ZIP to the repository root.
3. Open the repository's Actions tab.
4. Select "Build JR Sales Hub APK".
5. Click "Run workflow" (or push to main to trigger automatically).
6. When complete, open the workflow run and download the artifact named
   "JR-Sales-Hub-APK". Inside it is app-debug.apk.
7. Transfer app-debug.apk to your Android phone and install it.
   You may need to allow installation from that file manager/browser.

NOTES:
- The HTML app loads the SheetJS library from jsDelivr CDN, so internet is
  required for Excel parsing unless that dependency is bundled locally.
- This is a debug APK for direct installation/testing, not a Play Store release.
- Android SDK/Gradle are not installed in the preparation environment, so the
  APK itself has not been compiled or device-tested here.

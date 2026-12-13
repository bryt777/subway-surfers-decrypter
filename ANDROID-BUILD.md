# Build the offline Android APK (no laptop required)

This repository now includes a GitHub Actions workflow that builds an installable Android debug APK.
The APK packages the Nuxt app inside the Android application; it does not load the hosted website.

## Build from an Android phone

1. Upload all files and folders from this project to your GitHub repository `bryt777/subway-surfers-decrypter` (keep the `.github/workflows/build-android.yml` file and `capacitor.config.ts`).
2. On GitHub, open the repository and select **Actions**.
3. Select **Build Android APK**.
4. Tap **Run workflow** and confirm.
5. Wait for the workflow to finish successfully.
6. Open the completed workflow run, scroll to **Artifacts**, and download `subway-surfers-decrypter-debug-apk`.
7. Extract the downloaded artifact ZIP and install `app-debug.apk` on Android. Allow GitHub/browser to install unknown apps if Android asks.

The workflow also runs automatically when you push changes to the `main` or `master` branch.

## Offline behavior

The app is generated as a static single-page application and bundled into the APK. Its AES-CBC encrypt/decrypt operations run in the Android WebView using the Web Crypto API. No hosted website or backend is required for those operations.

Some external links in the original interface still require internet. The initial APK is a debug build; it is installable for personal testing but is not a Play Store release-signed APK.

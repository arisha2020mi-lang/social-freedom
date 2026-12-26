# Social Freedom (Android starter)

A Kotlin + Jetpack Compose Android app with:
- A simple hub for YouTube, Facebook, Instagram, TikTok and WhatsApp.
- An in-app WebView option.
- An option to open the platform through Android's normal app/link handling.
- Back navigation, reload and open-in-browser controls.

## Open in Android Studio
1. Extract this ZIP.
2. Open the `SocialFreedom` folder in Android Studio.
3. Allow Gradle sync and install the Android SDK Platform 35 if prompted.
4. Connect an Android phone with USB debugging enabled, or start an emulator.
5. Press Run.

## Important limitations
- This app does not provide free mobile data or bypass carrier billing. Wi-Fi or a data plan is still required.
- Social platforms may restrict login, video playback, or some features inside embedded WebViews. Use **Open app** for the official app experience.
- The app does not download, proxy, or modify platform content.
- Before public release, add a privacy policy, app icon, content/age guidance, and test each platform's current terms and Android behaviour.

## Build an APK using only an Android phone (GitHub Actions)
1. Create a GitHub account and a new **public or private** repository.
2. In the repository, use **Add file → Upload files** and upload the project files and folders (including the hidden `.github/workflows/android.yml` file). If your mobile browser hides hidden folders, create `.github/workflows/android.yml` using **Add file → Create new file** and paste the workflow from this project.
3. Commit the files to the `main` branch.
4. Open the repository's **Actions** tab. Select **Build Social Freedom APK** and choose **Run workflow** if it does not start automatically.
5. Open the completed workflow run, scroll to **Artifacts**, and download `Social-Freedom-debug-apk`.
6. Extract the downloaded artifact ZIP; install `app-debug.apk`. Android may ask you to allow installation from your browser or file manager.

The workflow builds a debug APK for testing. It is not a Play Store release build.

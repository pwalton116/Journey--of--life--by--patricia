# Journey of Life by Patricia — Free Edition
Android Studio source project. Offline WebView game, no internet permission, ads or purchases. Includes 56 cards, 1–6 players, character profiles, gallery, board, awards, and one automatic local save (WebView localStorage). Clearing app data or uninstalling deletes the save. No cloud sync. Character portraits are gallery illustrations, not automatically changing avatars. Online multiplayer is not implemented.

## Build
Install Android Studio with Android SDK 35 and JDK 17. Open this project folder, allow Gradle sync (Android Gradle Plugin 8.7.3, Gradle 8.9), and run on an emulator or connected Android phone. No Gradle wrapper is bundled; use Android Studio's configured Gradle distribution or install Gradle 8.9 and run `gradle wrapper --gradle-version 8.9`. Build a debug APK using Build > Build APK(s) or `gradle assembleDebug`. Test persistence after force-stop and relaunch, every stage, 1–6 players, skipped cards and final awards. JavaScript syntax and card count checked; Android build and device testing not performed in the authoring environment.

## Publishing
Create a release signing key and keep it private. Build a signed Android App Bundle. Check current Google Play target SDK, testing, account and policy requirements. Prepare store screenshots, icon, privacy policy, content rating, data safety and free pricing. Test the signed build before submission. No store account or publication is included.

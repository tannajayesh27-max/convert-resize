# Convert and Resize (Android app)

## Build the APK free, without Android Studio
1. Create a new GitHub repository and upload everything in this folder (keep the .github folder).
2. Open the Actions tab and run "Build APK" (it also runs on every push to main).
3. When it finishes (about 5 minutes), open the run and download the artifact "convert-resize-apk". Unzip it to get app-debug.apk.
4. Copy the APK to your phone and install it (allow "install unknown apps").

## Build locally instead
Needs Node 22, JDK 21 and Android Studio.
    npm install
    npx cap sync android
    cd android && ./gradlew assembleDebug
APK: android/app/build/outputs/apk/debug/app-debug.apk

## Edit the app
Change www/index.html, then run `npx cap sync android` and rebuild.

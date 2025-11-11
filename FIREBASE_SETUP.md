Firebase setup notes and next steps
=================================

I created safe placeholder plist files for iOS and macOS at:

- `ios/Runner/GoogleService-Info.plist`
- `macos/Runner/GoogleService-Info.plist`

These placeholders contain the project-level values (project id, storage bucket,
API key) extracted from `android/app/google-services.json`, but they are NOT the
real app files that Firebase generates for each platform.

What you must do to finish Firebase configuration (recommended):

1. Install and login to the FlutterFire CLI (optional but recommended):

   ```bash
   dart pub global activate flutterfire_cli
   flutterfire configure
   ```

   - `flutterfire configure` will interactively guide you, register platform apps
     if needed, and generate `lib/firebase_options.dart` with correct options for
     all platforms. It requires you to be logged into the Google account that
     owns the Firebase project.

2. OR, manually download platform files:
   - Open the Firebase Console → Project Settings → General.
   - Add an iOS app (bundle id `com.example.flutter_ex10`) and/or a macOS app.
   - Download the generated `GoogleService-Info.plist` files and replace the
     placeholders at `ios/Runner/GoogleService-Info.plist` and
     `macos/Runner/GoogleService-Info.plist`.

3. After adding the proper plist files, run:

   ```bash
   flutter pub get
   flutter run -d macos
   ```

Notes and cautions
- Do NOT commit the real `GoogleService-Info.plist` to a public repo if it
  contains private project keys. Add them to .gitignore if necessary.
- For web, you'll need Firebase web config; `flutterfire configure` will add
  those automatically to `lib/firebase_options.dart`.

If you'd like, I can:
 - Run `flutterfire configure` here (requires you to authenticate interactively),
 - Or generate a `lib/firebase_options.dart` from the android JSON values as a
   stop-gap (not recommended for production), or
 - Replace the placeholder plist files with exact downloaded plists if you
   provide them.

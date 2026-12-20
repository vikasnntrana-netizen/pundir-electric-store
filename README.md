# Pundir Electric Store Android project

This wraps the current demo web app in a Capacitor Android app and builds a debug APK through GitHub Actions.

## Build
Push to `main` or run the `Build Android APK` workflow from the Actions tab. Download the `pundir-electric-store-debug-apk` artifact.

## Important limitations
The current demo stores data in the local browser/app storage. It is not yet connected to Firebase, so product and price changes do not sync to customer devices. Firebase Authentication, Firestore security rules, and Storage integration must be implemented before public customer use. The demo admin passcode is client-side and is not secure for production.

# CPK Editor Prototype v0.2
A modern dark-purple Android UI prototype for a CPK editor.

## Included features (prototype)
- File picker
- Shows selected file name and size
- Reads the first four bytes and checks for `CPK ` header
- Choose output folder
- UI dashboard

## Not implemented yet
- CPK directory/table parser
- Extraction
- Preview/replace assets
- Repack

Buttons for extract/repack are placeholders and do not change files. A CRI CPK engine must be integrated and tested before those features can be safely enabled.

## Build APK automatically using GitHub Actions
This project includes `.github/workflows/build-apk.yml`.

1. Create/sign in to GitHub.
2. Create a new repository (can be private).
3. Upload the contents of this ZIP to the repository's main branch. Make sure `.github/workflows/build-apk.yml` is uploaded too.
4. Open the repo's **Actions** tab. Select **Build CPK Editor APK** and click **Run workflow** (or wait for push build).
5. Wait until the run is green/successful.
6. Open the run, scroll to **Artifacts**, download `CPK-Editor-debug-apk`.
7. Extract the artifact ZIP; install `app-debug.apk` on your Android device. Android may ask to allow installing apps from that source.

## Manual build (Android Studio)
- Open this project.
- Use JDK 17, Android SDK Platform 35.
- Build > Build APK(s).
- APK path: `app/build/outputs/apk/debug/app-debug.apk`.

This chat environment doesn't have Android SDK/build tools, so it cannot produce/verify a compiled APK here.

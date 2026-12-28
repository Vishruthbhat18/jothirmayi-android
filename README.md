# Jothirmayi Android App (`com.jothirmayi.app`)

Offline-ready Android APK wrapper for **Jothirmayi** (Warm Vedic UI + Sun & Crescent icon).

## Features Included
- Runs 100% offline from `app/src/main/assets/index.html` (embedded fonts, astronomy engine, city database, and charts)
- Saves client records, settings, and language in WebView `localStorage`
- **Native Android Print / Save as PDF** wired to `window.print()` (defaults to **A4**)
- **Android Back Button** navigates inside Jothirmayi screens before exiting
- **Native Alert / Confirm dialogs** (for deleting saved records, etc.)
- **Sun & Crescent** launcher icons (`mdpi` through `xxxhdpi`, square and round)
- Optional internet permission strictly for **Online City Search** and optional **FreeAstrologyAPI**

---

## Get Your APK in ~2 Minutes (No Android Studio Needed)

1. Create a new **free GitHub repository** (e.g., `jothirmayi-android`, Public or Private).
2. Upload **everything inside this folder** (`jothirmayi-android/`), making sure the hidden `.github/workflows/build-apk.yml` file is included.
   - Tip: If using the GitHub web uploader, create `.github/workflows/build-apk.yml` via **Add file → Create new file** if your browser hides the `.github` folder.
   - Or push via Git from this folder:
     ```bash
     git init
     git add .
     git commit -m "Initial Jothirmayi Android project"
     git branch -M main
     git remote add origin https://github.com/<your-username>/jothirmayi-android.git
     git push -u origin main
     ```
3. Open the repository on GitHub → click the **Actions** tab.
4. Click the latest **Build Jothirmayi APK** run (or click **Run workflow** manually).
5. Once it turns green (~1–2 minutes), download **`Jothirmayi-APK`** from the **Artifacts** section at the bottom.
6. Unzip it to get **`Jothirmayi-v1.0.0.apk`**, transfer it to your phone, tap it, and allow **Install unknown apps** when Android asks.

---

## Updating the App Later
Whenever you edit `Jothirmayi.html`, replace `app/src/main/assets/index.html` and push to GitHub — Actions will automatically build a fresh APK.

## Optional: Local Build in Android Studio
Open this folder in Android Studio → wait for Gradle sync → **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

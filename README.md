# Spark Lab: putting it on Android

Files: index.html (the game), manifest.webmanifest + sw.js + icons (make it installable and work offline).

## Step 1: put it online with GitHub Pages (free)
1. Make a free account at github.com, then click New repository. Name it spark-lab and set it to Public.
2. Click "uploading an existing file" and drag in ALL the files from this folder (not the zip itself). Click Commit changes.
3. Go to Settings > Pages. Under Branch pick main and / (root), then Save.
4. After a minute your game is at https://YOURUSERNAME.github.io/spark-lab/

## Step 2a: install it from Chrome (no APK needed)
Open that link in Chrome on the phone, tap the three-dot menu, then Install app (or Add to Home screen). It gets its own icon and opens full screen.

## Step 2b: get a real APK
Option 1, PWABuilder: go to pwabuilder.com, paste your link, click Package for stores, choose Android, and download the package. Pick the option for installing outside Google Play (not the Play Store one).
Option 2, Capacitor (works fully offline, needs Android Studio):
  mkdir www   (copy index.html, manifest.webmanifest, sw.js and the icons into it)
  npm init -y
  npm i @capacitor/core @capacitor/cli @capacitor/android
  npx cap init "Spark Lab" com.yourname.sparklab --web-dir www
  npx cap add android
  npx cap sync
  npx cap open android
In Android Studio choose Build > Build APK(s). The file lands in android/app/build/outputs/apk/debug/.

## Installing an APK on the phone
Send the APK to the phone, tap it, and allow "Install unknown apps" for the app you opened it from when asked.

Note: the rounded font loads from Google Fonts, so offline it falls back to the phone's default font. Everything else works offline.

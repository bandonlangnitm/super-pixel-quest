SUPER PIXEL QUEST — ANDROID PWA & OFFLINE INSTALLATION GUIDE
==============================================================

This package contains everything needed to run Super Pixel Quest on your
Android smartphone completely offline (zero external files or internet needed
after installation).

FILES INCLUDED:
- index.html     : Complete game with Android touch controls & Fullscreen mode
- manifest.json  : Android Progressive Web App (PWA) configuration
- sw.js          : Offline-first Service Worker cache
- icon-192.png   : Android Home Screen launcher icon (192x192)
- icon-512.png   : High-resolution splash/launcher icon (512x512)

--------------------------------------------------------------
OPTION 1: INSTALL AS AN ANDROID APP ICON (FULLSCREEN PWA)
--------------------------------------------------------------
Android Chrome requires a one-time HTTPS (or localhost) visit to register the
offline Service Worker and install the app icon to your Home Screen:

1. Unzip this folder on your computer or phone.
2. Upload the unzipped folder to any free static host (takes ~15 seconds):
   - Netlify Drop: https://app.netlify.com/drop (drag & drop the folder)
   - OR GitHub Pages / Cloudflare Pages / Vercel
3. Open that link in Google Chrome on your Android smartphone.
4. Tap the green "Install Android App" button on the title screen
   (or tap Chrome's 3-dot menu -> "Install app" / "Add to Home screen").
5. Done! Super Pixel Quest now appears on your Android Home Screen with its
   own icon, launches fullscreen in landscape mode, and runs 100% offline even
   in Airplane Mode.

--------------------------------------------------------------
OPTION 2: INSTANT OFFLINE PLAY (NO HOSTING NEEDED)
--------------------------------------------------------------
1. Extract this ZIP on your Android phone (using Files by Google).
2. Tap "index.html" and open it with Chrome or Firefox.
3. On-screen touch controls appear automatically; tap "Full" in the top bar
   for fullscreen play. Works 100% offline immediately.

--------------------------------------------------------------
OPTION 3: CONVERT TO A STANDALONE .APK (OPTIONAL)
--------------------------------------------------------------
If you want a traditional .apk file to sideload without Chrome:
1. Host the folder using Option 1 above.
2. Paste your hosted URL into https://www.pwabuilder.com
3. Click "Package for Stores" -> "Android" to download a ready-to-install
   Android APK / TWA package.

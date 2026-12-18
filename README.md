# Thalib Optical Center — V5 logo and install fix

## What changed
- The exact supplied Thalib Optical logo is now `assets/logo.jpg` and both login/header references use `.jpg`.
- Android/PWA launcher icons remain PNG at 192×192 and 512×512; these are separate from the visible JPG logo and are required by Chromium's install criteria.
- Manifest uses the correct GitHub Pages project subpath (`./`), `display: standalone`, and a stable app ID.
- Service worker cache was versioned to v2 so the older broken logo/cache can be replaced.

## Publish to the existing GitHub repository
1. Download and extract this ZIP.
2. Open the `Thalib-optical-6` repository on GitHub.
3. Replace the repository's published files with the CONTENTS of this extracted folder (not the ZIP itself). Keep the `assets` folder.
4. Confirm the repository root contains `index.html`, `manifest.webmanifest`, `sw.js`, and `assets/logo.jpg`, `assets/icon-192.png`, `assets/icon-512.png`.
5. Commit the changes and wait for GitHub Pages to publish.
6. Reopen `https://yusuf-easycv.github.io/Thalib-optical-6/` and refresh. If an old app shortcut was installed, remove it first and install the updated version again.

## Install behavior
This is a Progressive Web App (PWA). On supported Android browsers, the browser displays a system installation confirmation. After installation, launch it from the phone's app icon; `display: standalone` opens it in its own app window without the normal browser address bar/tab controls. The PWA still uses the browser's web engine underneath. A fully independent native Android APK is a different build and must be packaged and signed separately; a website button cannot silently install an APK.

The app cannot force installation: Android/browser controls the confirmation. If the in-page Install button does not show a prompt, use the browser's menu → Install app / Add to Home screen after the page is published and eligible.

## Data safety
This GitHub Pages version stores data locally in the browser on the device. It does not provide secure cloud synchronization or production-grade patient-record security. Do not use it for confidential real patient records until a secure backend, authentication, and encrypted storage are added.

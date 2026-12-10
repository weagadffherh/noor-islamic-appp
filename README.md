# NOOR — Complete Edition (personal Islamic companion)

A mobile-first React progressive web app starter with an emerald-green and warm-gold interface. It is designed for private use on your own devices.

## Run on Windows
1. Install Node.js LTS from https://nodejs.org/.
2. Extract this ZIP into a folder. Open PowerShell **inside the folder that directly contains `package.json`**.
3. Install packages:
   ```powershell
   npm.cmd install
   ```
4. Start the development server:
   ```powershell
   npm.cmd run dev
   ```
5. Open the local URL printed by Vite (usually http://localhost:5173).

## Included in this build
- Emerald/gold responsive dashboard and mobile navigation.
- PIN gate; new PINs are salted and hashed with Web Crypto. Existing plaintext prototype PINs are upgraded after a successful unlock.
- Prayer times by city through AlAdhan; Sydney AEDT/AEST automatic timezone, fixed UTC+11, Brisbane and UTC choices; 12/24-hour display.
- Five-prayer daily completion tracker.
- Quran Arabic text with English translation via AlQuran Cloud, Surah navigation, verse reading position and saved last-read location.
- English spoken-translation catalogue lookup through MP3Quran where recordings are available; Arabic recitation option; sequential ayah playback and locally saved player position.
- Dhikr counter with selectable phrases and targets.
- Dua starter library with search.
- Qibla bearing from geolocation and device compass support where available.
- Gregorian calendar navigation across years and device Umm al-Qura Hijri estimates.
- Ramadan fasting/Taraweeh logs and a daily Juz goal.
- Openable introductory Islamic learning lessons.
- Hadith starter reference and links to recognised collection indexes.
- Dated personal journal entries.
- User-configurable reminder list and notification permission/test.
- Illustrative 2.5% Zakat calculator.
- Basic app-shell service worker caching for repeat visits after the app shell has loaded online.

## Important boundaries — please read
This is a comprehensive personal-use starter, not a certified religious reference or a fully native iOS app. Some functions rely on internet services and browser capabilities.

- **Quran audio:** the app discovers English spoken-translation recordings from the external catalogue. Coverage is provider-dependent; verify that a selected recording contains every Surah before treating it as a complete start-to-finish English Quran. Audio is streamed; it is not bundled for offline use.
- **Quran translation:** English translations are interpretations of meaning. The app labels the selected translation; it should not replace tafsir or qualified scholarship.
- **Prayer times:** calculation method and high-latitude rules need to be selected/confirmed for the user's local authority. Confirm times with a trusted local mosque. Sydney time uses `Australia/Sydney` so AEDT/AEST changes automatically; fixed UTC+11 is a separate option.
- **Hijri calendar:** the browser's Umm al-Qura calendar is an estimate. Local moon-sighting announcements may differ.
- **Qibla:** location and compass require permission, HTTPS (or localhost) and compatible device sensors. Calibrate the phone and use the numeric bearing if sensor heading is unavailable.
- **Notifications:** browser permission and a test notification are supported. Reliable scheduled notifications while an iPhone PWA is closed require native/push scheduling infrastructure and cannot be guaranteed by this standalone browser build.
- **Privacy:** PIN verification is hashed, but app records in localStorage (including journal entries and activity) are not encrypted at rest. A PIN gate is not equivalent to encrypted storage. Do not put highly sensitive information in the journal. Use only a trusted HTTPS host and private access controls before using this as a long-term personal vault.
- **Offline:** the app shell can be cached after a successful online load. Quran text, prayer data, external audio and other API-backed content may still require internet. No full Quran audio offline pack is included.
- **Zakat:** the calculator is an illustrative estimate only. Nisab, eligible assets, debts and lunar-year rules require personal scholarly guidance.

## Install on iPhone
For a private install, host the app over HTTPS with access controls. Open the URL in Safari, tap Share, then Add to Home Screen. Vite's local development server is for testing on your PC; your phone needs to be on the same Wi-Fi and use the PC's LAN address for a local test. A deployed private HTTPS host is needed for reliable Home Screen installation, geolocation and service worker behavior.

## Build for production
```powershell
npm.cmd run build
```

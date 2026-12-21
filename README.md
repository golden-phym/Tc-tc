# TatkalMate Agent — Android PWA package

This is an offline-capable Progressive Web App (PWA) for practicing a railway booking workflow in a simulated environment.

## Install on Android
1. Host the contents of this folder on an HTTPS static host (for example, a static site you control).
2. Open the hosted URL in Chrome on Android.
3. Open Chrome's three-dot menu and choose **Install app** or **Add to Home screen**.
4. Launch TatkalMate from the home screen. After the first successful load, the service worker caches the app for offline use.

A PWA requires HTTPS (or localhost) for service-worker installation. This package is not an APK. This build environment did not have Android SDK/Gradle installed, so a native APK could not be compiled here.

## Features
- Mobile-first interface
- Demo train search and simulated inventory
- Passenger profile storage in browser local storage
- Multi-step workflow simulator and generated demo receipt
- Execution log export
- Service-worker offline caching

## Safety / scope
This is an educational simulator only. It does not connect to IRCTC, scrape live availability, automate IRCTC pages, bypass verification, book real tickets, or process payments. Demo trains, inventory, fares and confirmation numbers are fictional.

Do not store Aadhaar numbers, passwords, OTPs, payment-card data or UPI PINs in the app. Browser local storage is accessible to anyone with access to the browser profile.

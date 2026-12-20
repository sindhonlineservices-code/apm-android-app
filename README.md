# APM Invisible Frame — Android Studio project

This is a minimal, full-screen Android WebView wrapper for the live APM website.

## What the app displays
- Opens `https://apm.net.pk/` directly.
- The website fills the app screen.
- No app toolbar, title/header, tabs, bottom navigation or extra on-screen text.
- Android status and navigation bars are hidden in immersive mode. A user can temporarily reveal system bars with the Android system swipe gesture.
- The app keeps normal WebView JavaScript, cookies and DOM storage enabled for the website's existing web functionality.
- File selection is supported; external links such as WhatsApp, phone and email links are handed to Android.

## Existing website and backend
This project does not copy, rewrite or migrate the website. It does not change Supabase, WhatsApp Cloud API, login, database, Cloudflare hosting or any other existing website connection. The app simply opens the live website URL. Website updates appear in the app automatically when the device is online.

## Build APK
1. Install the current stable Android Studio.
2. Open this project folder in Android Studio.
3. Install Android SDK Platform 35 if Android Studio asks.
4. Wait for Gradle sync to finish.
5. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
6. Android Studio will show the generated APK. The debug APK is normally at:
   `app/build/outputs/apk/debug/app-debug.apk`

## App details
- App name: APM
- Application ID: `pk.net.apm.app`
- Minimum Android: 6.0 (API 23)
- Target SDK: 35
- Version: 1.0

This project is provided as Android Studio source. It is not itself a compiled APK.


## App branding already configured
- App name: Allied Property Managers
- Launcher icon: supplied APM logo
- Website: https://apm.net.pk/

You do not need to add the app name or logo yourself.

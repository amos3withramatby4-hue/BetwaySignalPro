# Betway Signals Pro — Android starter project

This is a native Android Studio project for an offline-first analysis tool.

## Included
- Aviator manual multiplier log (last 100 entries), average, and share at/above 2x.
- Football score entry and total-goals / Over-Under 2.5 calculator.
- Android Compose interface.

## Build an APK
1. Install Android Studio on a computer.
2. Open this folder (`BetwaySignalsPro`) in Android Studio.
3. Allow Gradle sync and install Android SDK Platform 35 if prompted.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Android Studio will show the APK location, usually `app/build/outputs/apk/debug/app-debug.apk`.
6. Copy that APK to your Android phone and install it. You may need to allow installation from that file manager.

## Important limitations
- This starter app does not log in to Betway, scrape Betway, or connect to Betway APIs.
- Aviator multipliers must be entered manually. Past rounds do not predict the next round.
- Football analysis in this version calculates markets from a score entered by the user; it does not fetch fixtures, odds, lineups, or live statistics.
- No bet is guaranteed. Use responsibly.

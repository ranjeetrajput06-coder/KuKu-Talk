# KuKu Talk — Android Voice Calling starter

This repository contains Flutter app source, Android project configuration and a Node.js Agora token backend.

## Important
This is a source-code project, not a ready APK. It has not been built on your computer or tested between two physical phones. Real calling requires Agora App ID + App Certificate configured on the backend and a publicly reachable HTTPS backend. Never put the App Certificate in the Flutter app or GitHub.

## Setup
1. Install Flutter stable, Android Studio, Android SDK and JDK 17.
2. Open this folder in Android Studio.
3. In the project root terminal run:
   `flutter create --platforms=android .`
   `flutter pub get`
   `flutter analyze`
   `flutter test`
4. Configure backend: copy `backend/.env.example` to `backend/.env`, enter Agora credentials, then run `cd backend`, `npm install`, `npm test`, `npm start`.
5. Deploy backend with HTTPS. Enter that HTTPS URL in the app on both phones; use the same channel name and tap Start Voice Call.

## Included / not included
Included: Home, Account, voice call UI, Agora RTC integration, token service, Android manifest and Gradle app configuration.
Not included: Firebase OTP, Google sign-in, subscriptions/payments, iOS app, deployed backend, production APK.

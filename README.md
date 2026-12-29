# ONYX Android starter

A Persian, RTL, monochrome Android messaging-app UI starter built with Kotlin and Jetpack Compose.

## Current status
This is the first runnable UI milestone, not a production messaging service. It includes:
- Persian RTL login screen with phone/email tabs and OTP entry UI
- Profile setup screen
- Chat list, unread badges, sample chat screen
- Stories screen placeholder
- Profile/settings screen and dark/light theme
- GitHub Actions workflow to build a debug APK

## Build APK
Push this repository to GitHub, open **Actions → Build Onyx APK → Run workflow**.
Download the `Onyx-debug-apk` artifact after the workflow completes.

## Required before production
The app intentionally does not fake OTP or claim messages are delivered. A secure backend is required:
- Authentication API: request OTP and verify OTP
- Server-side 6-digit OTP generation, 120-second expiry, one-time use, resend throttling (60 seconds), rate limiting
- SMS gateway and SMTP/email provider credentials stored only on the server
- Database tables for users, linked phone/email identities, chats, members, messages, reactions, stories, follows and read receipts
- Realtime transport (WebSocket or managed realtime service), presence/typing and push notifications
- Private object storage for media with access control
- Server-side story expiry and authorization checks

Suggested API contract:
- `POST /v1/auth/otp/request` `{ "method": "phone|email", "destination": "..." }`
- `POST /v1/auth/otp/verify` `{ "method": "phone|email", "destination": "...", "code": "000000" }`
- `POST /v1/profile` profile creation/update
- `POST /v1/profile/identities/link` link the missing phone/email after re-verification

Never place SMS/email provider secrets in the Android app. The phrase “Bazaar Studio” needs its exact product name or API documentation before its internal account/database system can be integrated.

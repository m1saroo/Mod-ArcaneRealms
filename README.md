# EasyViewer Enhanced — independent compatible client

This repository is an independently implemented Android client prototype. It is **not** a source-code fork of EasyViewer Pro and does not contain extracted proprietary code, vendor credentials, or copied native libraries.

## Current MVP
- Kotlin + Jetpack Compose interface
- Local camera list
- Add/remove RTSP cameras
- Live RTSP playback using AndroidX Media3
- RTSP-over-TCP preference
- Basic player error/status display
- Manual reconnect
- Separate RTSP credentials
- Camera catalogue encryption at rest using Android Keystore AES-GCM
- One-time migration from the prototype plaintext camera catalogue

## Not implemented yet
- Vendor P2P / cloud account login
- Easy4IP / Dahua private SDK integration
- ONVIF discovery and PTZ
- NVR playback/search/export
- Push notifications
- ONVIF discovery / PTZ
- Vendor P2P / cloud account login
- Multi-camera simultaneous decoding

## Compatibility
The supplied APK is a compiled package. Its presence does not grant rights to reuse its proprietary implementation, native libraries, private APIs, branding, or backend. Vendor-specific compatibility should be implemented only with documented public protocols or an SDK and authorization supplied by the rights holder. Standard RTSP streams are the first supported interoperability target.

## Build
Open this folder in Android Studio (Giraffe or newer), install Android SDK 35 and JDK 17, then sync Gradle and build `app`.

Credentials are encrypted at rest. The app does not currently implement a cloud account or sync.

The environment used to prepare this source archive did not include Android SDK / Gradle, so no APK build or device test is claimed.

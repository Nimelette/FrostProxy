# FrostProxy Android prototype

This is an early **UI-only prototype** for Android.

## Build
The GitHub Actions workflow can build the debug APK with Gradle.

## Current limitations
- The connect button only changes the demo UI state.
- The displayed servers and latency values are examples, not live measurements.
- Configuration import is not implemented.
- No VPN engine, Android VpnService, subscription parser, or real server connection is included.

Java and Kotlin compilation both target JVM 17.

# ladybird-android

A simple Android browser built on the Ladybird engine (LibWeb), built in GitHub Actions.

## Download

Prebuilt APK: see the [v0.1-android release](https://github.com/Harshit-shrivastav/ladybird-android/releases/tag/v0.1-android).

- arm64 only, Android 11 (API 30) or newer
- signed with a throwaway debug key, so Android will warn about an unknown source; allow install from your browser or file manager
- ~347 MB (LibWeb, Skia and the WebContent/RequestServer/ImageDecoder services are all statically linked, unstripped debug info is already removed)

## How it is built

`.github/workflows/android-build.yml` builds upstream commit `f26a898ffc` (Jul 10 2025), the last commit where the Ladybird Android port was maintained. Upstream later removed the port (Nov 2025, PR #15240), and the leftover glue does not compile against the current LibWeb APIs.

The workflow follows upstream's own `nightly-android.yml` recipe: brew deps, vcpkg with the Android triplet (skia, harfbuzz, icu, ...), Lagom host tools, then `./gradlew assembleRelease` with the NDK. Two small patches are applied at build time:

1. The Lagom host tools are configured with `-DCMAKE_BUILD_TYPE=RelWithDebInfo` so the exported `LagomTools` package has an imported location for the app's RelWithDebInfo configuration.
2. The signing step picks up whichever release APK Gradle produced (`Ladybird-release-unsigned.apk`, since the root project is named Ladybird), zipaligns it and signs it with a generated debug keystore.

A cold build takes about 2 hours on `macos-15`.

## Status

Builds and signs cleanly. Not yet run on a physical device or emulator in CI.

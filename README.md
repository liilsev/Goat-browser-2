<div align="center">

<img src="assets/goat-browser-logo.svg" width="132" alt="Goat Browser logo">

# Goat Browser

**A privacy-focused Android browser built on Chromium.**

Your web. Your rules. No unnecessary noise.

</div>

Goat Browser is an independent rebrand and development fork of [Bare Browser](https://github.com/BareBrowser/bare-browser), a de-Googled Chromium-based browser for Android. The project aims to keep the upstream browser's privacy-minded approach and useful power-user features while building a distinct Goat Browser identity.

## Features inherited from the upstream project

- Chromium-based browsing for Android.
- Desktop extensions, including installation from the Chrome Web Store, CRX files, and unpacked folders.
- uBlock Origin included by default.
- Customizable address bar, toolbar, and tab layouts.
- Incognito protection with device authentication.
- Security and privacy controls, including third-party cookie blocking and WebRTC address protection.
- Background video playback and media download options.
- Customizable search engine.

Feature availability follows the upstream source version and build configuration. This fork does not claim that every feature has been independently modified or verified.

## Platform

- **Platform:** Android
- **Minimum Android version:** Android 10 (upstream requirement)
- **Supported CPU architectures:** ARM64 and 32-bit ARM (upstream builds)
- **Engine:** Chromium

## Project status

This repository contains the upstream Chromium patch series and build tooling. It is not a ready-to-install Android Studio project. Building the browser requires the pinned Chromium source checkout, an x86-64 Linux build environment, Docker, at least 32 GB of memory allocated to the build environment, and around 100 GB of free disk space.

An installable Goat Browser APK will be published here only after a successful build and signing process. Until then, this repository should be treated as source code, not as an APK download.

## Build documentation

- [Build guide](docs/build-from-source.md)
- [Builder notes](BUILDING.md)
- [Build constraints](docs/build-constraints.md)
- [Patch series](patches/)
- [Version configuration](VERSION)

## Upstream and acknowledgements

Goat Browser is based on [Bare Browser](https://github.com/BareBrowser/bare-browser) and Chromium. The upstream project and its contributors retain credit for their original work. Third-party components retain their respective licences; see [LICENSE](LICENSE) and [NOTICE](NOTICE).

Goat Browser is an independent community fork and is not affiliated with Google or the Chromium project.

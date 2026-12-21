# JK Music

<div align="center">

<img src="docs/branding/jk-music-logo.png" alt="JK Music logo" width="260" />

**Your music. Your library. Your player.**

An open-source Android music player fork maintained as **JK Music**.

[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](https://www.android.com/)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.x-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/jayakumartech/JK-Music?style=flat)](https://github.com/jayakumartech/JK-Music/stargazers)

</div>

> **Project status:** JK Music is being adapted and verified. APK releases will be published on this repository after the build and testing process is complete. Until then, do not treat this repository as a stable release.

## About JK Music

JK Music is an Android music player project based on the open-source Mochy Music codebase. It keeps the inherited music-player functionality while using the JK Music project identity.

The project is intended to provide a feature-rich listening experience, including:

- Local music library and offline playback
- Playlists, albums, artists and playback queue
- Lyrics support
- Equalizer and audio effects
- Online music-provider integrations supported by the inherited code
- Library import, backup and customization options

Availability of online services depends on their providers and may change without notice.

## Installation

There is no verified public JK Music APK release yet.

When a tested build is available, it will be published here:

**[JK Music Releases](https://github.com/jayakumartech/JK-Music/releases)**

For now, you can follow the repository's Actions page for development build status:

**[GitHub Actions](https://github.com/jayakumartech/JK-Music/actions)**

## Build from source

### Requirements

- Android Studio with a compatible Android SDK
- JDK 21
- Android SDK 36
- NDK `27.0.12077973`
- Approximately 10 GB of free disk space for the first build

### Clone the repository

```bash
git clone https://github.com/jayakumartech/JK-Music.git
cd JK-Music
```

Open the project in Android Studio and allow Gradle sync to finish.

### Build

Compile the ARM64 FOSS debug Kotlin sources:

```bash
./gradlew :app:compileArm64FossDebugKotlin
```

Run unit tests:

```bash
./gradlew testDebugUnitTest
```

Build tasks and available variants may evolve as the project is verified. Check the Gradle task list and GitHub Actions workflow for the current supported build targets.

## Privacy and account safety

JK Music does not ask you to share passwords with the project maintainers. When an integrated third-party service requires sign-in, verify that the sign-in page belongs to that service before entering credentials.

- Keep account credentials and session tokens private.
- Do not commit API keys, secrets or personal configuration files.
- Third-party services control their own availability, authentication and terms.

Review the source code and the privacy policies of the services you choose to connect.

## Contributing

Issues and pull requests are welcome. Before contributing:

1. Check existing issues to avoid duplicates.
2. Keep changes focused and explain the reason for each change.
3. Test the affected build variant and relevant functionality.
4. Do not include API keys, credentials or private user data.

Use the repository's [Issues](https://github.com/jayakumartech/JK-Music/issues) page for bug reports and feature discussions.

## Disclaimer

JK Music is an independent community project. It is not affiliated with, endorsed by, or sponsored by YouTube, YouTube Music, Google, Spotify, Apple, Last.fm, Shazam, Discord or any other third-party service.

JK Music does not host or distribute music. Content and account integrations are provided by third-party services and are subject to their availability, terms and applicable copyright laws. Users are responsible for how they use the app and connected services.

## License and original project credits

JK Music is a fork of **Mochy Music** by [realidkroo](https://github.com/realidkroo/Mochy-Music), and builds on upstream open-source work including **ViviMusic** and **Metrolist**. This repository retains the applicable GPL-3.0 license, copyright notices and upstream attribution.

The project also incorporates or builds upon work from the upstream projects and libraries credited in the source repository, including:

- [Mochy Music](https://github.com/realidkroo/Mochy-Music) — upstream project
- [ViviMusic](https://github.com/vivizzz007Z/vivi-music) — base application
- [Metrolist](https://github.com/mostafaalagamy/Metrolist) — framework
- [SimpMusic](https://github.com/maxrave-dev/SimpMusic) — lyrics integration
- [ArchiveTune](https://github.com/rukamori/ArchiveTune) — design and architectural inspiration
- [RiMusic](https://github.com/fast4x/RiMusic) — YouTube Music integration
- [LRCLIB](https://github.com/tranxuanthang/lrclib) — synchronized lyrics
- [AutoEQ](https://autoeq.app/) — equalizer profiles

See [LICENSE](LICENSE) and the source files for complete license and third-party notices. JK Music's project branding does not claim authorship of upstream code.

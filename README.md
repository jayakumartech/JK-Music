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

## JK Music development tracker

> This section is the live project log for the JK Music fork. It is updated after each development batch. A task is marked **Done** only after the change is present on `main` and the stated verification has been performed. Planned work is not a promise of a release date.

### Current project status

- **Branch:** `main`
- **Latest checked commit:** `b4fc3d07a055b283cc94291145b68fbc647c7479`
- **Current phase:** Project branding and build verification
- **Release status:** No verified JK Music APK release yet
- **Build status:** Not verified; no GitHub Actions run or APK artifact was visible during the latest check.
- **Important:** A committed source change is not the same as a successfully built or tested APK.

### Completed and committed

- [x] Fork established under `jayakumartech/JK-Music`; work continues in this repository and on `main`.
- [x] Project README updated with JK Music identity, project description, build guidance, privacy notes and upstream credits.
- [x] JK Music logo asset added to `docs/branding/jk-music-logo.png`.
- [x] Android launcher and splash branding resources updated to use the JK Music logo.
- [x] CI workflow updated to check the application ID `com.jayakumartech.jkmusic` and build the Universal FOSS Debug variant.
- [x] README-only changes are excluded from triggering a build, while documentation branding assets are not excluded.
- [x] About screen branding updated to show JK Music and use the JK Music logo.
- [x] Settings screen branding icon updated to use the JK Music logo.
- [x] Follow-up correction committed to preserve the normal Settings section icon tint and avoid tinting the JK Music logo.

### Current batch — branding and project tracking

- [x] About and Settings branding source changes committed.
- [x] Settings icon tint correction committed.
- [ ] Complete source-wide review for remaining user-visible Mochy branding.
- [ ] Review launcher, splash and adaptive icon resources on supported Android versions.
- [ ] Verify the logo resource exists and renders correctly in a real build.
- [ ] Run the configured GitHub Actions build and inspect its result.
- [ ] Download/install the generated APK and perform a basic launch check.

### Next development batches

#### Batch 1 — Finish branding audit
- Search the app UI, strings, notifications, widgets and resources for old user-facing branding.
- Replace only user-visible product branding where appropriate.
- Keep package names, database identifiers, migration/schema names, upstream credits, copyright notices and license text intact unless a separate compatibility-safe migration is designed.
- Check app name, launcher label, splash screen, About and Settings screens.

#### Batch 2 — Build and CI verification
- Confirm the workflow is enabled and triggers on the intended branch.
- Run `assembleUniversalFossDebug` through GitHub Actions.
- Fix build errors before moving forward.
- Confirm the APK artifact exists and can be downloaded.
- Record the workflow run URL, result and artifact name here.

#### Batch 3 — Install and core playback QA
- Install the debug APK on an Android device.
- Check first launch, permissions and local audio scan.
- Test playback, pause/resume, seek, next/previous and background playback.
- Test playlists, queue, albums, artists, search and lyrics where available.
- Record device/Android version, pass/fail results and reproducible bugs.

#### Batch 4 — UI, settings and device compatibility
- Review light/dark themes, navigation, dialogs, sheets and settings.
- Check notification and lock-screen controls, audio focus, headset/Bluetooth behavior and app restart behavior.
- Check layout and stability across relevant screen sizes and Android versions.

#### Batch 5 — Privacy, security and reliability review
- Review permissions, exported components, deep links and intent handling.
- Check API keys/secrets handling and ensure no credentials are committed.
- Review third-party sign-in and session handling without collecting user passwords.
- Review backup, local data and error handling.
- Fix and retest any confirmed issues.

#### Batch 6 — Release readiness
- Confirm GPL-3.0 and all upstream attribution/notices are preserved.
- Decide version number and release notes after QA.
- Produce and verify a release build and APK.
- Publish a GitHub Release only after the build and device tests pass.

### Batch update rules

After every batch, update this tracker with:
1. What changed and the exact files/features affected.
2. What was tested and the actual pass/fail result.
3. Any unresolved issue or blocker.
4. Commit SHA and GitHub link.
5. The next batch to work on.

Never mark a task complete based only on code being written or committed. If a test has not run, label it **Not tested**. If a build has not succeeded, label it **Not verified**.

---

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

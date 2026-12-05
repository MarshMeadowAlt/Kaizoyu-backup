> **Backup/clone of [MarshMeadow/Kaizoyu](https://github.com/MarshMeadow/Kaizoyu) — fork of [astarivi/Kaizoyu](https://github.com/astarivi/Kaizoyu)** — mirrored copy for archival; development happens on the upstream repo.

---

> **Backup/clone of [MarshMeadow/Kaizoyu](https://github.com/MarshMeadow/Kaizoyu)** — mirrored copy for archival; development happens on the original repo.

---

<p align="center">
    <img src="https://i.ibb.co/x6k8Bbf/small-cover.png" alt="Kaizoyu cover image"/>
</p>

<p align="center">
    <strong>Name or Rebrand Ideas:</strong> Kakkoii
</p>

<p align="center">
    <strong>Available Platforms:</strong> Android
</p>

<p align="center">
    <a href="https://github.com/astarivi/KaizoDelivery/releases">
        <img src="https://img.shields.io/badge/download-363d80?logo=android&logoColor=white&style=for-the-badge" alt="Download badge">
    </a>
    <a href="#">
        <img src="https://img.shields.io/badge/discord-coming_soon-7289da?style=for-the-badge&logo=discord&logoColor=white" alt="Discord badge">
    </a>
    <a href="#">
        <img src="https://img.shields.io/badge/telegram-coming_soon-0088cc?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram badge">
    </a>
    <a href="#">
        <img src="https://img.shields.io/badge/website-coming_soon-00aaff?style=for-the-badge&logo=internet-explorer&logoColor=white" alt="Website badge">
    </a>
</p>

# Kaizoyu

Kaizoyu is an Android-exclusive anime streaming platform. Watch anime for free without any torrents, web-scraping, or highly compressed online video files.

[Want to jump right in? Download here.](https://github.com/astarivi/Kaizoyu/releases)

## Features

- Simple interface with both high and low contrast themes
- Stream anime freely with the included XDCC player
- Multiple video qualities available
- Weekly schedule for new anime episode launches
- Add your favorite shows to multiple lists and find them easily later
- No torrents, no web-scraping, no file sharing; only direct downloads
- Secure, with encryption where possible
- In-app updater

## Preview

<p align="center">
    <img src="https://i.ibb.co/9sBQpWM/1.png" width="24%" />
    <img src="https://i.ibb.co/P9fg1hn/2.png" width="24%" />
    <img src="https://i.ibb.co/0s7Xc5q/3.png" width="24%" />
    <img src="https://i.ibb.co/Dgm0mNP/4.png" width="24%" />
</p>

## Development

Kaizoyu is mostly coded in Java, but Kotlin contributions are welcome. The project is fully compatible with the latest Canary build of Android Studio, and importing it there is the fastest way to get it working.

The [stable branch](https://github.com/astarivi/Kaizoyu/tree/stable) contains the latest stable release source code, while the [main branch](https://github.com/astarivi/Kaizoyu/tree/main) contains current development sources. You may target either one for PRs, but prefer stable for changes unrelated to current development (which aren't likely to cause conflicts) or drastic changes (which will cause conflicts).

### Getting Started

1. Fetch the latest stable source (or target main):

    ```bash
    git clone -b stable https://github.com/astarivi/Kaizoyu.git
    cd Kaizoyu
    ```

2. Download the Android SDK and ensure it's accessible. Check the `targetSdkVersion` value in `app/build.gradle` for the SDK level, and download that. Also, ensure Java >17 is available.

3. Assemble the debug APK:

    ```bash
    gradlew assembleMainlineDebug
    ```

4. Connect your phone, enable USB debugging, allow ADB from the host PC, and install the app:

    ```bash
    adb install app/build/outputs/apk/debug/app-universal-debug.apk
    ```

Or use Android Studio Canary, which you can get from [Jetbrains Toolbox](https://www.jetbrains.com/toolbox-app/).

## Disclaimer

All show information is retrieved from the public API Kitsu, and episode search is powered by the Nibl.co.uk API.

## DMCA

Kaizoyu does not host any content on its servers. All streams are provided by third-party servers.
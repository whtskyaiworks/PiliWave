<div align="center">
    <img width="200" height="200" src="assets/images/logo/logo.png" alt="PiliWave logo">
    <h1>PiliWave</h1>
</div>

<div align="center">

[中文](README.md) | English

![GitHub repo size](https://img.shields.io/github/repo-size/whtskyaiworks/PiliWave)
![GitHub Repo stars](https://img.shields.io/github/stars/whtskyaiworks/PiliWave)
![GitHub all releases](https://img.shields.io/github/downloads/whtskyaiworks/PiliWave/total)

</div>

<div align="center">
    <p>A third-party Bilibili client built with Flutter</p>

<img src="assets/screenshots/510shots_so.png" width="32%" alt="PiliWave mobile screenshot" />
<img src="assets/screenshots/174shots_so.png" width="32%" alt="PiliWave mobile screenshot" />
<img src="assets/screenshots/850shots_so.png" width="32%" alt="PiliWave mobile screenshot" />
<br/>
<img src="assets/screenshots/main_screen.png" width="96%" alt="PiliWave desktop screenshot" />
<br/>
</div>

<br/>

## Download

Download a build from [Releases](https://github.com/whtskyaiworks/PiliWave/releases), or clone the repository and build it locally.

### Third-Party Community Forks

Official builds and maintenance for the following platforms are not provided in this repository. Users may refer to these independently maintained community repositories:

- **HarmonyOS**: [dev4harmony/PiliNara](https://github.com/dev4harmony/PiliNara) — an independently maintained HarmonyOS port by [@dev4harmony](https://github.com/dev4harmony)
- **Linux ARM64**: [Pili++](https://github.com/xiaquwan1001/PiliPlusPlus) — an independently maintained fork by [@xiaquwan1001](https://github.com/xiaquwan1001) targeting Linux ARM64 desktops/tablets

> **Disclaimer**: The projects linked above are developed, built, and maintained independently by third parties and are not officially affiliated with or endorsed by this repository. This repository does not review their source code or release artifacts, provides no technical support for them, and assumes no responsibility or liability for their security, stability, availability, or maintenance. Use them at your own risk, and please direct any issues to the respective repositories.

## PiliWave additions

- Optional Android-only experimental BTR-core MVP loopback proxy for online VOD, using ordered concurrent byte ranges. It is off by default, falls back once to the original source at the current position after a proxy open/read failure, and never handles live streams, local files, or offline downloads.
- Optional Wi-Fi/Ethernet-only offline queue with partial-file retention, automatic resume, bounded Range retries, signed-URL refresh, and queue advancement after exhausted failures.

The BTR architecture is based on the GPL-3.0 `nishuodedui1145-del/PiliPlus@btr` branch at `e133cd90`; the multi-Range concept was inspired by MIT-licensed Bilibili-thread-ripper. This small Dart MVP is not full reference-branch parity: it does not yet include the CDN pool/racer, adaptive concurrency, SIDX planning, or proxy re-attachment. GPL-3.0 and all upstream credits remain in effect. The Android/iOS application identifier is `com.example.piliwave`. Android Actions builds use the existing debug-signing fallback unless release-signing secrets are configured. AutoClean, vertical feeds, and additional themes remain possible future work, not current scope.

## Disclaimer

PiliWave is a personal project developed for educational purposes, intended only for learning and testing. Please delete it within 24 hours of downloading.
All APIs used were collected from the official website. This project does not provide any cracked content.

Credit to the original project: [guozhigq/pilipala](https://github.com/guozhigq/pilipala).
Credit to the upstream project: [orz12/PiliPalaX](https://github.com/orz12/PiliPalaX).
Credit to the upstream project: [bggRGjQaUbCoE/PiliPlus](https://github.com/bggRGjQaUbCoE/PiliPlus)
Credit to the upstream project: [Starfallan/PiliNara](https://github.com/Starfallan/PiliNara).
This repository makes more extensive changes. Thank you to the original authors for sharing their work as open source.

Thank you for using PiliWave.

## Acknowledgements

- [bilibili-API-collect](https://github.com/SocialSisterYi/bilibili-API-collect)
- [flutter_meedu_videoplayer](https://github.com/zezo357/flutter_meedu_videoplayer)
- [media-kit](https://github.com/media-kit/media-kit)
- [dio](https://pub.dev/packages/dio)
- And others

## Star History

<a href="https://star-history.dera.page/#whtskyaiworks/PiliWave">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://star-history.dera.page/svg?repos=whtskyaiworks/PiliWave&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://star-history.dera.page/svg?repos=whtskyaiworks/PiliWave" />
   <img alt="Star History Chart" src="https://star-history.dera.page/svg?repos=whtskyaiworks/PiliWave" />
 </picture>
</a>

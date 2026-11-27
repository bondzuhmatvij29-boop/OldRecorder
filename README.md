<div align="center">

<img src="img/logo.png" alt="OldRecord logo" width="128" />

# OldRecord

**Minimalist voice recorder for Android built with Sketchware Pro**

![Android](https://img.shields.io/badge/Android-3.0%2B%20(API%2011)-3DDC84?logo=android&logoColor=white)
![Format](https://img.shields.io/badge/Audio-.m4a%20%2F%20AAC-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)

[English](README.md) · [Українська](README.uk.md) · [Русский](README.ru.md)

</div>

---

## Screenshots

<p align="center">
  <img src="img/screenshot.png" alt="OldRecord main screen" width="260" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="img/screenshot1.png" alt="OldRecord recording or playback screen" width="260" />
</p>

---

## Highlights

* **AAC Audio Recording:** Saves voice recordings cleanly in `.m4a` format.
* **Smart Folder Setup:** Creates `OldRecord` inside `Download` automatically, with a safe fallback directory when public external storage is restricted.
* **Crash-Free Mic Handling:** Checks microphone availability and wraps recorder operations safely. If no microphone is present or available, it does not crash — instead it shows and speaks: `"Sorry, but there is no microphone"`.
* **Quick Playback:** Play or stop your latest recording right inside the app.

---

## Technical Overview

| Parameter | Value |
| :--- | :--- |
| **Target Minimum** | Android 3.0+ (SDK / API 11) |
| **Builder** | Sketchware Pro |
| **Audio Format** | `.m4a` (MPEG-4 container, AAC encoder) |
| **Permissions** | `RECORD_AUDIO`, `WRITE_EXTERNAL_STORAGE` (when needed) |

---

## Documentation & Legal

* **Contributing:** [CONTRIBUTING.md](CONTRIBUTING.md)
* **License:** [MIT License](LICENSE)

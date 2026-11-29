# OldRecorder

[English](README.md) | [Українська](README.uk.md) | [Русский](README.ru.md) | [Deutsch](README.de.md) | [中文](README.zh.md) | [Français](README.fr.md) | [Español](README.es.md)

<p align="center">
  <img src="img/logo.png" alt="OldRecord logo" width="128" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android%203.0%2B-3DDC84?style=flat-square" alt="Android 3.0+" />
  <img src="https://img.shields.io/badge/Built%20with-Sketchware%20Pro-0288D1?style=flat-square" alt="Sketchware Pro" />
  <img src="https://img.shields.io/badge/Format-.m4a%20(AAC)-FF6F00?style=flat-square" alt="M4A AAC" />
  <img src="https://img.shields.io/badge/Languages-7%20Locales-8E24AA?style=flat-square" alt="7 Languages" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT License" />
</p>

<p align="center">
  Minimalist voice recorder for Android built with Sketchware Pro, targeting Android 3.0+ (API 11).
</p>

---

## Screenshots

<p align="center">
  <img src="img/screenshot.png" alt="OldRecord main screen" width="240" />
  <img src="img/screenshot1.png" alt="OldRecord recording or playback screen" width="240" />
  <img src="img/screenshot2.png" alt="OldRecord settings screen" width="240" />
  <img src="img/screenshot3.png" alt="OldRecord recordings or permissions screen" width="240" />
  <img src="img/screenshot4.png" alt="OldRecord additional screen" width="240" />
</p>

---

## Features

- Records audio in `.m4a` (AAC) format with selectable quality presets and audio sources.
- Automatically creates the `OldRecord` folder inside `Download` (with safe fallback storage if external public write is restricted).
- Checks microphone availability and handles missing or unavailable microphones without crashing, showing and speaking: `"Sorry, but there is no microphone"`.
- Supports 7 interface languages: English, Ukrainian, Russian, German, Chinese, French, and Spanish.
- Includes playback support for recordings, keep screen on toggle during recording, and settings reset.

---

## Requirements & Permissions

- **Minimum target:** Android 3.0 (SDK / API 11).
- **Permissions:**
  - `android.permission.RECORD_AUDIO`
  - `android.permission.WRITE_EXTERNAL_STORAGE` (when saving to public storage / older Android versions)

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

This project is licensed under the [MIT License](LICENSE).

# OldRecord

[English](README.md) | [Українська](README.uk.md) | [Русский](README.ru.md)

<p align="center">
  <img src="img/logo.png" alt="OldRecord logo" width="128" />
</p>

Minimalist voice recorder for Android built with Sketchware Pro, targeting Android 3.0+ (API 11).

## Screenshots

<p align="center">
  <img src="img/screenshot.png" alt="OldRecord main screen" width="280" />
  <img src="img/screenshot1.png" alt="OldRecord recording or playback screen" width="280" />
</p>

## Features
- Records audio in `.m4a` (AAC) format.
- Automatically creates the `OldRecord` folder inside `Download` (with safe fallback storage if external public write is restricted).
- Checks microphone availability and handles missing or unavailable microphones without crashing, showing and speaking: `"Sorry, but there is no microphone"`.
- Includes playback support for the latest recording.

## Requirements & Permissions
- Minimum target: Android 3.0 (SDK / API 11).
- Permissions:
  - `android.permission.RECORD_AUDIO`
  - `android.permission.WRITE_EXTERNAL_STORAGE` (when saving to public storage / older Android versions)

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License
This project is licensed under the [MIT License](LICENSE).

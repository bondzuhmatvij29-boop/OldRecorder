# OldRecord

[English](README.md) | [Українська](README.uk.md) | [Русский](README.ru.md)

<p align="center">
  <img src="img/logo.png" alt="Логотип OldRecord" width="128" />
</p>

Минималистичный диктофон для Android, созданный в Sketchware Pro с ориентацией на Android 3.0+ (API 11).

## Скриншоты

<p align="center">
  <img src="img/screenshot.png" alt="Главный экран OldRecord" width="280" />
  <img src="img/screenshot1.png" alt="Экран записи или воспроизведения OldRecord" width="280" />
</p>

## Возможности
- Запись аудио в формат `.m4a` (AAC).
- Автоматическое создание папки `OldRecord` в `Download` (с безопасным резервным путём при ограничении записи в общее хранилище).
- Проверка наличия микрофона и защита от вылетов: если микрофона нет или он недоступен, приложение не падает, а выводит и озвучивает на английском: `"Sorry, but there is no microphone"`.
- Поддержка воспроизведения последней записи.

## Требования и разрешения
- Целевой минимум: Android 3.0 (SDK / API 11).
- Разрешения:
  - `android.permission.RECORD_AUDIO`
  - `android.permission.WRITE_EXTERNAL_STORAGE` (для сохранения в общее хранилище / на старых версиях Android)

## Участие в разработке
См. правила в [CONTRIBUTING.ru.md](CONTRIBUTING.ru.md).

## Лицензия
Проект распространяется по лицензии [MIT License](LICENSE).

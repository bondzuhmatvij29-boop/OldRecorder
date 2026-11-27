# OldRecord

[English](README.md) | [Українська](README.uk.md) | [Русский](README.ru.md)

<p align="center">
  <img src="img/logo.png" alt="Логотип OldRecord" width="128" />
</p>

Мінімалістичний диктофон для Android, створений у Sketchware Pro з орієнтацією на Android 3.0+ (API 11).

## Скріншоти

<p align="center">
  <img src="img/screenshot.png" alt="Головний екран OldRecord" width="280" />
  <img src="img/screenshot1.png" alt="Екран запису або відтворення OldRecord" width="280" />
</p>

## Можливості
- Запис аудіо у формат `.m4a` (AAC).
- Автоматичне створення папки `OldRecord` у `Download` (із безпечним резервним шляхом, якщо прямий запис у спільне сховище обмежений).
- Перевірка наявності мікрофона та захист від вильотів: якщо мікрофона немає або він недоступний, додаток не падає, а виводить і проговорює англійською: `"Sorry, but there is no microphone"`.
- Підтримка відтворення останнього записаного файлу.

## Вимоги та дозволи
- Цільовий мінімум: Android 3.0 (SDK / API 11).
- Дозволи:
  - `android.permission.RECORD_AUDIO`
  - `android.permission.WRITE_EXTERNAL_STORAGE` (для збереження у спільне сховище / на старіших версіях Android)

## Участь у розробці
Дивіться правила у [CONTRIBUTING.uk.md](CONTRIBUTING.uk.md).

## Ліцензія
Проєкт поширюється за ліцензією [MIT License](LICENSE).

# OldRecorder

[English](README.md) | [Українська](README.uk.md) | [Русский](README.ru.md) | [Deutsch](README.de.md) | [中文](README.zh.md) | [Français](README.fr.md) | [Español](README.es.md)

<p align="center">
  <img src="img/logo.png" alt="Логотип OldRecord" width="128" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Платформа-Android%203.0%2B-3DDC84?style=flat-square" alt="Android 3.0+" />
  <img src="https://img.shields.io/badge/Створено%20в-Sketchware%20Pro-0288D1?style=flat-square" alt="Sketchware Pro" />
  <img src="https://img.shields.io/badge/Формат-.m4a%20(AAC)-FF6F00?style=flat-square" alt="M4A AAC" />
  <img src="https://img.shields.io/badge/Мови-7%20мов-8E24AA?style=flat-square" alt="7 мов" />
  <img src="https://img.shields.io/badge/Ліцензія-MIT-blue?style=flat-square" alt="MIT License" />
</p>

<p align="center">
  Мінімалістичний диктофон для Android, створений у Sketchware Pro з підтримкою Android 3.0+ (API 11).
</p>

---

## Скріншоти

<p align="center">
  <img src="img/screenshot.png" alt="Головний екран OldRecord" width="240" />
  <img src="img/screenshot1.png" alt="Екран запису або відтворення OldRecord" width="240" />
  <img src="img/screenshot2.png" alt="Екран налаштувань OldRecord" width="240" />
  <img src="img/screenshot3.png" alt="Список записів або дозволи OldRecord" width="240" />
  <img src="img/screenshot4.png" alt="Додатковий екран OldRecord" width="240" />
</p>

---

## Можливості

- Записує аудіо у форматі `.m4a` (AAC) із вибором якості та джерела звуку.
- Автоматично створює папку `OldRecord` у каталозі `Download` (з безпечним резервним сховищем, якщо прямий запис у спільну пам'ять обмежено).
- Перевіряє доступність мікрофона та обробляє ситуації, коли мікрофон відсутній або зайнятий, без вильоту програми — показує й озвучує: `"Sorry, but there is no microphone"`.
- Підтримує 7 мов інтерфейсу: англійську, українську, російську, німецьку, китайську, французьку та іспанську.
- Підтримує відтворення записів, утримання екрана під час запису та скидання налаштувань.

---

## Вимоги та дозволи

- **Мінімальна версія:** Android 3.0 (SDK / API 11).
- **Дозволи:**
  - `android.permission.RECORD_AUDIO`
  - `android.permission.WRITE_EXTERNAL_STORAGE` (під час збереження у спільне сховище / на старіших версіях Android)

---

## Участь у розробці

Правила участі наведено у [CONTRIBUTING.md](CONTRIBUTING.md).

## Ліцензія

Проєкт поширюється за ліцензією [MIT License](LICENSE).

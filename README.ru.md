<div align="center">

<img src="img/logo.png" alt="Логотип OldRecord" width="128" />

# OldRecord

**Минималистичный диктофон для Android, созданный в Sketchware Pro**

![Android](https://img.shields.io/badge/Android-3.0%2B%20(API%2011)-3DDC84?logo=android&logoColor=white)
![Format](https://img.shields.io/badge/Аудио-.m4a%20%2F%20AAC-blue)
![License](https://img.shields.io/badge/Лицензия-MIT-yellow)

[English](README.md) · [Українська](README.uk.md) · [Русский](README.ru.md)

</div>

---

## Скриншоты

<p align="center">
  <img src="img/screenshot.png" alt="Главный экран OldRecord" width="260" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="img/screenshot1.png" alt="Экран записи или воспроизведения OldRecord" width="260" />
</p>

---

## Основные возможности

* **Запись в `.m4a` (AAC):** Сохраняет записи в компактном и совместимом формате.
* **Умная работа с папками:** Автоматически создаёт папку `OldRecord` в `Download`, а при ограничениях общего хранилища использует безопасный резервный путь.
* **Защита от вылетов без микрофона:** Проверяет наличие микрофона и безопасно обрабатывает ошибки записи. Если микрофона нет или он недоступен, приложение не вылетает, а выводит и озвучивает: `"Sorry, but there is no microphone"`.
* **Быстрое воспроизведение:** Позволяет прослушать или остановить последнюю запись прямо в приложении.

---

## Технические детали

| Параметр | Значение |
| :--- | :--- |
| **Минимальная версия** | Android 3.0+ (SDK / API 11) |
| **Среда сборки** | Sketchware Pro |
| **Формат звука** | `.m4a` (контейнер MPEG-4, кодек AAC) |
| **Разрешения** | `RECORD_AUDIO`, `WRITE_EXTERNAL_STORAGE` (при необходимости) |

---

## Документация и лицензия

* **Участие в разработке:** [CONTRIBUTING.ru.md](CONTRIBUTING.ru.md)
* **Лицензия:** [MIT License](LICENSE)

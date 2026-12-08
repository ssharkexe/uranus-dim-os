<div align="center">
  <img src="assets/service.jpg" width="720" alt="Uranus DIM OS — приборка SX11A3">
  <br>
  <img src="assets/Passion.png" width="720" alt="Тема Passion">
</div>

# Uranus DIM OS — прошивка приборки Geely Coolray SX11A3

**Uranus DIM OS** — модифицированная прошивка **цветной приборной панели (DIM)** Geely Coolray SX11A3: русский язык интерфейса, темы фонов день/ночь с праздничными и Passion, сервисный экран и навигация на приборке.

<div align="center">
  <img src="https://img.shields.io/badge/платформа-QNX%20·%20Kanzi-161b22?style=flat-square" alt="QNX · Kanzi">
  <img src="https://img.shields.io/badge/приборка-SX11A3%20цветная-388bfd?style=flat-square" alt="SX11A3">
  <img src="https://img.shields.io/badge/язык-Русский-3ddc84?style=flat-square" alt="Русский">
  <img src="https://img.shields.io/badge/релиз-v2.05.2-388bfd?style=flat-square" alt="Релиз v2.05.2">
</div>

## ✨ Возможности

| Раздел | Функция |
|--------|---------|
| **Русский язык** | Полный перевод интерфейса приборки |
| **Темы и фоны** | Набор тем день/ночь, праздничные фоны и Passion — переключение как на видео ниже |
| **Навигация** | Маршруты и карта прямо на приборке |
| **Сервисный экран** | Топливо, температура ОЖ, напряжение АКБ, пробег до ТО |
| **Приложения-компаньоны** | [Uranus](https://github.com/ssharkexe/uranus) и **Uranus Themes** — управление темами и функциями приборки |

## 🎬 Демо

| | |
|--------|---------|
| ![Русский интерфейс](assets/demo-1.gif) Русский интерфейс | ![Темы фонов и Passion](assets/demo-2.gif) Смена тем фонов и Passion |

## 📸 Скриншоты

| | |
|--------|---------|
| ![Корректные пропорции навигации](assets/nav.jpg) Корректные пропорции навигации | ![Сервисный экран](assets/service.jpg) Бак, ОЖ, АКБ, пробег до ТО |

## 🚗 Совместимость

- Цветные приборные панели **SX11A3**
- Приложения-компаньоны [**Uranus**](https://github.com/ssharkexe/uranus) и **Uranus Themes** (APK — в разделе [Releases](https://github.com/ssharkexe/uranus-dim-os/releases)) работают при наличии **root-прав на головном устройстве**; желательно (но не обязательно) наличие прошивки **Community**

## 📥 Установка

Готовые пакеты — в разделе [Releases](https://github.com/ssharkexe/uranus-dim-os/releases) (v2.05.2):

1. `app.sv` — в папку `release/` в корне флешки FAT32 → штатное USB-обновление приборки
2. `uranus-themes-magisk-1.2.29.zip` — приложение тем, устанавливается на ГУ как модуль Magisk (Magisk → Модули → Установить из хранилища → перезагрузка)
3. Для отката — `stock_app.sv` из того же релиза (перед установкой переименуйте в `app.sv`)

## 🔗 Связанные проекты

- [Uranus](https://github.com/ssharkexe/uranus) — приложение-компаньон для головного устройства
- [Uranus .SV packer](https://github.com/ssharkexe/uranus-sv-packer) — сборка и разборка пакетов `*.sv`

## 💖 Автор и поддержка

**by sharkexe** — [github.com/ssharkexe](https://github.com/ssharkexe)

Если проект полезен — поддержите разработку:

| Способ | Реквизит |
|--------|----------|
| CloudTips | [pay.cloudtips.ru/p/314c11cd](https://pay.cloudtips.ru/p/314c11cd) |
| USDT (TRC20) | `TXgD7ioVxnsvuQPwAo6LHVjCUQxM9exmjS` |
| USDT (ERC20) | `0x2CB9aF560B9F5785BF6B1712D63A103B44e7417B` |

## 💞 Благодарности

- **Мансур** — доработка графических ресурсов и тестирование
- **kkriegg** — помощь в тестировании и восстановлении

---

© 2026 sharkexe. Все права защищены.

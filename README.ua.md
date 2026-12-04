<div align="center">

<img src="assets/fakturnik_logo.png" width="92" alt="Fakturnik Logo" />

# Fakturnik — Польські е-фактури KSeF 2.0 і FA(3)

**Local-First десктопний (Windows 10/11) та мобільний (HTTPS + QR) застосунок для підприємців і бухгалтерів у Польщі.**

[🇬🇧 English](README.md) · [🇵🇱 Polski](README.pl.md) · **🇺🇦 Українська**

[![Release](https://img.shields.io/badge/Release-v3.6.0-4f46e5?style=for-the-badge)](https://github.com/santoni-star/fakturnik/releases/tag/v3.6.0)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0ea5e9?style=for-the-badge)](https://github.com/santoni-star/fakturnik/releases/latest)
[![KSeF](https://img.shields.io/badge/KSeF%202.0-FA(3)%201--0E-10b981?style=for-the-badge)](docs/KSEF_GUIDE.md)
[![Privacy](https://img.shields.io/badge/Local--First-Windows%20DPAPI-0f172a?style=for-the-badge)](PRIVACY.md)

<br/>

**[⬇️ Завантажити інсталятор Windows (`v3.6.0`)](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-Setup-3.6.0.exe)** &nbsp;•&nbsp; **[📦 Пакет Microsoft Store MSIX](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-v3.6.0-x64.msix)** &nbsp;•&nbsp; **[📚 Документація](docs/FEATURES.md)**

</div>

---

## Чому Fakturnik?

- **100% Local-First і приватність:** Усі сертифікати `.p12`, API-ключі, база даних SQLite та архів UPO зберігаються виключно на вашому ПК і шифруються через **Windows DPAPI** — жодної передачі бухгалтерських даних у сторонні хмари.
- **Повна підтримка KSeF 2.0 (`FA(3) 1-0E`):** Середовища `Test`, `Demo` та `Produkcja`, сертифікати Typ 1 і Typ 2 (`offline24` KOD II), XAdES-BES, Profil Zaufany та режим Multi-NIP для *biur rachunkowych*.
- **Безкоштовний офлайн OCR:** Вбудований RapidOCR ONNX + вирівнювання сканів OpenCV (`±8°`) + 8 шаблонів польських систем фактурування (`0 AI-кредитів`).
- **Експорт у бухгалтерські системи та банки:** **Fakturownia.pl**, **inFakt.pl**, **InsERT `.epp`**, **Comarch Optima XML**, **Sage Symfonia**, **`JPK_FA(4)`**, **Elixir-0 (`.pli`)** і банківські **QR-коди ZBP 2D**.

---

## Відео-демонстрація інтерфейсу (`v3.6.0`)

### Повний цикл роботи (End-to-End)
*Темна/світла тема, акцент і шрифт, налаштування NIP, офлайн OCR, звірка PDF/оригіналу, відправка в KSeF, чернетка e-mail, архів UPO та бухгалтерський експорт.*

<p align="center">
  <img src="assets/demos/05_full_end_to_end_story.webp" alt="Fakturnik — повний цикл роботи" width="100%" />
</p>

<details>
<summary><b>▶ 2. Живий PDF-перегляд, Pre-Flight перевірка та відправка в KSeF</b></summary>
<p align="center">
  <img src="assets/demos/02_live_pdf_preflight_send_ksef.webp" alt="Живий PDF-перегляд і відправка в KSeF" width="100%" />
</p>
<p align="right"><sub><a href="https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/02_live_pdf_preflight_send_ksef.webm">Завантажити повне відео .webm</a></sub></p>
</details>

<details>
<summary><b>▶ 3. Офлайн OCR-розпізнавання та Split-Screen звірка з оригіналом</b></summary>
<p align="center">
  <img src="assets/demos/03_offline_ocr_import_and_compare.webp" alt="Офлайн OCR і звірка з оригіналом" width="100%" />
</p>
<p align="right"><sub><a href="https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/03_offline_ocr_import_and_compare.webm">Завантажити повне відео .webm</a></sub></p>
</details>

<details>
<summary><b>▶ 4. Налаштування NIP (Biała Lista VAT), сертифікат .p12 та статус KSeF Test</b></summary>
<p align="center">
  <img src="assets/demos/01_onboarding_setup_ksef_test.webp" alt="Налаштування NIP і KSeF Test" width="100%" />
</p>
<p align="right"><sub><a href="https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/01_onboarding_setup_ksef_test.webm">Завантажити повне відео .webm</a></sub></p>
</details>

<details>
<summary><b>▶ 5. Мобільний доступ (QR + PIN), пакети експорту та База знань</b></summary>
<p align="center">
  <img src="assets/demos/04_mobile_qr_export_and_help.webp" alt="Мобільний доступ QR і експорти" width="100%" />
</p>
<p align="right"><sub><a href="https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/04_mobile_qr_export_and_help.webm">Завантажити повне відео .webm</a></sub></p>
</details>

---

## Скріншоти

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/editor_live_pdf.png" alt="Живий PDF-перегляд і редактор FA(3)" /><br/>
      <sub><b>Живий PDF-перегляд та редактор FA(3)</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/editor_mobile_qr.png" alt="Стартовий екран OCR та QR для телефона" /><br/>
      <sub><b>Стартовий екран: OCR + Mobile QR</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/ksef_health_ui.png" alt="Індикатор KSeF і таблиця фактур" /><br/>
      <sub><b>Індикатор з'єднання KSeF та таблиця фактур</b></sub>
    </td>
  </tr>
</table>

---

## Документація

- **[Повний опис можливостей (`FEATURES.md`)](docs/FEATURES.md)**
- **[Гайд із KSeF 2.0 і FA(3) (`KSEF_GUIDE.md`)](docs/KSEF_GUIDE.md)**
- **[Бухгалтерський і банківський експорт (`ACCOUNTING_EXPORTS.md`)](docs/ACCOUNTING_EXPORTS.md)**
- **[Мобільний доступ HTTPS + QR і Трей (`MOBILE_ACCESS.md`)](docs/MOBILE_ACCESS.md)**
- **[Політика конфіденційності (`PRIVACY.md`)](PRIVACY.md)**

---

## Завантаження (`v3.6.0`)

| Пакет | Система | Посилання |
| :--- | :--- | :---: |
| **Windows Installer (`.exe`)** | Windows 10 / 11 (x64) | [Завантажити `Fakturnik-Setup-3.6.0.exe`](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-Setup-3.6.0.exe) |
| **Microsoft Store Package (`.msix`)** | Windows 10 2004+ / Windows 11 (x64) | [Завантажити `Fakturnik-v3.6.0-x64.msix`](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-v3.6.0-x64.msix) |
| **Portable ZIP (`onedir`)** | Windows 10 / 11 (x64, без встановлення) | [Завантажити `Fakturnik-win64-onedir.zip`](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-win64-onedir.zip) |

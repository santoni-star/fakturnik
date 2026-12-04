<div align="center">

<img src="assets/fakturnik_logo.png" width="84" alt="Fakturnik" />

# Fakturnik — Faktury KSeF FA(3) `v3.6.0`

**🇺🇦 Українська** · [🇵🇱 Polski](README.pl.md) · [🇬🇧 English](README.en.md) · [🔒 Privacy Policy](PRIVACY.md)

[![Release](https://img.shields.io/badge/Release-v3.6.0-4f46e5?style=for-the-badge)](https://github.com/santoni-star/fakturnik/releases/tag/v3.6.0)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011-0ea5e9?style=for-the-badge)](https://github.com/santoni-star/fakturnik/releases/latest)
[![Schema](https://img.shields.io/badge/KSeF%202.0-FA(3)%201--0E-10b981?style=for-the-badge)](#1-повний-цикл-ksef-20-test--demo--produkcja)
[![Privacy](https://img.shields.io/badge/Local--First-Windows%20DPAPI-0f172a?style=for-the-badge)](PRIVACY.md)

**Local-First** десктопний (Windows 10/11) та мобільний (**HTTPS + QR**) застосунок для підприємців і бухгалтерів у Польщі (**JDG**, **Sp. z o.o.**, *biura rachunkowe*), створений для повної роботи з **KSeF 2.0** та структурою е-фактур **FA(3) (`1-0E`)**.

Усі сертифікати `.p12`, API-ключі, база даних SQLite та архів документів UPO зберігаються **виключно локально** на вашому комп'ютері та шифруються через **Windows DPAPI** — без передачі бухгалтерських даних у сторонні хмари.

[⬇️ Завантажити інсталятор (`Fakturnik-Setup-3.6.0.exe`)](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-Setup-3.6.0.exe) · [📦 Всі файли релізу (`v3.6.0`)](https://github.com/santoni-star/fakturnik/releases/tag/v3.6.0)

</div>

---

## Завантаження (`v3.6.0`)

| Формат | Опис | Посилання |
| :--- | :--- | :---: |
| **Windows Installer (`.exe`)** | Стандартний інсталятор для Windows 10/11 (x64) | [Завантажити `Fakturnik-Setup-3.6.0.exe`](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-Setup-3.6.0.exe) |
| **Microsoft Store (`.msix`)** | Пакет MSIX (Windows 10 2004+ / Windows 11) | [Завантажити `Fakturnik-v3.6.0-x64.msix`](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-v3.6.0-x64.msix) |
| **Portable ZIP (`onedir`)** | Готовий архів без встановлення | [Завантажити `Fakturnik-win64-onedir.zip`](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-win64-onedir.zip) |

---

## Скріншоти інтерфейсу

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
      <img src="assets/ksef_health_ui.png" alt="Індикатор KSeF і темна/світла тема" /><br/>
      <sub><b>Індикатор з'єднання KSeF та таблиця фактур</b></sub>
    </td>
  </tr>
</table>

---

## Відео-демонстрації інтерфейсу (`v3.6.0`)

### Повний цикл роботи (End-to-End)
*Темна тема, акцент, шрифт, NIP, офлайн OCR, звірка PDF/оригіналу, відправка в KSeF, e-mail, архів UPO та бухгалтерський експорт.*

https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/05_full_end_to_end_story.webm

<details>
<summary><b>▶ 2. Живий PDF-перегляд, Pre-Flight перевірка та відправка в KSeF</b></summary>

https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/02_live_pdf_preflight_send_ksef.webm

</details>

<details>
<summary><b>▶ 3. Офлайн OCR-розпізнавання та Split-Screen звірка з оригіналом</b></summary>

https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/03_offline_ocr_import_and_compare.webm

</details>

<details>
<summary><b>▶ 4. Налаштування NIP (Biała Lista VAT), сертифікат .p12 та статус KSeF Test</b></summary>

https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/01_onboarding_setup_ksef_test.webm

</details>

<details>
<summary><b>▶ 5. Мобільний доступ (QR + PIN), пакети експорту та База знань</b></summary>

https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/04_mobile_qr_export_and_help.webm

</details>

---

## Основні можливості

### 1. Повний цикл KSeF 2.0 (`Test` / `Demo` / `Produkcja`)
- **Живий індикатор з'єднання з KSeF:** крапка статусу у верхній панелі показує стан підключення в реальному часі (онлайн, без `.p12` сертифіката або офлайн) із затримкою та повторною перевіркою за кліком.
- **Автентифікація:** сертифікати KSeF **Typ 1** (API), **Typ 2** (`offline24` / KOD II), кваліфіковані підписи (`.p12` / `.pfx`, **XAdES-BES**) та вхід через **Profil Zaufany**.
- **Надсилання та прийом:** поодиноке та пакетне відправлення, синхронізація вхідних і вихідних фактур (`Subject1`, `Subject2`, `Subject3`), автоповтор при `429` і `5xx`.
- **Мульти-NIP для Biuro Rachunkowe:** керування багатьма профілями платників, завантаження реквізитів з **Biała Lista VAT**, масова синхронізація всіх NIP.

### 2. Автоматичне завантаження та локальний архів UPO
- Фонове отримання `Numer KSeF` та **UPO** одразу після відправки.
- Збереження повного комплекту у `{NIP}/{YYYY-MM}/`: офіційний XML фактури, 1-сторінковий PDF, **`_UPO.xml`** і **`_UPO.pdf`**, а також вивантаження **`archiwum_upo_{NIP}.zip`** із реєстром `MANIFEST_UPO.csv`.

### 3. Редактор FA(3) (`1-0E`), Живий PDF-перегляд і Валідатор
- **3-рівнева Pre-Flight перевірка:** офіційна XSD-валідація `FA3_schemat.xsd` + понад 20 семантичних правил (`JST`, `GV`, `StanPrzed=1`, курси валют, `MPP`, `GTU_01..13`, перевірка дублікатів) із червоною підсвіткою проблемних полів.
- Автонумерація `FV/RRRR/MM/NNN`, дублювання та коректа **KOR** в 1 клік, `Miejsce wystawienia (P_1M)`, режим **`offline24`**, миттєва підготовка `.eml` із PDF для клієнта.

### 4. Локальний Smart Import (Офлайн OCR + Excel/CSV + XML)
- **Офлайн OCR (`0 AI-кредитів`):** розпізнавання PNG/JPG і багатосторінкових PDF через **RapidOCR ONNX** та **OpenCV** (автовирівнювання `±8°`, `CLAHE`, рендер `2.5x`).
- **8 шаблонів польських систем:** Comarch Optima, Fakturownia, iFirma, inFakt, InsERT Subiekt, Symfonia, wFirma та універсальний шаблон.
- Імпорт **Excel (`.xlsx`)**, **CSV** (`UTF-8`/`CP1250`), **XML FA(3)**, **HTML/EML/DOCX**, а також розділення багатосторінкового PDF (`Split PDF`).

### 5. Бухгалтерський і банківський експорт
- **Fakturownia.pl та inFakt.pl:** пряма інтеграція через **REST API**, профілі **CSV** та **JSON**.
- **Польські стандарти:** **InsERT GT / Rewizor / nexo PRO** (`.epp`), **Comarch Optima XML**, **Sage Symfonia FK**, **JPK_FA(4) XML**, банківський пакет **Elixir-0 (`.pli`)** і **QR-коди ZBP 2D**.

### 6. Мобільний доступ (HTTPS + QR) та Системний трей
- Підключення смартфона або планшета через **Cloudflare Quick Tunnel (HTTPS)**, **Tailscale VPN** або **LAN Wi-Fi** за одноразовим QR-кодом і 6-значним PIN.

### 7. Безпека, Персоналізація та База знань
- Інтерфейс **PL / UA / EN**, світла/темна/системна тема, кастомні акценти, вбудована офлайн База знань із 26 прикладами FA(3), шифрування через **Windows DPAPI** та ACID-бекап SQLite.

---

## Історія релізів

- **`v3.6.0` (2026-12-03):** Ребрендинг у **Fakturnik**, інсталятор `Fakturnik-Setup-3.6.0.exe` та пакет `MSIX` для Microsoft Store, OpenCV Deskew + CLAHE для офлайн OCR, парсинг Markdown-таблиць, неблокуюча відправка `.eml`.
- **`v3.5.x` (2026-12-02 — 2026-12-03):** Живий PDF-перегляд, інтеграція Fakturownia/inFakt API, автоархів UPO, латинська модель PP-OCR ONNX, живий статус KSeF, перероблений сайдбар та налаштування.
- **`v3.1.0` – `v3.4.1` (2026-11-23 — 2026-11-25):** Ядро KSeF 2.0 + FA(3) 1-0E, XAdES / Profil Zaufany, `offline24` KOD II, NBP/VIES/Biała Lista, InsERT `.epp`, Comarch XML, JPK_FA(4), Elixir-0, QR ZBP 2D, мобільний доступ HTTPS+QR.

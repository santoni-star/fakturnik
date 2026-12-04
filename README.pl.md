<div align="center">

<img src="assets/fakturnik_logo.png" width="92" alt="Fakturnik Logo" />

# Fakturnik — Faktury KSeF 2.0 i FA(3)

**Aplikacja Local-First (Windows 10/11 + Mobile HTTPS/QR) do kompleksowej obsługi polskiego KSeF 2.0 i e-faktur FA(3) dla firm oraz biur rachunkowych.**

[🇬🇧 English](README.md) · **🇵🇱 Polski** · [🇺🇦 Українська](README.ua.md)

[![Release](https://img.shields.io/badge/Release-v3.6.0-4f46e5?style=for-the-badge)](https://github.com/santoni-star/fakturnik/releases/tag/v3.6.0)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0ea5e9?style=for-the-badge)](https://github.com/santoni-star/fakturnik/releases/latest)
[![KSeF](https://img.shields.io/badge/KSeF%202.0-FA(3)%201--0E-10b981?style=for-the-badge)](docs/KSEF_GUIDE.md)
[![Privacy](https://img.shields.io/badge/Local--First-Windows%20DPAPI-0f172a?style=for-the-badge)](PRIVACY.md)

<br/>

**[⬇️ Pobierz instalator Windows (`v3.6.0`)](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-Setup-3.6.0.exe)** &nbsp;•&nbsp; **[📦 Pakiet Microsoft Store MSIX](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-v3.6.0-x64.msix)** &nbsp;•&nbsp; **[📚 Dokumentacja](docs/FEATURES.md)**

</div>

---

## Dlaczego Fakturnik?

- **100% Local-First i prywatność:** Wszystkie certyfikaty `.p12`, klucze API, baza SQLite oraz archiwum UPO pozostają wyłącznie na Twoim komputerze, szyfrowane przez **Windows DPAPI** — bez wysyłania danych księgowych do obcych chmur.
- **Pełna zgodność z KSeF 2.0 (`FA(3) 1-0E`):** Środowiska `Test`, `Demo` i `Produkcja`, certyfikaty Typ 1 i Typ 2 (`offline24` KOD II), XAdES-BES, Profil Zaufany oraz tryb Multi-NIP dla biur rachunkowych.
- **Darmowy Offline OCR:** Wbudowany RapidOCR ONNX + prostowanie skanów OpenCV (`±8°`) + 8 szablonów polskich systemów fakturowania (`0 kredytów AI`).
- **Gotowy eksport do księgowości i banków:** **Fakturownia.pl**, **inFakt.pl**, **InsERT `.epp`**, **Comarch Optima XML**, **Sage Symfonia**, **`JPK_FA(4)`**, **Elixir-0 (`.pli`)** oraz kody płatności **QR ZBP 2D**.

---

## Prezentacja interfejsu (`v3.6.0`)

### Pełny cykl pracy (End-to-End)
*Ciemny/jasny motyw, kolor akcentu i czcionki, konfiguracja NIP, offline OCR, porównanie PDF/oryginału, wysyłka do KSeF, szkic e-mail, archiwum UPO i eksport księgowy.*

<p align="center">
  <img src="assets/demos/05_full_end_to_end_story.webp" alt="Fakturnik — pełny cykl pracy" width="100%" />
</p>

<details>
<summary><b>▶ 2. Podgląd PDF na żywo, walidacja Pre-Flight i wysyłka do KSeF</b></summary>
<p align="center">
  <img src="assets/demos/02_live_pdf_preflight_send_ksef.webp" alt="Podgląd PDF na żywo i wysyłka do KSeF" width="100%" />
</p>
<p align="right"><sub><a href="https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/02_live_pdf_preflight_send_ksef.webm">Pobierz pełne wideo .webm</a></sub></p>
</details>

<details>
<summary><b>▶ 3. Offline OCR i porównanie z oryginałem (Split-Screen)</b></summary>
<p align="center">
  <img src="assets/demos/03_offline_ocr_import_and_compare.webp" alt="Offline OCR i porównanie z oryginałem" width="100%" />
</p>
<p align="right"><sub><a href="https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/03_offline_ocr_import_and_compare.webm">Pobierz pełne wideo .webm</a></sub></p>
</details>

<details>
<summary><b>▶ 4. Konfiguracja NIP (Biała Lista VAT), certyfikat .p12 i status KSeF Test</b></summary>
<p align="center">
  <img src="assets/demos/01_onboarding_setup_ksef_test.webp" alt="Konfiguracja NIP i KSeF Test" width="100%" />
</p>
<p align="right"><sub><a href="https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/01_onboarding_setup_ksef_test.webm">Pobierz pełne wideo .webm</a></sub></p>
</details>

<details>
<summary><b>▶ 5. Dostęp mobilny (QR + PIN), pakiety eksportu i Baza wiedzy</b></summary>
<p align="center">
  <img src="assets/demos/04_mobile_qr_export_and_help.webp" alt="Dostęp mobilny QR i eksporty" width="100%" />
</p>
<p align="right"><sub><a href="https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/04_mobile_qr_export_and_help.webm">Pobierz pełne wideo .webm</a></sub></p>
</details>

---

## Zrzuty ekranu

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/editor_live_pdf.png" alt="Podgląd PDF na żywo i edytor FA(3)" /><br/>
      <sub><b>Podgląd PDF na żywo i edytor FA(3)</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/editor_mobile_qr.png" alt="Ekran startowy OCR oraz QR" /><br/>
      <sub><b>Ekran startowy: OCR + Mobile QR</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/ksef_health_ui.png" alt="Status połączenia KSeF i tabela faktur" /><br/>
      <sub><b>Status połączenia KSeF i tabela faktur</b></sub>
    </td>
  </tr>
</table>

---

## Dokumentacja

- **[Pełny opis funkcji (`FEATURES.md`)](docs/FEATURES.md)**
- **[Przewodnik KSeF 2.0 i FA(3) (`KSEF_GUIDE.md`)](docs/KSEF_GUIDE.md)**
- **[Eksporty księgowe i bankowe (`ACCOUNTING_EXPORTS.md`)](docs/ACCOUNTING_EXPORTS.md)**
- **[Dostęp mobilny HTTPS + QR i Tray (`MOBILE_ACCESS.md`)](docs/MOBILE_ACCESS.md)**
- **[Polityka prywatności (`PRIVACY.md`)](PRIVACY.md)**

---

## Pobieranie (`v3.6.0`)

| Pakiet | System | Link |
| :--- | :--- | :---: |
| **Instalator Windows (`.exe`)** | Windows 10 / 11 (x64) | [Pobierz `Fakturnik-Setup-3.6.0.exe`](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-Setup-3.6.0.exe) |
| **Pakiet Microsoft Store (`.msix`)** | Windows 10 2004+ / Windows 11 (x64) | [Pobierz `Fakturnik-v3.6.0-x64.msix`](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-v3.6.0-x64.msix) |
| **Portable ZIP (`onedir`)** | Windows 10 / 11 (x64, bez instalacji) | [Pobierz `Fakturnik-win64-onedir.zip`](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-win64-onedir.zip) |

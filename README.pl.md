<div align="center">

<img src="assets/fakturnik_logo.png" width="84" alt="Fakturnik" />

# Fakturnik — Faktury KSeF FA(3) `v3.6.0`

[🇬🇧 English](README.md) · **🇵🇱 Polski** · [🇺🇦 Українська](README.ua.md) · [🔒 Polityka prywatności](PRIVACY.md)

[![Release](https://img.shields.io/badge/Release-v3.6.0-4f46e5?style=for-the-badge)](https://github.com/santoni-star/fakturnik/releases/tag/v3.6.0)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011-0ea5e9?style=for-the-badge)](https://github.com/santoni-star/fakturnik/releases/latest)
[![Schema](https://img.shields.io/badge/KSeF%202.0-FA(3)%201--0E-10b981?style=for-the-badge)](#główne-możliwości)
[![Privacy](https://img.shields.io/badge/Local--First-Windows%20DPAPI-0f172a?style=for-the-badge)](PRIVACY.md)

Aplikacja **Local-First** dla systemu Windows (10/11) oraz urządzeń mobilnych (**HTTPS + QR**) dla polskich przedsiębiorców (**JDG**, **Sp. z o.o.**) i **biur rachunkowych** — pełna obsługa **KSeF 2.0** oraz struktury e-faktur **FA(3) (`1-0E`)**.

Wszystkie certyfikaty `.p12`, klucze API, baza SQLite oraz archiwum UPO są przechowywane **wyłącznie lokalnie** i szyfrowane za pomocą **Windows DPAPI**.

[⬇️ Pobierz instalator (`Fakturnik-Setup-3.6.0.exe`)](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-Setup-3.6.0.exe) · [📦 Wszystkie pliki wydania (`v3.6.0`)](https://github.com/santoni-star/fakturnik/releases/tag/v3.6.0)

</div>

---

## Pobieranie (`v3.6.0`)

| Format | Opis | Pobierz |
| :--- | :--- | :---: |
| **Instalator Windows (`.exe`)** | Standardowy instalator dla Windows 10/11 (x64) | [Pobierz `Fakturnik-Setup-3.6.0.exe`](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-Setup-3.6.0.exe) |
| **Microsoft Store (`.msix`)** | Pakiet MSIX (Windows 10 2004+ / Windows 11) | [Pobierz `Fakturnik-v3.6.0-x64.msix`](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-v3.6.0-x64.msix) |
| **Portable ZIP (`onedir`)** | Wersja przenośna bez instalacji | [Pobierz `Fakturnik-win64-onedir.zip`](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-win64-onedir.zip) |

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

## Wideo-prezentacje interfejsu (`v3.6.0`)

### Pełny cykl pracy (End-to-End)
*Ciemny motyw, akcent, czcionka, NIP, offline OCR, podgląd PDF/oryginału, wysyłka do KSeF, e-mail, archiwum UPO oraz eksport księgowy.*

https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/05_full_end_to_end_story.webm

<details>
<summary><b>▶ 2. Podgląd PDF na żywo, walidacja Pre-Flight i wysyłka do KSeF</b></summary>

https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/02_live_pdf_preflight_send_ksef.webm

</details>

<details>
<summary><b>▶ 3. Offline OCR i porównanie z oryginałem (Split-Screen)</b></summary>

https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/03_offline_ocr_import_and_compare.webm

</details>

<details>
<summary><b>▶ 4. Konfiguracja NIP (Biała Lista VAT), certyfikat .p12 i status KSeF Test</b></summary>

https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/01_onboarding_setup_ksef_test.webm

</details>

<details>
<summary><b>▶ 5. Dostęp mobilny (QR + PIN), pakiety eksportu i Baza wiedzy</b></summary>

https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/04_mobile_qr_export_and_help.webm

</details>

---

## Główne możliwości

- **Pełny cykl KSeF 2.0 (`Test` / `Demo` / `Produkcja`):** certyfikaty Typ 1 / Typ 2 (`offline24` KOD II), XAdES-BES, Profil Zaufany, Multi-NIP dla biur rachunkowych, wskaźnik statusu KSeF na żywo.
- **Automatyczne archiwum UPO:** pobieranie `Numer KSeF` oraz UPO w tle i zapis kompletu plików (`XML + PDF + _UPO.xml + _UPO.pdf`) w `{NIP}/{YYYY-MM}/` + eksport `archiwum_upo_{NIP}.zip`.
- **Edytor FA(3) `1-0E` + Podgląd PDF na żywo:** walidacja XSD + ponad 20 reguł semantycznych (`JST`, `GV`, `StanPrzed=1`, `MPP`, `GTU_01..13`), korekty **KOR** w 1 klik, `P_1M`, szybkie szkice `.eml` z załącznikiem PDF.
- **Offline OCR (`0 kredytów AI`):** RapidOCR ONNX + OpenCV (automatyczne prostowanie skanów `±8°`, `CLAHE`), 8 szablonów polskich systemów fakturowania, import Excel/CSV/XML/HTML/DOCX i podział wielostronicowych PDF.
- **Eksport księgowy i bankowy:** bezpośrednie API **Fakturownia.pl** i **inFakt.pl**, **InsERT `.epp`**, **Comarch Optima XML**, **Sage Symfonia**, **JPK_FA(4)**, **Elixir-0 (`.pli`)** i **QR ZBP 2D**.
- **Biała Lista VAT, NBP API, EU VIES, dostęp mobilny HTTPS + QR, zasobnik systemowy Windows (Tray) oraz interfejs PL / UA / EN.**

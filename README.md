<div align="center">

<img src="assets/fakturnik_logo.png" width="84" alt="Fakturnik" />

# Fakturnik — Polish KSeF FA(3) E-Invoicing `v3.6.0`

**🇬🇧 English** · [🇵🇱 Polski](README.pl.md) · [🇺🇦 Українська](README.ua.md) · [🔒 Privacy Policy](PRIVACY.md)

[![Release](https://img.shields.io/badge/Release-v3.6.0-4f46e5?style=for-the-badge)](https://github.com/santoni-star/fakturnik/releases/tag/v3.6.0)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011-0ea5e9?style=for-the-badge)](https://github.com/santoni-star/fakturnik/releases/latest)
[![Schema](https://img.shields.io/badge/KSeF%202.0-FA(3)%201--0E-10b981?style=for-the-badge)](#key-features)
[![Privacy](https://img.shields.io/badge/Local--First-Windows%20DPAPI-0f172a?style=for-the-badge)](PRIVACY.md)

**Local-First** Windows (10/11) desktop & mobile (**HTTPS + QR**) application for Polish businesses (**JDG**, **Sp. z o.o.**) and **accounting offices**, built for **KSeF 2.0** and **FA(3) (`1-0E`)** e-invoices.

All `.p12` certificates, API keys, SQLite database, and UPO archives stay **100% local** on your machine, encrypted with **Windows DPAPI**.

[⬇️ Download Installer (`Fakturnik-Setup-3.6.0.exe`)](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-Setup-3.6.0.exe) · [📦 All Release Assets (`v3.6.0`)](https://github.com/santoni-star/fakturnik/releases/tag/v3.6.0)

</div>

---

## Downloads (`v3.6.0`)

| Package | Description | Download |
| :--- | :--- | :---: |
| **Windows Installer (`.exe`)** | Standard Windows 10/11 (x64) installer | [Download `Fakturnik-Setup-3.6.0.exe`](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-Setup-3.6.0.exe) |
| **Microsoft Store (`.msix`)** | MSIX package (Windows 10 2004+ / Windows 11) | [Download `Fakturnik-v3.6.0-x64.msix`](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-v3.6.0-x64.msix) |
| **Portable ZIP (`onedir`)** | Ready-to-run archive without installation | [Download `Fakturnik-win64-onedir.zip`](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-win64-onedir.zip) |

---

## Interface Screenshots

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/editor_live_pdf.png" alt="Live PDF Preview and FA(3) Editor" /><br/>
      <sub><b>Live PDF Preview & FA(3) Editor</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/editor_mobile_qr.png" alt="OCR & Mobile QR Start Screen" /><br/>
      <sub><b>Start Screen: OCR + Mobile QR</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/ksef_health_ui.png" alt="KSeF Health Indicator and Invoice Table" /><br/>
      <sub><b>KSeF Live Health & Invoice Table</b></sub>
    </td>
  </tr>
</table>

---

## Interface Video Demos (`v3.6.0`)

### Full End-to-End Workflow
*Dark theme, accent color, font sizing, NIP setup, offline OCR, PDF/original compare, KSeF submission, email draft, UPO archive, and accounting export.*

https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/05_full_end_to_end_story.webm

<details>
<summary><b>▶ 2. Live PDF Preview, Pre-Flight Check & KSeF Submission</b></summary>

https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/02_live_pdf_preflight_send_ksef.webm

</details>

<details>
<summary><b>▶ 3. Offline OCR Recognition & Split-Screen Original Comparison</b></summary>

https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/03_offline_ocr_import_and_compare.webm

</details>

<details>
<summary><b>▶ 4. NIP Onboarding (Biała Lista VAT), .p12 Certificate & KSeF Test Status</b></summary>

https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/01_onboarding_setup_ksef_test.webm

</details>

<details>
<summary><b>▶ 5. Mobile QR + PIN Access, Export Bundles & Offline Knowledge Base</b></summary>

https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/04_mobile_qr_export_and_help.webm

</details>

---

## Key Features

- **Full KSeF 2.0 Lifecycle (`Test` / `Demo` / `Produkcja`):** Type 1 & Type 2 (`offline24` KOD II) certificates, XAdES-BES, Profil Zaufany, Multi-NIP management, live KSeF health indicator.
- **Automatic UPO Archive:** background retrieval of `Numer KSeF` and UPO with structured local storage (`XML + PDF + _UPO.xml + _UPO.pdf`) and ZIP manifest export.
- **FA(3) `1-0E` Editor & Live PDF Preview:** official XSD + 20+ semantic Pre-Flight rules (`JST`, `GV`, `StanPrzed=1`, `MPP`, `GTU_01..13`), 1-click `KOR` corrections, `P_1M`, instant `.eml` drafts with PDF attachment.
- **Offline OCR (`0 AI credits`):** RapidOCR ONNX + OpenCV deskew (`±8°`) and `CLAHE`, 8 Polish invoice templates, Excel/CSV/XML/HTML/DOCX import, and multi-page PDF splitting.
- **Accounting & Banking Exports:** Fakturownia.pl & inFakt.pl REST API, InsERT `.epp`, Comarch Optima XML, Sage Symfonia, `JPK_FA(4)`, Elixir-0 (`.pli`), and ZBP 2D payment QR codes.
- **Biała Lista VAT, NBP FX API, EU VIES, Mobile HTTPS + QR access, Windows System Tray, and PL / UA / EN localization.**

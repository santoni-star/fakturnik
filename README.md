<div align="center">

<img src="assets/fakturnik_logo.png" width="92" alt="Fakturnik Logo" />

# Fakturnik — Polish KSeF 2.0 & FA(3) E-Invoicing

**Local-First desktop (Windows 10/11) and mobile (HTTPS + QR) e-invoicing suite for Polish businesses and accounting offices.**

**🇬🇧 English** · [🇵🇱 Polski](README.pl.md) · [🇺🇦 Українська](README.ua.md)

[![Release](https://img.shields.io/badge/Release-v3.6.0-4f46e5?style=for-the-badge)](https://github.com/santoni-star/fakturnik/releases/tag/v3.6.0)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0ea5e9?style=for-the-badge)](https://github.com/santoni-star/fakturnik/releases/latest)
[![KSeF](https://img.shields.io/badge/KSeF%202.0-FA(3)%201--0E-10b981?style=for-the-badge)](docs/KSEF_GUIDE.md)
[![Privacy](https://img.shields.io/badge/Local--First-Windows%20DPAPI-0f172a?style=for-the-badge)](PRIVACY.md)

<br/>

**[⬇️ Download Windows Installer (`v3.6.0`)](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-Setup-3.6.0.exe)** &nbsp;•&nbsp; **[📦 Microsoft Store MSIX](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-v3.6.0-x64.msix)** &nbsp;•&nbsp; **[📚 Documentation](docs/FEATURES.md)**

</div>

---

## Why Fakturnik?

- **100% Local-First & Private:** All `.p12` certificates, API keys, SQLite databases, and UPO archives stay exclusively on your Windows machine, encrypted with **Windows DPAPI** — zero accounting data in third-party clouds.
- **Full KSeF 2.0 Compliance (`FA(3) 1-0E`):** Supports `Test`, `Demo`, and `Produkcja`, Type 1 & Type 2 (`offline24` KOD II) certificates, XAdES-BES, Profil Zaufany, and Multi-NIP management for *biura rachunkowe*.
- **Zero-Cost Offline OCR:** Built-in RapidOCR ONNX + OpenCV deskew (`±8°`) + 8 Polish invoice templates — recognize scanned PDFs and photos locally with `0 AI credits`.
- **Direct Polish Accounting & Banking:** Native exports for **Fakturownia.pl**, **inFakt.pl**, **InsERT `.epp`**, **Comarch Optima XML**, **Sage Symfonia**, **`JPK_FA(4)`**, **Elixir-0 (`.pli`)**, and **ZBP 2D** payment QR codes.

---

## Interface Demo (`v3.6.0`)

### Full End-to-End Workflow
*Dark/light theme, custom accent & font, NIP onboarding, offline OCR, PDF/original split-screen compare, KSeF submission, email draft, UPO archive, and accounting export.*

<p align="center">
  <img src="assets/demos/05_full_end_to_end_story.webp" alt="Fakturnik Full End-to-End Workflow Demo" width="100%" />
</p>

<details>
<summary><b>▶ 2. Live PDF Preview, Pre-Flight Validation & KSeF Submission</b></summary>
<p align="center">
  <img src="assets/demos/02_live_pdf_preflight_send_ksef.webp" alt="Live PDF Preview and KSeF Submission" width="100%" />
</p>
<p align="right"><sub><a href="https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/02_live_pdf_preflight_send_ksef.webm">Download full-HD .webm</a></sub></p>
</details>

<details>
<summary><b>▶ 3. Offline OCR Recognition & Split-Screen Original Comparison</b></summary>
<p align="center">
  <img src="assets/demos/03_offline_ocr_import_and_compare.webp" alt="Offline OCR and Split-Screen Compare" width="100%" />
</p>
<p align="right"><sub><a href="https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/03_offline_ocr_import_and_compare.webm">Download full-HD .webm</a></sub></p>
</details>

<details>
<summary><b>▶ 4. NIP Onboarding (Biała Lista VAT), .p12 Certificate & KSeF Test Status</b></summary>
<p align="center">
  <img src="assets/demos/01_onboarding_setup_ksef_test.webp" alt="NIP Onboarding and KSeF Test Setup" width="100%" />
</p>
<p align="right"><sub><a href="https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/01_onboarding_setup_ksef_test.webm">Download full-HD .webm</a></sub></p>
</details>

<details>
<summary><b>▶ 5. Mobile QR + PIN Access, Export Bundles & Offline Knowledge Base</b></summary>
<p align="center">
  <img src="assets/demos/04_mobile_qr_export_and_help.webp" alt="Mobile QR Access and Accounting Exports" width="100%" />
</p>
<p align="right"><sub><a href="https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/04_mobile_qr_export_and_help.webm">Download full-HD .webm</a></sub></p>
</details>

---

## Screenshots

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

## Documentation

| Guide | Topics Covered |
| :--- | :--- |
| **[Complete Feature Reference](docs/FEATURES.md)** | KSeF 2.0, FA(3) editor, 3-level Pre-Flight validator, offline OCR, directories, Mini-EOD |
| **[KSeF 2.0 & FA(3) Setup Guide](docs/KSEF_GUIDE.md)** | `Test`/`Demo`/`Produkcja`, `.p12` Type 1 & 2, Profil Zaufany, `offline24` KOD II, UPO archive |
| **[Accounting & Banking Exports](docs/ACCOUNTING_EXPORTS.md)** | Fakturownia, inFakt, InsERT `.epp`, Comarch XML, Symfonia, `JPK_FA(4)`, Elixir-0, ZBP 2D QR |
| **[Mobile Access & Windows Tray](docs/MOBILE_ACCESS.md)** | Cloudflare Quick Tunnel, Tailscale, LAN Wi-Fi, 6-digit PIN, background tray mode |
| **[Privacy Policy](PRIVACY.md)** | Local-First data storage, Windows DPAPI encryption, external network endpoints |

---

## Capabilities Overview

| Area | Capabilities |
| :--- | :--- |
| **KSeF 2.0** | `Test` / `Demo` / `Produkcja`, XAdES-BES (`.p12`/`.pfx`), Profil Zaufany, `offline24` (`KOD II`), Multi-NIP sync, live health dot |
| **FA(3) `1-0E` Editor** | Official XSD + 20+ semantic rules (`JST`, `GV`, `StanPrzed=1`, `MPP`, `GTU_01..13`), 1-click `KOR`, `P_1M`, live PDF, `.eml` draft |
| **UPO Archive** | Auto-polling after send, `{NIP}/{YYYY-MM}/` folders (`XML + PDF + _UPO.xml + _UPO.pdf`), ZIP + `MANIFEST_UPO.csv` |
| **Offline OCR & Import** | RapidOCR ONNX + OpenCV deskew (`±8°`) & `CLAHE`, 8 Polish templates, Split PDF, Excel/CSV, XML FA(3), HTML/DOCX |
| **Polish Public APIs** | Biała Lista VAT (NIP autofill & IBAN check), NBP FX Table A, EU VIES VAT check |
| **Accounting & Banks** | Fakturownia.pl & inFakt.pl REST API, InsERT `.epp`, Comarch Optima XML, Sage Symfonia, `JPK_FA(4)`, Elixir-0 `.pli`, ZBP 2D QR |
| **UX & Localization** | **PL / UA / EN**, Light/Dark/System themes, custom accent & font, offline Knowledge Base (26 MF FA(3) examples) |

---

## Downloads (`v3.6.0`)

| Package | System | Link |
| :--- | :--- | :---: |
| **Windows Installer (`.exe`)** | Windows 10 / 11 (x64) | [Download `Fakturnik-Setup-3.6.0.exe`](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-Setup-3.6.0.exe) |
| **Microsoft Store Package (`.msix`)** | Windows 10 2004+ / Windows 11 (x64) | [Download `Fakturnik-v3.6.0-x64.msix`](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-v3.6.0-x64.msix) |
| **Portable ZIP (`onedir`)** | Windows 10 / 11 (x64, no install) | [Download `Fakturnik-win64-onedir.zip`](https://github.com/santoni-star/fakturnik/releases/download/v3.6.0/Fakturnik-win64-onedir.zip) |

---

## Release History

- **`v3.6.0` (2026-12-03):** Rebranded to **Fakturnik**, added `Fakturnik-Setup-3.6.0.exe` and Microsoft Store `.msix`, OpenCV deskew + CLAHE for offline OCR, Markdown table extraction, non-blocking `.eml` email drafts.
- **`v3.5.x` (2026-12-02 — 2026-12-03):** Live PDF preview, Fakturownia/inFakt API integration, automatic UPO archive, Latin/Polish PP-OCR ONNX model, live KSeF health indicator, grouped sidebar & tabbed settings.
- **`v3.1.0` – `v3.4.1` (2026-11-23 — 2026-11-25):** Core KSeF 2.0 & FA(3) `1-0E`, XAdES / Profil Zaufany, `offline24` KOD II, NBP/VIES/Biała Lista, InsERT `.epp`, Comarch XML, `JPK_FA(4)`, Elixir-0, ZBP 2D QR, mobile HTTPS + QR, Windows System Tray.

# Fakturnik — Complete Feature Reference

[← Back to README](../README.md)

---

## 1. KSeF 2.0 Integration (`Test` / `Demo` / `Produkcja`)
- **Live KSeF Health Indicator:** Top-bar status dot showing live connectivity (`Online` in accent color, `No .p12 certificate` in amber, `Offline` in red) with environment label, latency, and 1-click recheck.
- **Authentication Methods:**
  - **KSeF Certificate Type 1 (API)** & **Type 2 (`offline24` / KOD II)** (`.p12` / `.pfx`, XAdES-BES signature).
  - **Profil Zaufany / Podpis Zaufany (XML)** challenge-response flow without `.p12`.
- **Sending & Receiving:**
  - Single & batch invoice submission with automatic `429 Retry-After` and `5xx` backoff.
  - Incoming & outgoing synchronization (`Subject1`, `Subject2`, `Subject3`), optional auto-sync on startup.
- **Multi-NIP Mode (*Biuro Rachunkowe*):**
  - Manage multiple taxpayer profiles (`NIP`, `KRS`, `REGON`, `BDO`) with 1-click **Biała Lista VAT** autofill.
  - Bulk `Sync All NIPs` across all active client companies.

---

## 2. Automatic UPO & Document Archive
- **Background Polling:** Automatically retrieves `Numer KSeF` and official **UPO** immediately after `send` or `batch-send`.
- **Structured Archive (`{NIP}/{YYYY-MM}/`):**
  - Official FA(3) `XML`
  - 1-page `PDF` invoice (with `KOD I` / `KOD II` QR)
  - `_UPO.xml` and printable `_UPO.pdf`
- **Recovery & Export:** `Fetch Missing UPO` button, `archiwum_upo_{NIP}.zip` bundle with `MANIFEST_UPO.csv`, and `UPO Archive ✓` status badge.

---

## 3. FA(3) `1-0E` Editor, Live PDF & Pre-Flight Validator
- **3-Level Pre-Flight Check:**
  - Official XSD validation (`FA3_schemat.xsd`).
  - 20+ semantic rules (`JST`, `GV`, `StanPrzed=1` in corrections, `P_14_xW` VAT recalculation for foreign currencies, **MPP** > 15,000 PLN, `GTU_01..13`, duplicate check on `Invoice Number + Buyer NIP`).
  - Inline red field highlighting, auto-expanding collapsed sections, live validation clear on input.
- **Live PDF Preview:** Instant side-by-side PDF rendering before saving, plus `Show Original / Show PDF` toggle.
- **Productivity:** Auto-numbering (`FV/YYYY/MM/NNN`), 1-click duplicate, 1-click **KOR** correction invoice, `Miejsce wystawienia (P_1M)`, `offline24` mode with working-day deadline calendar, and non-blocking `.eml` email draft with PDF attachment.

---

## 4. Offline Smart Import & OCR (`0 AI Credits`)
- **Offline OCR Engine:** RapidOCR ONNX (Latin/Polish diacritics) + `pypdfium2` (`2.5x` render) + OpenCV (`±8°` projection-profile deskew + `CLAHE` contrast normalization).
- **8 Polish Invoice Templates:** Comarch Optima, Fakturownia, iFirma, inFakt, InsERT Subiekt, Symfonia, wFirma, and Universal fallback.
- **Document Formats:** PNG/JPG scans, single & multi-page PDF (`Split PDF` into separate drafts in RAM), **Excel (`.xlsx`)**, **CSV** (`UTF-8`/`CP1250`), **XML FA(3)**, and **HTML/EML/DOCX** via MarkItDown table extraction.

---

## 5. Polish Public APIs, Directories & Mini-EOD
- **Biała Lista Podatników VAT:** Taxpayer autofill + IBAN verification on incoming invoices (`PL` + 26-digit NRB normalization) + `> 15,000 PLN without MPP` alert.
- **NBP Web API (Table A):** Official exchange rate lookup for the last business day before `P_1`/`P_6`.
- **EU VIES:** Real-time EU VAT ID verification.
- **Directories (*Kartoteka*):** Contractors directory with `<datalist>` autocomplete and Products/Services catalog with default `GTU` codes.
- **Expense Tracking (Mini-EOD):** Payment statuses (`To Pay / Paid / Partial`), categories, `MPK`, anti-spam / `NKUP` filter, KPI dashboard, and `PIT/ZUS` (20th) + `VAT/JPK_V7` (25th) reminders.

---

## 6. Security, Personalization & Knowledge Base
- **Local-First Storage:** SQLite (WAL mode) + Windows **DPAPI** encryption for all `.p12` certificates and API keys.
- **ACID Backup:** 1-click ZIP database backup.
- **UI Customization:** `PL / UA / EN` interface, Light / Dark / System theme, custom accent color, font family & size, compact/normal density.
- **Offline Knowledge Base:** Searchable articles (`offline24`, `KOR`, VAT rates) + 26 official Ministry of Finance FA(3) XML examples.

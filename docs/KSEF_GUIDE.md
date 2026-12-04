# KSeF 2.0 & FA(3) Setup Guide

[← Back to README](../README.md)

---

## 1. Environments (`Test` / `Demo` / `Produkcja`)
Fakturnik supports all three official Polish Ministry of Finance KSeF 2.0 environments:
- **Test (`api-test.ksef.mf.gov.pl`):** Sandbox for testing with 1-click generated or uploaded test `.p12` certificates.
- **Demo (`api-demo.ksef.mf.gov.pl`):** Pre-production environment mirroring production rules.
- **Produkcja (`api.ksef.mf.gov.pl`):** Live production environment for legally binding e-invoices.

---

## 2. Authentication Options

### Option A: `.p12` / `.pfx` Certificate (XAdES-BES)
1. Open **Settings -> Taxpayers (NIP)** and add your company NIP (autofilled via **Biała Lista VAT**).
2. Upload your **KSeF Type 1** (API) or **Type 2** (`offline24` / KOD II) certificate `.p12` / `.pfx` and enter its password.
3. The certificate and password are encrypted locally using **Windows DPAPI** — they never leave your computer.

### Option B: Profil Zaufany (Without `.p12`)
1. Choose **Profil Zaufany** authentication in Settings.
2. Download the XML challenge, sign it via **Podpis Zaufany**, and upload the signed XML back into Fakturnik.
3. The active session token is cached locally in Windows DPAPI.

---

## 3. `offline24` Mode & `KOD II` QR
When issuing an invoice in `offline24` mode (e.g., during internet outage or planned offline work):
- Fakturnik automatically tracks the **next business day** submission deadline.
- If a **Type 2** certificate is configured, 1-page PDFs automatically include both **`KOD I`** (invoice verification) and **`KOD II`** (`CERTYFIKAT` cryptographic signature QR).

---

## 4. Automatic UPO Archive
Every submitted invoice is polled in the background until KSeF assigns a `Numer KSeF` and **UPO**:
- Saved to `{ArchiveFolder}/{NIP}/{YYYY-MM}/`:
  - `{InvoiceNumber}.xml`
  - `{InvoiceNumber}.pdf`
  - `{InvoiceNumber}_UPO.xml`
  - `{InvoiceNumber}_UPO.pdf`
- Use **Fetch Missing UPO** to backfill any pending confirmations, or export **`archiwum_upo_{NIP}.zip`** with `MANIFEST_UPO.csv`.

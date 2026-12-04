# Privacy Policy — Fakturnik

**Last updated:** 2026-12-04

## 1. Local-First Architecture
**Fakturnik** is a local-first Windows desktop application for managing Polish **KSeF 2.0** and **FA(3)** e-invoices.

- All invoices, taxpayer profiles, contractor directories, certificates (`.p12` / `.pfx`), API tokens, and UPO archives are stored **exclusively on the user's local device** (`%APPDATA%\KSeFBridge`).
- Sensitive credentials (certificates and API tokens) are encrypted at rest using **Windows DPAPI** (`CryptProtectData`).
- The application does **not** collect telemetry, analytics, or advertising identifiers.

## 2. External Network Connections
Network requests are initiated **only** in response to explicit user actions or configured synchronization:
- **Ministry of Finance of Poland (KSeF 2.0 & Biała Lista VAT):** direct TLS connections to official Polish government endpoints (`api.ksef.mf.gov.pl`, `api-demo.ksef.mf.gov.pl`, `api-test.ksef.mf.gov.pl`, `wl-api.mf.gov.pl`).
- **National Bank of Poland (NBP) & EU VIES:** public exchange rates (`api.nbp.pl`) and EU VAT validation (`ec.europa.eu`).
- **Optional User-Configured Accounting APIs:** direct user-initiated exports to Fakturownia.pl or inFakt.pl using the user's own API token.
- **Optional Mobile Remote Access:** when explicitly enabled by the user, creates a temporary encrypted tunnel (Cloudflare Quick Tunnel / Tailscale / LAN) protected by a one-time QR token and 6-digit PIN.

## 3. Contact
For questions or support, please open an issue in this repository:
https://github.com/santoni-star/fakturnik/issues

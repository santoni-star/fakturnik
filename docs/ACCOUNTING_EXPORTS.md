# Accounting, Tax & Banking Exports

[← Back to README](../README.md)

---

## Supported Integrations & Formats

| System / Standard | Format / Protocol | Key Details |
| :--- | :--- | :--- |
| **Fakturownia.pl** | REST API + CSV + JSON | Direct API push (token stored in DPAPI) + duplicate export guard (`accounting_exports`) |
| **inFakt.pl** | REST API + CSV + JSON | Direct API push (token stored in DPAPI) + duplicate export guard |
| **InsERT GT / Rewizor / nexo PRO** | `.epp` (EDI++, `CP1250`) & CSV | Native Polish accounting import format |
| **Comarch Optima** | XML (`NUMER_KSEF`) & CSV | Includes `Numer KSeF` and excludes `Spam / NKUP` documents |
| **Sage Symfonia FK** | CSV Profile | Ready-to-import accounting profile |
| **Ministry of Finance** | `JPK_FA(4)` XML | Standard audit file for invoices |
| **Polish Banks** | **Elixir-0 (`.pli`, `CP1250`)** | Batch bank transfers with `Numer KSeF` and `MPP /VAT/.../IDC/.../INV/...` tags |
| **Mobile Banking** | **ZBP 2D QR Code** | Instant PNG QR code with auto-filled `Numer KSeF` in transfer title & `MPP` badge |

---

## Anti-Spam & `NKUP` Filtering
Incoming KSeF invoices marked as **`Pomyłka / Spam`** or **`Prywatna NKUP`** are automatically excluded from accounting exports (`InsERT .epp`, `Comarch XML`, `JPK_FA(4)`, and API pushes) to keep your books clean.

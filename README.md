# Awesome ISO 20022 SEPA XML & European Payments Engineering (2026)

A curated pure-documentation developer & FinOps reference for **ISO 20022 SEPA XML** (`pain.001`, `pain.008`, `camt.053`, `camt.054`), **EPC069-12 / GiroCode SEPA Payment QR codes**, **EPC016-08 Creditor Identifiers (`ICS` / `Gläubiger-ID`)**, and European structured payment references (**Belgian OGM/VCS**, **Swiss 27-digit QRR**, **ISO 11649 SCOR RF**, **German Leitweg-ID**).

> **BLTECH tools, REST API and [27 MCP tools](https://compliance.bltech.tech/docs/mcp)**
> - [BLTECH tools](https://compliance.bltech.tech/) · [API examples](https://compliance.bltech.tech/docs/api) · [MCP configuration](https://compliance.bltech.tech/docs/mcp) · [Service status](https://compliance.bltech.tech/status)

---

## 1. ISO 20022 SEPA Message Families & Namespaces

| Message | Direction | Common Bank Versions | Primary Use Case | Free Online Tool & API |
| --- | --- | --- | --- | --- |
| **`pain.001`** (`CstmrCdtTrfInitn`) | Outbound Credit Transfer | `pain.001.001.03`, `pain.001.001.09` | Supplier batch wires, payroll, treasury payouts (Qonto, Shine, BNP, SG, Sparkasse, ING, KBC) | [Generator](https://compliance.bltech.tech/tools/sepa-pain001) · [Pre-Flight Validator](https://compliance.bltech.tech/tools/sepa-validator) |
| **`pain.008`** (`CstmrDrctDbtInitn`) | Outbound Direct Debit | `pain.008.001.02`, `pain.008.001.08` | SEPA `CORE` & `B2B` recurring/one-off collections (`FRST`/`RCUR`/`OOFF`/`FNAL`) + Mandate `MndtId`/`DtOfSgntr` | [Generator & Validator (EN)](https://compliance.bltech.tech/tools/sepa-pain008) · [FR](https://compliance.bltech.tech/fr/prelevement-sepa-xml-pain008) · [DE](https://compliance.bltech.tech/de/sepa-lastschrift-xml-pain008) |
| **`camt.053`** (`BkToCstmrStmt`) | Inbound End-of-Day Statement | `camt.053.001.02`, `.04`, `.08`, `.10` | Automated ERP bank reconciliation, opening/closing balance parity (`OPBD` / `CLBD`) | [Viewer & CSV/JSON (EN)](https://compliance.bltech.tech/tools/camt053-viewer) · [FR](https://compliance.bltech.tech/fr/lecteur-camt053-xml) · [DE](https://compliance.bltech.tech/de/camt053-viewer-online) · [NL](https://compliance.bltech.tech/nl/camt053-lezer-belgie-nederland) |
| **`camt.054`** (`BkToCstmrDbtCdtNtfctn`) | Inbound Debit/Credit Notification | `camt.054.001.02`, `.04`, `.08` | Real-time/batch credit advice for **Swiss QR-Bill QRR** & **Belgian OGM/VCS** reconciliation | [CAMT.054 Parser (`POST /v1/parse/sepa-camt`)](https://compliance.bltech.tech/tools/camt053-viewer) |

---

## 2. Top 6 Causes of SEPA Bank File Rejections (and Exact Fixes)

1. **Floating-Point `CtrlSum` Drift**: Computing `sum(amounts)` with IEEE-754 floats produces `199.99999999999997` or a 1-cent mismatch vs `<GrpHdr><CtrlSum>` / `<PmtInf><CtrlSum>`. Always sum integer cents (`Math.round(amount * 100)`) and format `(cents / 100).toFixed(2)`.
2. **Non-EPC Latin Characters**: Accents (`é`, `è`, `ç`, `ü`, `ß`), `&`, `@`, `#`, and emojis inside `<Nm>`, `<Ustrd>`, or `<EndToEndId>` trigger instant bank rejections in Qonto, BNP, Société Générale, and Sparkasse. Strict EPC charset: `A-Z a-z 0-9 / - ? : ( ) . , ' + space`.
3. **Invalid EPC016-08 Creditor Identifier (`ICS` / `Gläubiger-ID`)**: In `pain.008`, the 3-character Business Code (`ZZZ`) is excluded from the ISO 7064 Mod-97-10 check! Only `NationalID + CountryCode + CheckDigits` must satisfy `mod 97 == 1` (e.g., `DE98ZZZ09999999999`, `FR72ZZZ123456`).
4. **Duplicate `<EndToEndId>`**: Reusing `NOTPROVIDED` or duplicate transaction IDs inside a single batch fails duplicate protection on major European corporate banks.
5. **ISO 13616 IBAN Edge Cases**: Check digits must be strictly in `02..98` (never `00`, `01`, `99`) and match country-specific lengths (`FR=27`, `DE=22`, `BE=16`, `NL=18`, `CH=21`, `IT=27`, `ES=24`).
6. **Mandate Signature Date (`DtOfSgntr`) > Collection Date (`ReqdColltnDt`)**: Bank SEPA Direct Debit engines reject any `pain.008` debit whose mandate signature date is after the requested collection date.

---

## 3. European Structured Payment References & QR Standards

- **[Bulk Supplier IBAN / BIC Validator & SEPA Country Fraud Auditor (CSV/Excel)](https://compliance.bltech.tech/tools/bulk-iban-validator)** — Validate 5–100 IBANs & BICs (ISO 13616 Mod-97-10 & ISO 9362), catch BEC supplier bank-country mismatches before wire runs, and export a cleaned SEPA CSV + signed SHA-256 audit certificate.
- **EPC069-12 v002 SEPA Payment QR / GiroCode / Stuzza**: 12-line UTF-8 payload (`BCD\n002\n1\nSCT...`) rendered as ISO/IEC 18004 ECC-M vector SVG -> [Free EPC QR Generator & API](https://compliance.bltech.tech/tools/epc-sepa-qr) ([FR](https://compliance.bltech.tech/fr/generateur-qr-code-sepa-epc) · [DE](https://compliance.bltech.tech/de/girocode-epc-qr-api)).
- **Belgian Structured Communication (`OGM` / `VCS`)**: `+++XXX/XXXX/XXXXX+++` (10-digit base + 2-digit Febelfin Mod-97 check; `00` -> `97`) -> [OGM Validator & Generator](https://compliance.bltech.tech/be/ogm-vcs-peppol-api) ([NL](https://compliance.bltech.tech/nl/ogm-gestructureerde-mededeling)).
- **Swiss QR-Bill 27-Digit Reference (`QRR`)**: Recursive SIX Modulo-10 check table -> [Swiss QR-Bill QRR Validator & Generator](https://compliance.bltech.tech/ch/qr-bill-qrr-api).
- **ISO 11649 Creditor Reference (`RF` / `SCOR`)**: Cross-border SEPA Mod-97-10 (`RF18539007547034`) -> [EU Payment Reference Studio](https://compliance.bltech.tech/tools/eu-payment-references).
- **Banking Integration Guides**: [Qonto / Shine / BNP / Pennylane SEPA pain.001 (FR)](https://compliance.bltech.tech/fr/sepa-pain001-qonto-shine-api) · [DATEV XRechnung & ZUGFeRD (DE)](https://compliance.bltech.tech/de/datev-xrechnung-zugferd-api) · [Odoo / Exact Online Peppol (BE)](https://compliance.bltech.tech/be/odoo-exact-peppol-api).

---

## 4. Try the statement reader

**Reconcile the sample first.** [Open the CAMT viewer](https://compliance.bltech.tech/tools/camt053-viewer), load the CAMT.053 example and compare opening balance, booked entries and closing balance in each currency. Check whether every balance reconciles. A parsed file alone does not establish a payment.

BLTECH operates this API. Without a key, a CAMT file can contain up to 10 entries. [Check current limits and plans](https://compliance.bltech.tech/pricing) before sending a larger file. Use synthetic data for these examples. Keep real bank statements and direct debit mandates out of test requests.

### Read a sample CAMT.053 statement

[Download the synthetic XML](https://github.com/usernamap/eu-b2b-compliance-mcp/blob/v2.28.8/examples/sample-camt053-v08.xml) and save the raw file as `sample-camt053-v08.xml`. Check the returned entries and `all_balances_reconciled` separately.

```bash
curl -q -fsS -X POST https://compliance.bltech.tech/v1/parse/sepa-camt \
  -H "Content-Type: application/xml" \
  --data-binary @sample-camt053-v08.xml
```

### Generate test direct debit XML

Prepare a reviewed `test-debits.json` following the [request template](https://compliance.bltech.tech/docs/api). Supply a synthetic creditor, mandate, collection date and debtor list. Replace the template values, enter amounts as numbers and check the mandate identifiers, dates and total. This request does not submit a collection to a bank.

```bash
curl -q -fsS -X POST https://compliance.bltech.tech/v1/generate/sepa-pain008 \
  -H "Content-Type: application/json" \
  --data-binary @test-debits.json
```

---

## 5. Related European 2026 E-Invoicing & Compliance Hubs
- [eu-b2b-compliance-mcp](https://github.com/usernamap/eu-b2b-compliance-mcp) — Remote MCP (27 tools), Claude Code Plugin, Postman v2.1 (28 requests) & n8n/Stripe kits
- [awesome-eu-peppol-einvoicing-2026](https://github.com/usernamap/awesome-eu-peppol-einvoicing-2026) — Pan-EU 2026 Peppol BIS 3.0 & EN 16931 Hub
- [awesome-france-facturx-2026](https://github.com/usernamap/awesome-france-facturx-2026) — France 2026 Factur-X & PA/PDP Reform Hub
- [awesome-germany-erechnung-xrechnung-zugferd-2026](https://github.com/usernamap/awesome-germany-erechnung-xrechnung-zugferd-2026) — Germany E-Rechnung, XRechnung 3.0 & ZUGFeRD Hub
- [awesome-belgium-peppol-2026](https://github.com/usernamap/awesome-belgium-peppol-2026) — Belgium 2026 Peppol 0208 & OGM/VCS Hub
- [awesome-poland-ksef-2026](https://github.com/usernamap/awesome-poland-ksef-2026) — Poland 2026 KSeF FA(3) & NIP/Peppol Hub

## CSV / Excel to SEPA XML Converter (`pain.001` & `pain.008`)

Convert payroll or supplier Excel/CSV exports (`;`, `,`, or Tab delimited, European decimal commas supported) directly into ISO 20022 SEPA XML with Mod-97 IBAN validation, EPC diacritic sanitization, and cent-exact `CtrlSum` (zero data retention):

- **English**: [CSV / Excel to SEPA XML Converter (`pain.001` & `pain.008`)](https://compliance.bltech.tech/tools/csv-to-sepa-xml)
- **Français**: [Convertir CSV / Excel en XML SEPA (Qonto, Shine, BNP, SG)](https://compliance.bltech.tech/fr/convertir-csv-en-sepa-xml)
- **Deutsch**: [CSV / Excel in SEPA-XML Konverter (Sparkasse, DATEV, Deutsche Bank)](https://compliance.bltech.tech/de/csv-zu-sepa-xml-konverter)

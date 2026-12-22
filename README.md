<p align="center"><img src="assets/icon.png" width="96" alt="Deskito Print icon"></p>

<h1 align="center">Deskito Print</h1>

<p align="center"><strong>Print labels, barcodes and packing forms right from the warehouse.</strong><br>
Design & print barcode, QR & GS1 labels plus PDF forms on WiFi/LAN printers.<br>
<em>Relax, we've got this.</em></p>

<p align="center">
<a href="#download">Download</a> ·
<a href="docs/guides/README.md">Guides</a> ·
<a href="docs/faq.md">FAQ</a> ·
<a href="#privacy">Privacy</a> ·
<a href="https://www.deskito.app/en/print">Website</a> ·
<a href="https://github.com/deskitoapp">More Deskito apps</a>
</p>

<p align="center"><img src="assets/feature-graphic-1024x500.png" width="720" alt="Deskito Print"></p>

<p align="center">
<img src="assets/01-home.png" width="200" alt="Deskito Print screenshot">
<img src="assets/02-editor.png" width="200" alt="Deskito Print screenshot">
<img src="assets/03-print.png" width="200" alt="Deskito Print screenshot">
<img src="assets/04-station.png" width="200" alt="Deskito Print screenshot">
</p>

## Download

| Platform | How |
| :--- | :--- |
| **Android** | [Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoPrint) |
| **Windows 10/11 (x64)** | [Download the installer](https://github.com/deskitoapp/print/releases/latest/download/DeskitoPrint-windows-x64.msi) (recommended: for your user only, no administrator rights, Start menu entry) · [Portable ZIP](https://github.com/deskitoapp/print/releases/latest/download/DeskitoPrint-windows-x64-portable.zip) — unzip anywhere and run `Deskito Print.exe`. All versions and checksums: [Releases](https://github.com/deskitoapp/print/releases) |

Updating on Windows: run the new installer over the old one (or replace the folder of the portable ZIP). Your data lives in your user profile, not in the app folder, and stays when you update or uninstall. The Windows build is not code-signed yet: Windows may warn about an unknown publisher on first launch; compare the file with `SHA256SUMS` on the release page.

## What it does

Design your label once, then print it by filling fields by hand, scanning barcodes at a packing bench, or pulling rows from a spreadsheet or database. Every print comes out as an exact PDF matching your preview, on any printer.

Deskito Print is a label designer, barcode generator and PDF report builder for warehouses, retail, offices and home use. Everything runs on your device and local network: no cloud, no account, no ads.

### What you see is what prints

- One engine draws both the editor canvas and the final PDF: your preview never lies.
- Barcodes snap cleanly to thermal print-head dots (203, 300 or 600 dpi) so thin bars stay crisp.
- Live pre-print verification: decodes every barcode and QR code you design and warns if a code is unreadable, text overflows, or lines are too thin.

### Roll labels, A4 sheets & banded PDF reports

- 10 ready templates: 100×50 product (EAN-13), 60×40 lot/expiry (GS1 DataMatrix), 100×150 GS1 logistics (SSCC), 60×40 shelf tag, 50×25 asset QR with counter, 89×36 address, A4 3×8 sheet (70×37), A4 grouped item list, delivery note and A4 certificate.
- Custom roll sizes, A4 sticker sheets (rows, columns, margins, gaps), multi-page banded reports and single-page forms.
- Share portable .deskitoprint templates and import .frx XML templates.

### 16 barcode & 2D symbologies

- 1D: EAN-13, EAN-8, UPC-A, UPC-E, Code 128, GS1-128, Code 39, Code 93, ITF, ITF-14, Codabar.
- 2D: QR Code, DataMatrix, GS1 DataMatrix, PDF417, Aztec.
- Native GS1 Application Identifiers such as (01){gtin}(17){expiry:yyMMdd}(10){lot} with automatic check digits.

### Data entry, files or read-only databases

- Auto-built manual form (text, number, date, choice, yes/no) with running counters.
- Local files: CSV, spreadsheets (.xlsx, .ods) and JSON.
- LAN databases: read-only SQL queries (SELECT only with @param binding) on PostgreSQL, MySQL/MariaDB and SQL Server without ever writing to your ERP.

### Barcode scan station mode

- Full-screen shop-floor mode with PIN lock.
- USB/Bluetooth scanners or phone camera: parses GS1 codes, detects duplicate serial/SSCC numbers, and prints automatically.

### Local network printing & PDF output

- mDNS discovery, Zebra Link-OS (≥ 6.3) PDF Direct on port 9100, IPP/IPPS (TLS, PDF or PWG Raster at native DPI) and Android system print/PDF.
- Millimetre X/Y offset calibration with test cross and local print history.

### Frequently asked questions

**Does Deskito Print need the cloud or an account?**
No. No account, no ads, no tracking: it runs locally and only talks to printers and read-only databases on your LAN.

**Which printers and barcodes are supported?**
Zebra PDF Direct (port 9100), IPP/IPPS (PDF or PWG Raster) and Android PDF printing, with 16 1D/2D & GS1 symbologies checked by live barcode read-back.

**Can it read spreadsheets or company databases safely?**
Yes. Load local CSV, .xlsx, .ods or JSON files, or run read-only SQL SELECT queries with @param binding on PostgreSQL, MySQL/MariaDB and SQL Server.

Part of the Deskito suite (deskito.app): essential, local-first offline apps with no account and no cloud. Free for personal and educational use. Privacy: https://deskito.app/en/privacy/print

## Guides

- [How to batch-print labels from CSV/spreadsheets or read-only LAN DB & PIN kiosk mode](docs/guides/en/batch-print-labels-from-csv-spreadsheets-or-read.md)
- [How to design and print EAN, GS1-128 & QR barcode labels on your local network](docs/guides/en/design-print-ean-gs1-128-qr-barcode-labels.md)

All guides and languages: [docs/guides](docs/guides/README.md) · [FAQ](docs/faq.md)

**Other languages:** [de-DE](docs/i18n/README.de-DE.md) · [es-ES](docs/i18n/README.es-ES.md) · [fr-FR](docs/i18n/README.fr-FR.md) · [id](docs/i18n/README.id.md) · [it-IT](docs/i18n/README.it-IT.md) · [nl-NL](docs/i18n/README.nl-NL.md) · [pl-PL](docs/i18n/README.pl-PL.md) · [pt-BR](docs/i18n/README.pt-BR.md) · [tr-TR](docs/i18n/README.tr-TR.md)

## Privacy

- Works offline. No account, no ads, no tracking, no analytics.
- Your files stay on your device, or travel only over your own local network when you send them.
- Privacy policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy) · Terms: [www.deskito.app/en/terms](https://www.deskito.app/en/terms)

## About

Deskito Print is part of [Deskito](https://www.deskito.app/en), a family of offline-first apps for Android and Windows. Source code is not public; this repository hosts the Windows releases, documentation and changelog.

Questions: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com) · Website: [www.deskito.app/en/print](https://www.deskito.app/en/print)

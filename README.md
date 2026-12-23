<p align="center"><img src="assets/icon.png" width="112" alt="Deskito Print icon"></p>

<h1 align="center">Deskito Print</h1>

<p align="center"><strong>Design barcode, QR and GS1 labels and PDF forms, then print them on local network printers, offline.</strong><br>
<em>Relax, we've got this.</em></p>

<p align="center">
<a href="https://github.com/deskitoapp/print/releases/latest"><img alt="Latest Windows release" src="https://img.shields.io/github/v/release/deskitoapp/print?label=windows&color=F26B3A"></a>
<img alt="Android and Windows" src="https://img.shields.io/badge/platforms-Android%20%7C%20Windows-444">
<img alt="Works offline" src="https://img.shields.io/badge/works-offline-2e7d32">
<img alt="No account" src="https://img.shields.io/badge/account-not%20needed-2e7d32">
<img alt="Free for personal use" src="https://img.shields.io/badge/personal%20use-free-1565c0">
</p>

<p align="center">
<a href="#download"><b>Download</b></a> ·
<a href="#features">Features</a> ·
<a href="docs/guides/README.md">Guides</a> ·
<a href="docs/faq.md">FAQ</a> ·
<a href="docs/privacy-and-permissions.md">Privacy</a> ·
<a href="https://www.deskito.app/en/print">Website</a>
</p>

<p align="center"><img src="assets/windows.png" width="860" alt="Deskito Print running on Windows 11"></p>

Deskito Print is a label designer, barcode generator and PDF report builder. Design a label once, then print it by filling fields by hand, scanning barcodes at a packing bench, or pulling rows from a spreadsheet or a read-only database query. Every print is an exact PDF of your preview. Everything runs on your device and local network.

## At a glance

| Topic | Details |
| :--- | :--- |
| **Platforms** | Android (Google Play) · Windows 10/11 x64 (installer or portable ZIP) |
| **Account** | Not needed. No sign-up, no ads, no tracking, no analytics. |
| **Network** | Local network only: printers (port 9100, IPP/IPPS) and read-only database queries on your LAN. |
| **Your data** | On the device. Database passwords are kept in the system keychain. |
| **Languages** | English and Italian |
| **Price** | Free for personal and educational use |

## Who it's for

- Warehouses and logistics (GS1 / SSCC labels, lot and expiry)
- Shops and retail (shelf tags, product labels with EAN-13)
- Offices and asset management (QR asset tags, address labels, A4 sticker sheets)
- Small manufacturers printing from spreadsheets or an ERP database

## Download

| Platform | Get it |
| :--- | :--- |
| **Windows 10/11 (x64)** | [**Installer (.msi)**](https://github.com/deskitoapp/print/releases/latest/download/DeskitoPrint-windows-x64.msi) — recommended. Installs for your user only, no administrator rights, Start menu entry. |
| | [Portable ZIP](https://github.com/deskitoapp/print/releases/latest/download/DeskitoPrint-windows-x64-portable.zip) — unzip anywhere and run `Deskito Print.exe`. |
| **winget** | `winget install Deskito.Print` — available once the package is approved in the winget catalog. |
| **Android** | [Get it on Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoPrint) |

All versions, release notes and `SHA256SUMS`: [Releases](https://github.com/deskitoapp/print/releases). **Updating:** run the new installer over the old one, or replace the portable folder; your data lives in your user profile and is kept. **First launch:** the Windows build is not code-signed yet, so Windows may show an "unknown publisher" warning; compare the file's SHA-256 with `SHA256SUMS` on the release page.

<p align="center">
<img src="assets/01-home.png" width="190" alt="Deskito Print on Android: home">
<img src="assets/02-editor.png" width="190" alt="Deskito Print on Android: editor">
<img src="assets/03-print.png" width="190" alt="Deskito Print on Android: print">
<img src="assets/04-station.png" width="190" alt="Deskito Print on Android: station">
</p>

<a id="features"></a>

## Features

### What you see is what prints

- One engine draws both the editor canvas and the final PDF, so the preview matches the print.
- Barcodes snap to the print-head dots of thermal printers (203, 300 or 600 dpi) so thin bars stay sharp.
- Pre-print check: every barcode and QR code is decoded back, with warnings for unreadable codes, overflowing text or lines that are too thin.

### Labels, sheets and reports

- 10 ready templates: 100×50 product (EAN-13), 60×40 lot/expiry (GS1 DataMatrix), 100×150 GS1 logistics (SSCC), 60×40 shelf tag, 50×25 asset QR with counter, 89×36 address, A4 3×8 sheet, A4 item list, delivery note, A4 certificate.
- Custom roll sizes, A4 sticker sheets (rows, columns, margins, gaps), multi-page banded reports and single-page forms.
- Portable `.deskitoprint` templates; import of `.frx` XML templates.

### 16 barcode symbologies

- 1D: EAN-13, EAN-8, UPC-A, UPC-E, Code 128, GS1-128, Code 39, Code 93, ITF, ITF-14, Codabar.
- 2D: QR Code, DataMatrix, GS1 DataMatrix, PDF417, Aztec.
- GS1 Application Identifiers such as `(01){gtin}(17){expiry:yyMMdd}(10){lot}` with automatic check digits.

### Data from forms, files or databases

- Automatic entry form (text, number, date, choice, yes/no) with running counters.
- Local files: CSV, `.xlsx`, `.ods` and JSON.
- Read-only SQL (SELECT only, `@param` binding) on PostgreSQL, MySQL/MariaDB and SQL Server: the app never writes to your database.

### Scan station and printing

- Full-screen scan station with PIN lock: USB/Bluetooth scanner or camera, GS1 parsing, duplicate serial/SSCC detection, automatic printing.
- Printer discovery (mDNS), Zebra Link-OS PDF Direct on port 9100, IPP/IPPS (PDF or PWG Raster at native resolution) and system printing.
- Millimetre X/Y offset calibration with a test cross; local print history.

## How your data moves

```mermaid
flowchart LR
  app["Deskito Print"] -->|"PDF / raster"| printer["Label and office printers<br/>on your LAN"]
  db[("Your databases<br/>read-only SELECT")] -->|rows| app
  sheet[("CSV · XLSX · ODS · JSON")] --> app
  app -.-x|"no Deskito server"| net(("Internet"))
```

The app connects only to printers and databases you add on your local network. There is no Deskito server, no telemetry and no account.

## Technical details

| Item | Specification |
| :--- | :--- |
| **Symbologies** | EAN-13/8, UPC-A/E, Code 128, GS1-128, Code 39/93, ITF, ITF-14, Codabar, QR, DataMatrix, GS1 DataMatrix, PDF417, Aztec |
| **Printers** | Zebra Link-OS ≥ 6.3 (PDF Direct, port 9100), IPP/IPPS, system print and PDF |
| **Data sources** | Manual form, CSV, XLSX, ODS, JSON, PostgreSQL, MySQL/MariaDB, SQL Server (read-only) |
| **Templates** | `.deskitoprint`, import `.frx` |
| **Output** | Vector PDF at the printer's resolution |

## On Windows

- The full designer, data sources and scan station work on Windows.
- Print to any printer installed in Windows, or directly to network label printers.
- Database passwords are stored in the Windows credential store, not in the template.
- Data folder: `%APPDATA%\Deskito Print`. Back it up to keep your work; it is not removed when you update or uninstall.

## Guides

- [How to batch-print labels from CSV/spreadsheets or read-only LAN DB & PIN kiosk mode](docs/guides/en/batch-print-labels-from-csv-spreadsheets-or-read.md)
- [How to design and print EAN, GS1-128 & QR barcode labels on your local network](docs/guides/en/design-print-ean-gs1-128-qr-barcode-labels.md)

More languages: [docs/guides](docs/guides/README.md)

## Frequently asked questions

<details><summary><b>Which label printers are supported?</b></summary>

Zebra printers with Link-OS 6.3 or later (PDF Direct on port 9100), IPP/IPPS network printers, and any printer available through the system print dialog.

</details>

<details><summary><b>Can I print GS1-128 and SSCC labels?</b></summary>

Yes. Use the GS1 logistics template (100×150 SSCC) or build your own with Application Identifiers; check digits are calculated automatically.

</details>

<details><summary><b>Can it read data from Excel files?</b></summary>

Yes: `.xlsx`, `.ods`, CSV and JSON files. Each row becomes a label.

</details>

<details><summary><b>Can it read from my company database?</b></summary>

Yes, with read-only SELECT queries on PostgreSQL, MySQL/MariaDB and SQL Server, using `@param` placeholders. It never writes to the database.

</details>

<details><summary><b>Why does the preview always match the print?</b></summary>

The editor and the PDF output are drawn by the same engine, and barcodes are aligned to the printer's dot grid.

</details>

All 14 answers: [docs/faq.md](docs/faq.md)

## Good to know

- Database access is read-only by design: Deskito Print cannot write to your ERP or database.

**This page in other languages:** [de-DE](docs/i18n/README.de-DE.md) · [es-ES](docs/i18n/README.es-ES.md) · [fr-FR](docs/i18n/README.fr-FR.md) · [id](docs/i18n/README.id.md) · [it-IT](docs/i18n/README.it-IT.md) · [nl-NL](docs/i18n/README.nl-NL.md) · [pl-PL](docs/i18n/README.pl-PL.md) · [pt-BR](docs/i18n/README.pt-BR.md) · [tr-TR](docs/i18n/README.tr-TR.md)

## License and support

- Free for personal and educational use. Business use: see the [terms](https://www.deskito.app/en/terms) or write to [licenze@deskito.app](mailto:licenze@deskito.app).
- Privacy policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy) · details for this app: [privacy and permissions](docs/privacy-and-permissions.md).
- Questions and feedback: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com).
- Source code is not public. This repository hosts the Windows releases, documentation and changelog.

## More Deskito apps

| App | What it does |
| :--- | :--- |
| [Deskito Factory](https://github.com/deskitoapp/factory) | Read machine and PLC tags from your phone — no heavy vendor suites. |
| [Deskito Flow](https://github.com/deskitoapp/flow) | Plan a real project with Gantt and deadlines without a steep course. |
| [Deskito Notes](https://github.com/deskitoapp/notes) | Do the inspection and hand over the PDF report before leaving. |
| [Deskito Diff](https://github.com/deskitoapp/diff) | Return to the exact spot and see what changed between two photos. |
| [Deskito Space](https://github.com/deskitoapp/space) | Walk through a room and get a 2D floor plan and a 360° tour in one file. |
| [Deskito Measure](https://github.com/deskitoapp/measure) | Count and measure parts in seconds from a single photo. |
| [Deskito Send](https://github.com/deskitoapp/send) | Move files and notes between phone and PC — no cables, no cloud. |
| [Deskito Pulse](https://github.com/deskitoapp/pulse) | Hear if a machine is unhealthy with your phone — before it breaks. |
| [Deskito Meeting](https://github.com/deskitoapp/meeting) | Real-time meeting minutes, offline and without recording. Nothing leaves the device. |
| [Deskito MQTT](https://github.com/deskitoapp/mqtt) | Local MQTT broker, live topic inspector, bridge and IoT dashboards offline. |
| [Deskito Expenses](https://github.com/deskitoapp/expenses) | Offline expense reports: receipts, mileage and trips ready in PDF and XLSX. |
| [Deskito Net](https://github.com/deskitoapp/net) | Your network explained on a live map: devices, open ports and checks offline. |

<p align="center"><sub>Deskito Print is part of <a href="https://www.deskito.app/en">Deskito</a>: simple apps for field and office work that run on your device, with no account and no cloud.</sub></p>

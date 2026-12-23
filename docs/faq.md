# Deskito Print: frequently asked questions

## Which label printers are supported?

Zebra printers with Link-OS 6.3 or later (PDF Direct on port 9100), IPP/IPPS network printers, and any printer available through the system print dialog.

## Can I print GS1-128 and SSCC labels?

Yes. Use the GS1 logistics template (100×150 SSCC) or build your own with Application Identifiers; check digits are calculated automatically.

## Can it read data from Excel files?

Yes: `.xlsx`, `.ods`, CSV and JSON files. Each row becomes a label.

## Can it read from my company database?

Yes, with read-only SELECT queries on PostgreSQL, MySQL/MariaDB and SQL Server, using `@param` placeholders. It never writes to the database.

## Why does the preview always match the print?

The editor and the PDF output are drawn by the same engine, and barcodes are aligned to the printer's dot grid.

## How does the scan station work?

It is a full-screen mode with PIN lock: scan a code with a USB/Bluetooth scanner or the camera, the app parses GS1 data, checks duplicates and prints the matching label.

## Can I print A4 sticker sheets?

Yes. Set rows, columns, margins and gaps, or start from the A4 3×8 template.

## Can I import existing report templates?

Yes, `.frx` XML templates can be imported. Deskito's own format is `.deskitoprint`.

## How do I fix a label that prints slightly off?

Print the test cross and set the X/Y offset in millimetres for that printer.

## Do EAN and GS1 codes compute check digits automatically?

Yes: Deskito Print calculates check digits automatically and pre-scans every code before sending a print job.

## Do label layouts or print jobs touch outside servers?

No: printer discovery and print jobs stay strictly inside your own local network.

## Can Deskito Print alter or overwrite records in our business database?

No: local database connections run strictly read-only.

## What does the Scanner Station PIN lock prevent?

It keeps operators in full-screen scan-to-print mode so templates and printer settings cannot be accidentally changed.

## Is it free?

It is free for personal and educational use. For business use, see the licensing information on deskito.app.

---

**Download Deskito Print:** [Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoPrint) · [Windows](https://github.com/deskitoapp/print/releases/latest)

More: [Deskito Print on deskito.app](https://www.deskito.app/en/print) · [Privacy and permissions](privacy-and-permissions.md)

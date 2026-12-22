# Deskito Print: Etiketten & QR

**Barcode-, QR- & GS1-Etiketten sowie PDF-Berichte per WLAN/LAN drucken.**

Etikett einmal gestalten und anschließend per Handeingabe, Barcodescanner am Packtisch oder aus Tabellen und Datenbanken drucken. Jeder Druck liefert ein exaktes PDF passend zur Vorschau, auf jedem Drucker.

Deskito Print ist ein Etiketten-Designer, Barcode-Generator und PDF-Berichtsgenerator für Lager, Produktion, Handel, Büro und Zuhause. Alles läuft lokal auf Ihrem Gerät und im eigenen Netz: keine Cloud, kein Konto, keine Werbung.

### Vorschau und druck sind identisch

- Eine einzige Engine zeichnet Editor und finales PDF – keine Abweichungen.
- Barcodes rasten exakt auf echte Thermodruckkopf-Punkte (203, 300 oder 600 dpi) ein, damit Balken gestochen scharf bleiben.
- Automatische Vorab-Prüfung: Jeder Barcode und QR-Code wird vor dem Druck wirklich eingelesen und bei Unlesbarkeit, Textüberlauf oder zu feinen Linien sofort gemeldet.

### Rollenetiketten, a4-bögen & pdf-berichte

- 10 fertige Vorlagen: Produkt 100×50 (EAN-13), Charge/MHD 60×40 (GS1 DataMatrix), GS1-Logistik 100×150 (SSCC), Regalpreis 60×40, Inventar 50×25 mit QR & Zähler, Adresse 89×36, A4-Bogen 3×8 (70×37), A4-Artikelliste mit Gruppen/Summen, Lieferschein und A4-Zertifikat.
- Freie Rollenmaße, konfigurierbare A4-Bögen, mehrseitige Berichte mit Bändern und Formulare.
- Portable .deskitoprint-Vorlagen teilen und .frx-XML-Vorlagen importieren.

### 16 barcode- & 2d-symbologien

- 1D: EAN-13, EAN-8, UPC-A, UPC-E, Code 128, GS1-128, Code 39, Code 93, ITF, ITF-14, Codabar.
- 2D: QR Code, DataMatrix, GS1 DataMatrix, PDF417, Aztec.
- Native GS1 Application Identifier wie (01){gtin}(17){mhd:yyMMdd}(10){charge} samt automatischer Prüfziffer.

### Handeingabe, dateien oder nur-lese-sql

- Automatisches Eingabeformular aus den Vorlagenfeldern mit laufenden Zählern.
- Lokale Dateien: CSV, Tabellen (.xlsx, .ods) und JSON.
- LAN-Datenbanken: Nur-Lese-SQL (ausschließlich SELECT mit @param) für PostgreSQL, MySQL/MariaDB und SQL Server – schreibt niemals ins ERP.

### Scanner-station für den packtisch

- Vollbildmodus mit PIN-Schutz gegen versehentliche Änderungen.
- USB-/Bluetooth-Scanner oder Kamera: zerlegt GS1-Daten, warnt bei doppelten Serien-/SSCC-Nummern und druckt automatisch.

### Direktdruck im lokalen netz & PDF

- mDNS-Druckersuche, Zebra Link-OS (≥ 6.3) PDF Direct über Port 9100, IPP/IPPS (TLS, PDF oder PWG-Raster in nativer DPI) sowie Android-Druck/PDF.
- Millimetergenaue X/Y-Kalibrierung mit Testkreuz und lokalem Druckverlauf.

### Häufige fragen

**Benötigt Deskito Print eine Cloud oder ein Konto?**
Nein. Kein Konto, keine Cloud, keine Werbung: Alles bleibt lokal und spricht nur mit Druckern und Nur-Lese-Datenbanken in Ihrem LAN.

**Welche Drucker und Barcodes werden unterstützt?**
Zebra PDF Direct (Port 9100), IPP/IPPS (PDF/PWG-Raster) und Android-PDF-Druck sowie 16 geprüfte 1D/2D- & GS1-Codes.

**Kann ich Tabellen oder Firmendatenbanken sicher anbinden?**
Ja. Laden Sie lokale CSV-, .xlsx-, .ods- oder JSON-Dateien oder nutzen Sie reine SELECT-Abfragen mit @param auf PostgreSQL, MySQL/MariaDB und SQL Server.

Teil der Deskito-Familie (deskito.app): lokale Offline-Apps ohne Konto und ohne Cloud. Kostenlos für private und schulische Nutzung. Datenschutz: https://deskito.app/en/privacy/print

---

**Herunterladen Deskito Print:** [Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoPrint) · [Windows](https://github.com/deskitoapp/print/releases/latest)

[www.deskito.app](https://www.deskito.app/de/print) · [English](../../README.md)

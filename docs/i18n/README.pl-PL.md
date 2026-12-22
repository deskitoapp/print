# Deskito Print: Etykiety i QR

**Twórz i drukuj etykiety kodów, QR, GS1 i PDF na drukarkach WiFi/LAN.**

Zaprojektuj etykietę raz, a potem drukuj, wpisując dane ręcznie, skanując kody na stanowisku pakowania albo pobierając wiersze z arkusza lub bazy danych. Każdy wydruk to precyzyjny PDF identyczny z podglądem, na dowolnej drukarce.

Deskito Print to projektant etykiet, generator kodów kreskowych i kreator raportów PDF dla magazynu, produkcji, sklepu, biura i domu. Wszystko działa na urządzeniu i w sieci lokalnej: bez chmury, bez konta, bez reklam.

### Co widzisz, to drukujesz

- Jeden silnik rysuje edytor i końcowy PDF — podgląd nigdy nie przekłamuje.
- Kody kreskowe dopasowane do fizycznych punktów głowicy termicznej (203, 300 lub 600 dpi) dla idealnej ostrości.
- Automatyczna kontrola przed drukiem: aplikacja odczytuje każdy kod kreskowy i QR oraz ostrzega, gdy kod jest nieczytelny, tekst się nie mieści lub linie są za cienkie.

### Rolki termiczne, arkusze A4 i raporty PDF

- 10 gotowych szablonów: produkt 100×50 (EAN-13), partia/termin 60×40 (GS1 DataMatrix), logistyka GS1 100×150 (SSCC), cena półkowa 60×40, środki trwałe 50×25 z QR i licznikiem, adres 89×36, arkusz A4 3×8 (70×37), lista A4 z grupami i sumami, dowód wydania i certyfikat A4.
- Własne rozmiary rolek, arkusze naklejek A4, wielostronicowe raporty z sekcjami oraz formularze.
- Udostępniaj szablony .deskitoprint i importuj szablony XML .frx.

### 16 typów kodów kreskowych 1d, 2D i gs1

- 1D: EAN-13, EAN-8, UPC-A, UPC-E, Code 128, GS1-128, Code 39, Code 93, ITF, ITF-14, Codabar.
- 2D: QR Code, DataMatrix, GS1 DataMatrix, PDF417, Aztec.
- Natywne Identyfikatory Zastosowań GS1, np. (01){gtin}(17){termin:yyMMdd}(10){partia}, z automatyczną cyfrą kontrolną.

### Dane ręczne, pliki lub sql tylko do odczytu

- Automatyczny formularz ręczny z pól szablonu oraz licznikami kolejnymi.
- Pliki lokalne: CSV, arkusze (.xlsx, .ods) i JSON.
- Bazy w sieci LAN: zapytania SQL tylko do odczytu (wyłącznie SELECT z @param) dla PostgreSQL, MySQL/MariaDB i SQL Server bez zapisu do ERP.

### Stanowisko skanera kodów

- Tryb pełnoekranowy z blokadą PIN na halę i stół pakowania.
- Skanery USB/Bluetooth lub aparat telefonu: rozbija dane GS1, ostrzega przed duplikatem numeru seryjnego/SSCC i drukuje automatycznie.

### Druk w sieci lokalnej i PDF

- Wykrywanie mDNS w LAN, drukarki Zebra Link-OS (≥ 6.3) przez PDF Direct port 9100, IPP/IPPS (TLS, PDF lub PWG Raster w natywnym DPI) oraz wydruk/zapis PDF w Androidzie.
- Kalibracja przesunięcia X/Y w milimetrach z krzyżem testowym i lokalna historia druku.

### Częste pytania

**Czy Deskito Print wymaga chmury lub konta?**
Nie. Zero kont, zero reklam i zero chmury: komunikuje się wyłącznie z drukarkami i bazami danych tylko do odczytu w Twojej sieci LAN.

**Jakie drukarki i kody obsługuje aplikacja?**
Zebra PDF Direct (port 9100), IPP/IPPS (PDF i PWG Raster) oraz systemowy druk PDF, a także 16 typów kodów 1D/2D i GS1 sprawdzanych odczytem zwrotnym.

**Czy można bezpiecznie łączyć arkusze i bazy firmowe?**
Tak. Wczytuj lokalne pliki CSV, .xlsx, .ods i JSON lub wykonuj zapytania SQL SELECT tylko do odczytu z @param na PostgreSQL, MySQL/MariaDB i SQL Server.

Część rodziny Deskito (deskito.app): proste aplikacje offline bez konta i chmury. Darmowa do użytku osobistego i edukacyjnego. Prywatność: https://deskito.app/en/privacy/print

---

**Download Deskito Print:** [Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoPrint) · [Windows](https://github.com/deskitoapp/print/releases/latest)

[www.deskito.app](https://www.deskito.app/en/print) · [English](../../README.md)

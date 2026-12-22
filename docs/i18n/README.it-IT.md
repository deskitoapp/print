# Deskito Print: Etichette & QR

**Crea e stampa etichette barcode, QR, GS1 e moduli PDF su stampanti WiFi/LAN.**

Disegni l'etichetta una volta, poi la stampi compilando a mano, leggendo codici col lettore o caricando dati da file o gestionale. Esce sempre un PDF identico all'anteprima, su qualsiasi stampante.

Deskito Print crea e stampa etichette termiche, codici a barre, QR, fogli A4 e report PDF in azienda, magazzino, negozio e casa. Tutto resta sul dispositivo e sulla rete locale: zero cloud, zero account, zero pubblicità.

### Perché l'anteprima non mente mai

- Un solo motore disegna editor e PDF finale: ciò che vedi è ciò che stampi.
- Codici a barre allineati ai punti reali della testina termica (203, 300 o 600 dpi) senza sgranature.
- Controllo pre-stampa: rilegge ogni barcode e QR disegnato e avvisa se un codice non si legge, un testo sborda o una linea è troppo sottile.

### Etichette, fogli A4 e report a bande

- 10 modelli pronti: prodotto 100×50 (EAN-13), lotto/scadenza 60×40 (GS1 DataMatrix), logistica GS1 100×150 (SSCC), scaffale 60×40, cespiti 50×25 (QR e progressivo), indirizzo 89×36, fogli A4 3×8 (70×37), elenco articoli A4 con gruppi/totali, DDT e attestato A4.
- Formati liberi per rotoli termici, fogli A4 (colonne, righe, margini), report multipagina a bande e moduli.
- Esporta modelli .deskitoprint e importa modelli XML .frx.

### 16 codici a barre 1d, 2D e gs1

- 1D: EAN-13, EAN-8, UPC-A, UPC-E, Code 128, GS1-128, Code 39, Code 93, ITF, ITF-14, Codabar.
- 2D: QR Code, DataMatrix, GS1 DataMatrix, PDF417, Aztec.
- Application Identifier GS1 nativi come (01){gtin}(17){scadenza:yyMMdd}(10){lotto} con cifra di controllo automatica.

### Dati a mano, da file o gestionale (sola lettura)

- Modulo manuale generato dai campi del modello (testo, numero, data, scelta, sì/no) con contatori progressivi.
- File locali: CSV, fogli di calcolo (.xlsx, .ods) e JSON.
- Database in LAN: query SQL di sola lettura (solo SELECT con @nome) su PostgreSQL, MySQL/MariaDB e SQL Server senza mai scrivere nel gestionale.

### Postazione lettore di codici a barre

- Schermo intero con PIN per reparto e banco imballo.
- Lettore USB/Bluetooth o fotocamera: legge codici GS1, separa lotto/scadenza, blocca duplicati (matricola/SSCC) e stampa al volo.

### Stampa diretta in rete locale e PDF

- Ricerca mDNS sulla LAN, Zebra Link-OS (≥ 6.3) PDF Direct porta 9100, IPP/IPPS (TLS, PDF o PWG Raster a DPI nativi) e stampa Android/PDF.
- Taratura X/Y in millimetri con croce di centraggio e storico locale per ristampe rapide.

### Domande frequenti

**Serve Internet o un account cloud?**
No. Nessun account, nessuna pubblicità e nessun invio esterno: comunica solo con stampanti e database nella tua LAN.

**Quali stampanti e codici a barre supporta?**
Zebra PDF Direct (porta 9100), IPP/IPPS (PDF e PWG Raster) e stampa PDF di sistema, con 16 simbologie 1D/2D e GS1 verificate prima della stampa.

**Può collegarsi a fogli o database aziendali in sicurezza?**
Sì: importa CSV, .xlsx, .ods e JSON in locale oppure esegue query SQL SELECT di sola lettura con parametri @nome.

Fa parte della famiglia Deskito (deskito.app): app essenziali, offline e locali senza account né cloud. Gratis per uso personale e didattico. Privacy: https://deskito.app/it/privacy/print

---

**Scarica Deskito Print:** [Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoPrint) · [Windows](https://github.com/deskitoapp/print/releases/latest)

[www.deskito.app](https://www.deskito.app/it/print) · [English](../../README.md)

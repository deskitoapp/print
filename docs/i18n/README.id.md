# Deskito Print: Label & QR

**Buat & cetak label barcode, QR, GS1 serta PDF di printer WiFi/LAN.**

Desain label sekali, lalu cetak dengan mengisi kolom secara manual, memindai barcode di meja kemas, atau menarik baris dari spreadsheet dan database. Setiap cetakan menghasilkan PDF presisi yang sama persis dengan pratinjau, di printer mana pun.

Deskito Print adalah perancang label, pembuat barcode, dan penyusun laporan PDF untuk gudang, produksi, toko, kantor, dan rumah. Semua berjalan di perangkat dan jaringan lokal Anda: tanpa cloud, tanpa akun, tanpa iklan.

### Apa yang anda lihat itulah yang tercetak

- Satu mesin menggambar kanvas editor dan PDF akhir sekaligus: pratinjau tidak pernah meleset.
- Barcode disejajarkan tepat ke titik kepala cetak termal (203, 300, atau 600 dpi) agar garis tetap tajam.
- Pemeriksaan pra-cetak otomatis: membaca ulang setiap barcode dan QR yang dibuat lalu memberi tahu jika kode gagal dibaca, teks meluap, atau garis terlalu tipis.

### Label rol, lembar A4 & laporan PDF

- 10 templat siap pakai: produk 100×50 (EAN-13), lot/kedaluwarsa 60×40 (GS1 DataMatrix), logistik GS1 100×150 (SSCC), harga rak 60×40, aset 50×25 dengan QR & penghitung, alamat 89×36, lembar A4 3×8 (70×37), daftar item A4 dengan grup & total, surat jalan, dan sertifikat A4.
- Ukuran rol bebas, lembar stiker A4 yang dapat diatur, laporan multi-halaman berpita, serta formulir.
- Bagikan templat .deskitoprint dan impor templat XML .frx.

### 16 simbologi barcode 1d, 2D & gs1

- 1D: EAN-13, EAN-8, UPC-A, UPC-E, Code 128, GS1-128, Code 39, Code 93, ITF, ITF-14, Codabar.
- 2D: QR Code, DataMatrix, GS1 DataMatrix, PDF417, Aztec.
- Dukungan bawaan GS1 Application Identifier seperti (01){gtin}(17){exp:yyMMdd}(10){lot} dengan digit cek otomatis.

### Input manual, berkas atau sql baca-saja

- Formulir manual otomatis dari kolom templat dengan nomor urut berjalan.
- Berkas lokal: CSV, spreadsheet (.xlsx, .ods), dan JSON.
- Database LAN: kueri SQL baca-saja (hanya SELECT dengan parameter @nama) di PostgreSQL, MySQL/MariaDB, dan SQL Server tanpa pernah menulis ke ERP.

### Mode stasiun pindai barcode

- Mode layar penuh dengan kunci PIN untuk area gudang dan meja pengepakan.
- Mendukung pemindai USB/Bluetooth atau kamera ponsel: memisahkan data GS1, memperingatkan nomor seri/SSCC ganda, dan mencetak otomatis.

### Cetak jaringan lokal & output PDF

- Pencarian printer mDNS di LAN, Zebra Link-OS (≥ 6.3) PDF Direct port 9100, IPP/IPPS (TLS, PDF atau PWG Raster pada DPI asli), serta cetak/simpan PDF Android.
- Kalibrasi geser X/Y milimeter dengan tanda silang uji dan riwayat cetak lokal untuk cetak ulang cepat.

### Pertanyaan umum

**Apakah Deskito Print butuh cloud, internet, atau akun?**
Tidak. Tanpa akun, tanpa cloud, dan tanpa iklan: semuanya berjalan lokal dan hanya terhubung ke printer serta database di LAN Anda.

**Printer dan barcode apa saja yang didukung?**
Zebra PDF Direct (port 9100), IPP/IPPS (PDF atau PWG Raster), dan cetak PDF Android, dengan 16 jenis barcode 1D/2D & GS1 yang diverifikasi sebelum cetak.

**Apakah aman menghubungkan spreadsheet atau database perusahaan?**
Ya. Buka berkas CSV, .xlsx, .ods, atau JSON lokal, maupun jalankan kueri SQL SELECT baca-saja dengan @param di PostgreSQL, MySQL/MariaDB, dan SQL Server.

Bagian dari keluarga Deskito (deskito.app): aplikasi offline esensial lokal tanpa akun dan tanpa cloud. Gratis untuk penggunaan pribadi dan pendidikan. Privasi: https://deskito.app/en/privacy/print

---

**Download Deskito Print:** [Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoPrint) · [Windows](https://github.com/deskitoapp/print/releases/latest)

[www.deskito.app](https://www.deskito.app/en/print) · [English](../../README.md)

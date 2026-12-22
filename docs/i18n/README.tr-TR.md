# Deskito Print: Etiket ve QR

**WiFi/LAN yazıcılarda barkod, QR, GS1 etiketi ve PDF formu tasarla & yazdır.**

Etiketinizi bir kez tasarlayın; ardından alanları elle doldurarak, paketleme tezgahında barkod okutarak veya tablo ve veritabanından satır çekerek yazdırın. Her çıktı önizlemeyle birebir aynı PDF olarak her yazıcıdan alınır.

Deskito Print; depo, üretim, perakende, ofis ve ev düzeni için etiket tasarımcısı, barkod üreticisi ve PDF rapor oluşturucudur. Her şey cihazınızda ve yerel ağınızda çalışır: bulut yok, hesap yok, reklam yok.

### Gördüğünüz şey yazdirilir

- Tek bir motor hem düzenleyici tuvalini hem de son PDF'i çizer: önizlemeniz asla yanıltmaz.
- Barkodlar gerçek termal yazıcı kafası noktalarına (203, 300 veya 600 dpi) tam hizalanarak net kalır.
- Yazdırma öncesi otomatik doğrulama: tasarladığınız her barkod ve QR kodu gerçekten okutur; okunamayan kod, taşan metin veya aşırı ince çizgi varsa önceden uyarır.

### Rulo eti̇ketler, A4 sayfalar ve PDF raporlar

- 10 hazır şablon: 100×50 ürün (EAN-13), 60×40 parti/SKT (GS1 DataMatrix), 100×150 GS1 lojistik (SSCC), 60×40 raf fiyatı, 50×25 QR ve sayaçlı demirbaş, 89×36 adres, A4 3×8 etiket (70×37), gruplu/toplamlı A4 ürün listesi, irsaliye ve A4 sertifika.
- Özel rulo boyutları, ayarlanabilir A4 etiket sayfaları, çok sayfalı bantlı raporlar ve formlar.
- Taşınabilir .deskitoprint şablonları paylaşın ve .frx XML şablonlarını içe aktarın.

### 16 barkod ve 2D sembolü

- 1D: EAN-13, EAN-8, UPC-A, UPC-E, Code 128, GS1-128, Code 39, Code 93, ITF, ITF-14, Codabar.
- 2D: QR Code, DataMatrix, GS1 DataMatrix, PDF417, Aztec.
- Otomatik kontrol basamaklı yerel GS1 Application Identifier desteği: örn. (01){gtin}(17){skt:yyMMdd}(10){parti}.

### Elle gi̇ri̇ş, dosya veya salt okunur sql

- Şablon alanlarından otomatik oluşan manuel form ve artan sayaçlar.
- Yerel dosyalar: CSV, tablolar (.xlsx, .ods) ve JSON.
- Yerel ağ veritabanları: PostgreSQL, MySQL/MariaDB ve SQL Server üzerinde ERP'ye asla yazmayan salt okunur SQL (yalnızca @param ile SELECT).

### Barkod tarama i̇stasyonu modu

- Üretim ve paketleme alanı için PIN kilitli tam ekran modu.
- USB/Bluetooth okuyucular veya telefon kamerası: GS1 verisini ayrıştırır, yinelenen seri/SSCC numaralarında uyarır ve otomatik yazdırır.

### Yerel ağ yazdirma ve PDF çiktisi

- LAN'da mDNS bulma, Zebra Link-OS (≥ 6.3) 9100 portu PDF Direct, IPP/IPPS (TLS, PDF veya yerel DPI PWG Raster) ve Android sistem yazdırma/PDF.
- Test artısı ile milimetrik X/Y kaydırma kalibrasyonu ve hızlı yeniden baskı için yerel geçmiş.

### Sik sorulan sorular

**Deskito Print bulut bağlantısı veya hesap gerektirir mi?**
Hayır. Hesap yok, bulut yok, reklam yok: tamamen yerel çalışır ve yalnızca LAN'daki yazıcı ve veritabanlarıyla iletişim kurar.

**Hangi yazıcılar ve barkodlar desteklenir?**
Zebra PDF Direct (port 9100), IPP/IPPS (PDF veya PWG Raster) ve Android PDF yazdırma ile yazdırma öncesi okuma kontrolünden geçen 16 1D/2D ve GS1 barkod türü.

**Tabloları veya şirket veritabanını güvenle okuyabilir mi?**
Evet. Yerel CSV, .xlsx, .ods ve JSON dosyalarını yükleyin veya PostgreSQL, MySQL/MariaDB ve SQL Server'da @param bağlı salt okunur SQL SELECT sorguları çalıştırın.

Deskito ailesinin parçası (deskito.app): hesapsız ve bulutsuz temel çevrimdışı uygulamalar. Kişisel ve eğitim amaçlı kullanım ücretsizdir. Gizlilik: https://deskito.app/en/privacy/print

---

**Download Deskito Print:** [Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoPrint) · [Windows](https://github.com/deskitoapp/print/releases/latest)

[www.deskito.app](https://www.deskito.app/en/print) · [English](../../README.md)

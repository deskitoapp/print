# Deskito Print : Étiquettes QR

**Créez et imprimez codes-barres, QR, GS1 et PDF sur imprimantes WiFi/LAN.**

Créez votre étiquette une fois, puis imprimez-la en saisissant les champs à la main, en scannant des codes au poste d'emballage ou depuis un tableur ou une base de données. Chaque impression sort en PDF fidèle à l'aperçu, sur toute imprimante.

Deskito Print est un éditeur d'étiquettes, générateur de codes-barres et créateur de rapports PDF pour entrepôt, atelier, boutique, bureau et maison. Tout reste sur votre appareil et réseau local : sans cloud, sans compte, sans pub.

### Ce que vous voyez est ce qui s'imprime

- Un moteur unique dessine l'éditeur et le PDF final : l'aperçu ne trompe jamais.
- Codes-barres calés sur les points réels de la tête thermique (203, 300 ou 600 dpi) pour des barres nettes.
- Contrôle automatique avant impression : relit chaque code-barres et QR et avertit s'il est illisible, si un texte déborde ou si un trait est trop fin.

### Étiquettes en rouleau, planches A4 et rapports PDF

- 10 modèles prêts : produit 100×50 (EAN-13), lot/DLC 60×40 (GS1 DataMatrix), logistique GS1 100×150 (SSCC), rayon 60×40, immobilisations 50×25 avec QR et compteur, adresse 89×36, planche A4 3×8 (70×37), liste A4 groupée avec totaux, bon de livraison et certificat A4.
- Formats libres de rouleaux, planches A4 configurables, rapports multipages à bandes et formulaires.
- Partagez vos modèles .deskitoprint et importez le XML .frx.

### 16 symbologies 1d, 2D et gs1

- 1D : EAN-13, EAN-8, UPC-A, UPC-E, Code 128, GS1-128, Code 39, Code 93, ITF, ITF-14, Codabar.
- 2D : QR Code, DataMatrix, GS1 DataMatrix, PDF417, Aztec.
- Identifiants d'Application GS1 natifs tels que (01){gtin}(17){dlc:yyMMdd}(10){lot} avec clé de contrôle automatique.

### Saisie, fichiers ou sql lecture seule

- Formulaire manuel généré automatiquement avec compteurs progressifs.
- Fichiers locaux : CSV, feuilles de calcul (.xlsx, .ods) et JSON.
- Bases en réseau local : requêtes SQL en lecture seule (SELECT uniquement avec @param) sur PostgreSQL, MySQL/MariaDB et SQL Server sans jamais écrire dans l'ERP.

### Poste de lecture code-barres

- Mode plein écran verrouillé par code PIN pour le poste d'expédition.
- Lecteur USB/Bluetooth ou caméra : extrait lot/DLC GS1, signale les doublons (série/SSCC) et lance l'impression automatiquement.

### Impression réseau local et PDF

- Découverte mDNS sur LAN, Zebra Link-OS (≥ 6.3) PDF Direct port 9100, IPP/IPPS (TLS, PDF ou PWG Raster en DPI natif) et impression système Android/PDF.
- Réglage X/Y en millimètres avec mire de centrage et historique local des impressions.

### Questions fréquentes

**Deskito Print exige-t-il un compte ou une connexion cloud ?**
Non. Aucun compte, aucune publicité, aucun cloud : il dialogue uniquement avec les imprimantes et bases de données de votre réseau local.

**Quelles imprimantes et quels codes sont pris en charge ?**
Zebra PDF Direct (port 9100), IPP/IPPS (PDF ou PWG Raster) et impression PDF Android, avec 16 formats 1D/2D et GS1 vérifiés par relecture.

**Puis-je lire des tableaux ou bases d'entreprise sans risque ?**
Oui. Ouvrez des fichiers CSV, .xlsx, .ods ou JSON locaux, ou lancez des requêtes SQL SELECT en lecture seule avec @param sur PostgreSQL, MySQL/MariaDB et SQL Server.

Fait partie de la suite Deskito (deskito.app) : des apps essentielles, locales et hors ligne sans compte. Gratuit pour un usage personnel et éducatif. Confidentialité : https://deskito.app/en/privacy/print

---

**Télécharger Deskito Print:** [Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoPrint) · [Windows](https://github.com/deskitoapp/print/releases/latest)

[www.deskito.app](https://www.deskito.app/fr/print) · [English](../../README.md)

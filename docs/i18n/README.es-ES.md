# Deskito Print: Etiquetas y QR

**Crea e imprime etiquetas de barras, QR, GS1 y PDF en impresoras WiFi/LAN.**

Diseña tu etiqueta una vez e imprímela rellenando campos a mano, escaneando códigos en el puesto de embalaje o cargando filas desde una hoja o base de datos. Siempre obtienes un PDF idéntico a la vista previa en cualquier impresora.

Deskito Print es un editor de etiquetas, generador de códigos de barras y creador de informes PDF para almacén, industria, tienda, oficina y hogar. Todo funciona en tu dispositivo y red local: sin nube, sin cuenta y sin anuncios.

### Lo que ves es lo que se imprime

- Un único motor dibuja el editor y el PDF final: la vista previa nunca engaña.
- Códigos alineados a los puntos reales del cabezal térmico (203, 300 o 600 dpi) para evitar barras borrosas.
- Verificación previa automática: decodifica cada código de barras y QR diseñado y avisa si no se lee, si el texto desborda o si una línea es demasiado fina.

### Etiquetas en rollo, hojas A4 e informes PDF

- 10 plantillas listas: producto 100×50 (EAN-13), lote y caducidad 60×40 (GS1 DataMatrix), logística GS1 100×150 (SSCC), precio 60×40, activos 50×25 con QR y contador, dirección 89×36, hoja A4 3×8 (70×37), listado A4 con grupos/totales, albarán y certificado A4.
- Formatos libres para rollo térmico, hojas A4 configurables, informes multipágina con bandas y formularios.
- Exporta plantillas .deskitoprint e importa XML .frx.

### 16 códigos de barras 1d, 2D y gs1

- 1D: EAN-13, EAN-8, UPC-A, UPC-E, Code 128, GS1-128, Code 39, Code 93, ITF, ITF-14, Codabar.
- 2D: QR Code, DataMatrix, GS1 DataMatrix, PDF417, Aztec.
- Identificadores de Aplicación GS1 nativos como (01){gtin}(17){caducidad:yyMMdd}(10){lote} con dígito de control automático.

### Datos manuales, archivos o sql de solo lectura

- Formulario manual automático desde los campos de la plantilla con contadores progresivos.
- Archivos locales: CSV, hojas de cálculo (.xlsx, .ods) y JSON.
- Bases de datos en LAN: consultas SQL de solo lectura (solo SELECT con parámetros @nombre) en PostgreSQL, MySQL/MariaDB y SQL Server sin escribir jamás en tu ERP.

### Puesto de escáner de códigos

- Modo a pantalla completa con PIN de bloqueo para operarios.
- Compatible con lectores USB/Bluetooth o cámara: separa lote y caducidad GS1, avisa de duplicados (serie/SSCC) e imprime automáticamente.

### Impresión directa en red local y PDF

- Detección mDNS en LAN, impresoras Zebra Link-OS (≥ 6.3) por PDF Direct puerto 9100, IPP/IPPS (TLS, PDF o PWG Raster a DPI nativos) e impresión Android/PDF.
- Calibración X/Y en milímetros con cruz de prueba e historial local para reimprimir al vuelo.

### Preguntas frecuentes

**¿Deskito Print necesita nube, Internet o cuenta?**
No. Sin cuenta, sin nube ni anuncios: todo corre en tu dispositivo y solo se comunica con impresoras y bases de datos en tu red local.

**¿Qué impresoras y códigos de barras admite?**
Zebra PDF Direct (puerto 9100), IPP/IPPS (PDF o PWG Raster) e impresión PDF de Android, con 16 simbologías 1D/2D y GS1 comprobadas antes de imprimir.

**¿Puede leer hojas de cálculo o bases de datos con seguridad?**
Sí. Carga archivos CSV, .xlsx, .ods o JSON locales, o ejecuta consultas SQL SELECT de solo lectura con parámetros @nombre en PostgreSQL, MySQL/MariaDB y SQL Server.

Parte de la familia Deskito (deskito.app): apps esenciales, locales y offline sin cuenta ni nube. Gratis para uso personal y educativo. Privacidad: https://deskito.app/en/privacy/print

---

**Descargar Deskito Print:** [Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoPrint) · [Windows](https://github.com/deskitoapp/print/releases/latest)

[www.deskito.app](https://www.deskito.app/es/print) · [English](../../README.md)

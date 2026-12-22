# Deskito Print: Etiquetas e QR

**Crie e imprima etiquetas barcode, QR, GS1 e PDFs em impressoras WiFi/LAN.**

Crie sua etiqueta uma vez e imprima preenchendo campos à mão, bipando códigos na bancada ou puxando dados de planilhas e bancos de dados. Toda impressão sai como um PDF idêntico à prévia, em qualquer impressora.

O Deskito Print é um editor de etiquetas, gerador de código de barras e construtor de relatórios PDF para armazéns, lojas, escritórios e uso doméstico. Tudo roda no aparelho e na rede local: sem nuvem, sem conta e sem anúncios.

### O que você vê é o que imprime

- Um único motor desenha o editor e o PDF final: a prévia nunca engana.
- Códigos alinhados aos pontos reais da cabeça térmica (203, 300 ou 600 dpi) para leitura perfeita.
- Checagem automática pré-impressão: decodifica cada barcode e QR criado e avisa se houver falha de leitura, texto cortado ou traço fino demais.

### Rolos térmicos, folhas A4 e relatórios PDF

- 10 modelos prontos: produto 100×50 (EAN-13), lote/validade 60×40 (GS1 DataMatrix), logística GS1 100×150 (SSCC), gôndola 60×40, patrimônio 50×25 com QR e contador, endereço 89×36, folha A4 3×8 (70×37), lista A4 com grupos/totais, romaneio e certificado A4.
- Formatos livres para rolo térmico, folhas A4 configuráveis, relatórios multipágina em faixas e formulários.
- Exporte modelos .deskitoprint e importe XML .frx.

### 16 códigos de barras 1d, 2D e gs1

- 1D: EAN-13, EAN-8, UPC-A, UPC-E, Code 128, GS1-128, Code 39, Code 93, ITF, ITF-14, Codabar.
- 2D: QR Code, DataMatrix, GS1 DataMatrix, PDF417, Aztec.
- Suporte nativo a Application Identifiers GS1 como (01){gtin}(17){validade:yyMMdd}(10){lote} com dígito verificador automático.

### Dados manuais, arquivos ou sql somente leitura

- Formulário manual gerado automaticamente dos campos do modelo com contadores sequenciais.
- Arquivos locais: CSV, planilhas (.xlsx, .ods) e JSON.
- Bancos de dados na LAN: consultas SQL somente leitura (apenas SELECT com @param) em PostgreSQL, MySQL/MariaDB e SQL Server sem jamais gravar no ERP.

### Estação de leitor de códigos

- Modo tela cheia com bloqueio por PIN para operação em bancada.
- Funciona com leitores USB/Bluetooth ou câmera: interpreta GS1, alerta sobre série/SSCC duplicado e imprime automaticamente.

### Impressão direta em rede local e PDF

- Descoberta mDNS na LAN, impressoras Zebra Link-OS (≥ 6.3) via PDF Direct porta 9100, IPP/IPPS (TLS, PDF ou PWG Raster em DPI nativo) e impressão Android/PDF.
- Ajuste fino X/Y em milímetros com cruz de teste e histórico local para reimpressão rápida.

### Perguntas frequentes

**O Deskito Print precisa de nuvem, Internet ou conta?**
Não. Sem conta, sem nuvem e sem anúncios: tudo funciona localmente e conversa apenas com impressoras e bancos de dados da sua rede local.

**Quais impressoras e códigos de barras são compatíveis?**
Zebra PDF Direct (porta 9100), IPP/IPPS (PDF ou PWG Raster) e impressão PDF do sistema, com 16 simbologias 1D/2D e GS1 validadas antes da impressão.

**Posso conectar planilhas ou bancos da empresa com segurança?**
Sim. Abra arquivos CSV, .xlsx, .ods e JSON locais ou execute consultas SQL SELECT somente leitura com @param em PostgreSQL, MySQL/MariaDB e SQL Server.

Parte da família Deskito (deskito.app): apps essenciais, offline e locais sem conta nem nuvem. Grátis para uso pessoal e educacional. Privacidade: https://deskito.app/en/privacy/print

---

**Baixar Deskito Print:** [Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoPrint) · [Windows](https://github.com/deskitoapp/print/releases/latest)

[www.deskito.app](https://www.deskito.app/pt/print) · [English](../../README.md)

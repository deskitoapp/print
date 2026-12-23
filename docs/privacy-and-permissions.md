# Deskito Print: privacy and permissions

Deskito apps work on your device. There is no Deskito account, no advertising, no tracking and no analytics, and no usage data is collected. This page lists exactly what the app can access and why.

## Network

The app connects only to printers and databases you add on your local network. There is no Deskito server, no telemetry and no account.

```mermaid
flowchart LR
  app["Deskito Print"] -->|"PDF / raster"| printer["Label and office printers<br/>on your LAN"]
  db[("Your databases<br/>read-only SELECT")] -->|rows| app
  sheet[("CSV · XLSX · ODS · JSON")] --> app
  app -.-x|"no Deskito server"| net(("Internet"))
```

## Android permissions

| Permission | Why |
| :--- | :--- |
| **INTERNET, ACCESS_NETWORK_STATE** | To reach printers (port 9100, IPP) and databases on your local network. |
| **CAMERA** | To scan barcodes in the scan station. |

You can check them on your phone in **Settings → Apps → Deskito Print → Permissions**, or in the "About this app" section of the Google Play listing.

## Where your data is stored

- **Android:** in the app's private storage, readable only by the app.
- **Windows:** `%APPDATA%\Deskito Print`. The program itself is installed separately, so updating or uninstalling keeps your data. Delete this folder to reset the app.
- **Stored as:** On the device. Database passwords are kept in the system keychain.

## What is never collected

- No account, e-mail or phone number.
- No analytics, crash reporting or advertising identifiers.
- No contacts, location or call logs.

Full policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy). Questions: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com).

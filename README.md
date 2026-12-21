<p align="center">
  <b>SpedHub – die Plattform für virtuelle Speditionen und Busunternehmen in Euro Truck Simulator 2 und American Truck Simulator</b><br>
  <a href="https://sped-hub.com">sped-hub.com</a> ·
  <a href="https://github.com/sped-hub/SpedHub/releases/latest">Download</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="SECURITY.md">Sicherheit</a> ·
  <a href="#english">English</a>
</p>

---

## Was ist SpedHub?

SpedHub ist ein komplettes Verwaltungssystem für virtuelle Speditionen und Busunternehmen: Disposition, Fuhrpark, Personal, Finanzen und Lohn, Fahrtenschreiber, Frachtbörse, Live-Karte, Konvois, Saison-Events, Ranglisten und Discord-Anbindung.

Der **SpedHub-Client** für Windows erfasst deine Touren automatisch, während du fährst. Du musst nichts eintragen.

Dieses Repository enthält **keinen Quellcode**. Hier findest du die offiziellen Downloads, das Änderungsprotokoll und alle Infos dazu, was SpedHub auf deinem PC macht.

## Download und Installation

1. Lade `SpedHub-Setup.exe` aus dem [neuesten Release](https://github.com/sped-hub/SpedHub/releases/latest) herunter. Du bekommst den Client auch direkt im Portal auf [sped-hub.com](https://sped-hub.com).
2. Starte die Datei. Der Client findet ETS2 und ATS in allen Steam-Bibliotheken und richtet alles ein.
3. Melde dich mit deinem SpedHub-Konto an. Danach aktualisiert sich der Client selbst.

**Prüfsumme:** Zu jedem Release steht die SHA-256-Prüfsumme der Setup-Datei dabei. So prüfst du, dass deine Datei echt und unverändert ist (PowerShell):

```powershell
Get-FileHash .\SpedHub-Setup.exe -Algorithm SHA256
```

Kommt derselbe Wert heraus wie im Release, ist die Datei original.

## Was installiert SpedHub auf deinem PC?

Wir wollen, dass du genau weißt, was auf deinem Rechner passiert.

| Datei | Wo | Wann | Was sie tut |
|---|---|---|---|
| SpedHub-Client | Installationsordner | immer | Die Desktop-App. Sie zeigt das Portal, erfasst Touren und schickt sie an den SpedHub-Server (sped-hub.com). Von dort kommen auch die Updates. |
| `spedhub-telemetry.dll` | `<Spiel>\bin\win_x64\plugins` | immer | Telemetrie-Plugin über die offizielle Telemetrie-Schnittstelle von SCS: Geschwindigkeit, Auftrag, Position, Schaden. Es gibt die Daten nur an den Client auf deinem PC weiter. |
| SpedHub Cockpit: `spedhubcp.exe`, `spedhubcp.dll` | Benutzerdaten-Ordner von SpedHub und Plugin-Ordner | nur wenn du das **Cockpit (Beta)** einschaltest: Erst dann lädt der Client es vom SpedHub-Server, mit Prüfsummen-Kontrolle. Schaltest du es aus, entfernt SpedHub das Plugin wieder aus dem Spiel. | Zeigt einen Bildschirm im Fahrerhaus. `spedhubcp.exe` zeichnet ihn, mit Karte und, wenn du willst, Musik und Videos aus dem Internet. `spedhubcp.dll` bringt das Bild ins Spiel: Sie klinkt sich dafür in die Grafikausgabe ein und nimmt Mausklicks entgegen. Beruht auf [WestPlay](https://github.com/enes-less/WestPlay), siehe [cockpit/](cockpit/). |

Die Plugins im Spiel (`spedhub-telemetry.dll`, `spedhubcp.dll`) verbinden sich nur mit Programmen **auf deinem eigenen PC** (127.0.0.1), nicht mit dem Internet.

## Virenscanner schlägt an?

Manche Virenscanner, zum Beispiel Norton, melden einzelne SpedHub-Dateien mit einer **generischen Erkennung** wie `…-gen`. Das passiert vor allem beim Cockpit-Plugin. Der Grund: Es klinkt sich in die Grafik des Spiels ein, um den Bildschirm im Lkw zu zeichnen, und neue Versionen kennt der Virenscanner noch nicht.

Was du tun kannst:
- Prüfe die Prüfsumme deiner Setup-Datei, siehe oben.
- Melde es uns, siehe [SECURITY.md](SECURITY.md). Wir reichen die Datei beim Hersteller als Fehlalarm ein.
- Seit Client 1.7.45 ist das Cockpit nicht mehr im Installer. Es wird nur geladen, wenn du es einschaltest. Nutzt du es nicht, kommt die Datei gar nicht erst auf deinen PC.

Wir empfehlen nicht, den Virenscanner abzuschalten.

## Fehler melden und Hilfe

- **Hilfe und Fragen:** Support im Portal auf [sped-hub.com](https://sped-hub.com) oder auf unserem Discord.
- **Fehler:** über [Issues](https://github.com/sped-hub/SpedHub/issues). Bitte mit Client-Version und Screenshot.
- **Sicherheitsprobleme:** bitte nicht öffentlich, siehe [SECURITY.md](SECURITY.md).

## Lizenz

SpedHub ist **keine Open-Source-Software**. Alle Rechte liegen beim Betreiber, siehe [LICENSE](LICENSE). Du darfst den Client kostenlos herunterladen und für SpedHub nutzen. Kopieren, Weitergeben in veränderter Form, Zurückentwickeln und Nachbauen sind nicht erlaubt.

Ausnahme: Das **SpedHub Cockpit** beruht auf WestPlay und hat seine eigenen Lizenzangaben im Ordner [cockpit/](cockpit/). Bibliotheken von Drittanbietern behalten ihre eigenen Lizenzen.

Euro Truck Simulator 2 und American Truck Simulator sind Marken von SCS Software. SpedHub ist ein Fanprojekt und steht in keiner Verbindung zu SCS Software.

---

<a id="english"></a>

## English

**SpedHub** is a complete management platform for virtual trucking and bus companies in Euro Truck Simulator 2 and American Truck Simulator: dispatch, fleet, staff, finances and payroll, tachograph, freight market, live map, convoys, seasonal events, leaderboards and Discord integration. The Windows **SpedHub client** records your jobs automatically while you drive.

This repository contains **no source code**. It hosts the official downloads, the changelog, and information about what SpedHub does on your PC.

### Download

Get `SpedHub-Setup.exe` from the [latest release](https://github.com/sped-hub/SpedHub/releases/latest) or from the portal at [sped-hub.com](https://sped-hub.com). Each release lists the SHA-256 checksum of the installer. Check it with `Get-FileHash .\SpedHub-Setup.exe -Algorithm SHA256` in PowerShell.

### What SpedHub installs

| File | Where | When | What it does |
|---|---|---|---|
| SpedHub client | install folder | always | The desktop app. It shows the portal, records jobs and sends them to the SpedHub server (sped-hub.com), which also delivers updates. |
| `spedhub-telemetry.dll` | `<game>\bin\win_x64\plugins` | always | Telemetry plugin using SCS's official telemetry interface (speed, job, position, damage). It passes data only to the client on your PC. |
| SpedHub Cockpit: `spedhubcp.exe`, `spedhubcp.dll` | SpedHub user data folder and plugins folder | only if you turn on **Cockpit (Beta)**: only then does the client download it from the SpedHub server, with checksum verification. Turning it off removes the plugin from the game again. | Shows a screen in the cab. `spedhubcp.exe` draws it, with a map and, if you like, music and videos from the internet. `spedhubcp.dll` puts the picture into the game: it hooks into the graphics output and handles mouse input. Based on [WestPlay](https://github.com/enes-less/WestPlay), see [cockpit/](cockpit/). |

The in-game plugins (`spedhub-telemetry.dll`, `spedhubcp.dll`) connect only to programs **on your own PC** (127.0.0.1), not to the internet.

### Antivirus warnings

Some antivirus products (for example Norton) flag individual SpedHub files with a **generic detection** (`…-gen`), mostly the Cockpit plugin. It hooks into the game's graphics to draw the in-cab screen, and new builds are not yet known to the scanner. Please verify the installer checksum and report it to us ([SECURITY.md](SECURITY.md)). We submit such files to the vendor as false positives. Since client 1.7.45 the Cockpit is no longer part of the installer: it is only downloaded when you turn it on.

### License

SpedHub is **not open source**. All rights reserved, see [LICENSE](LICENSE). The **SpedHub Cockpit** is based on WestPlay and carries its own license information in [cockpit/](cockpit/). Third-party libraries keep their own licenses.

Euro Truck Simulator 2 and American Truck Simulator are trademarks of SCS Software. SpedHub is a fan project and is not affiliated with SCS Software.

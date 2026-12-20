# Sicherheit / Security

## Sicherheitsproblem melden

Hast du eine Sicherheitslücke in SpedHub gefunden? Bitte melde sie **nicht öffentlich** als Issue.

- Über GitHub: Reiter **Security → Report a vulnerability** (private Meldung, nur das Team sieht sie).
- Oder über den Support im Portal auf [sped-hub.com](https://sped-hub.com), Thema „Sicherheit“.

Bitte beschreibe, was passiert, wie man es nachstellen kann und welche Version betroffen ist. Wir melden uns so schnell wie möglich.

## Virenscanner-Meldungen (Fehlalarme)

Meldet dein Virenscanner eine SpedHub-Datei?

1. **Prüfe die Setup-Datei:** Ihre SHA-256-Prüfsumme steht im jeweiligen [Release](https://github.com/sped-hub/SpedHub/releases). PowerShell: `Get-FileHash .\SpedHub-Setup.exe -Algorithm SHA256`
2. **Schreib uns:** Name des Virenscanners, genaue Bezeichnung der Erkennung, betroffene Datei und Version, am besten mit Screenshot. Wir reichen die Datei beim Hersteller als Fehlalarm ein.
3. **Lass die Datei in der Quarantäne,** bis das geklärt ist. Betrifft es nur das Cockpit (`spedhubcp.dll`/`spedhubcp.exe`), funktioniert der Rest von SpedHub weiter.

Was jede Datei tut, steht im [README](README.md#was-installiert-spedhub-auf-deinem-pc).

---

**English:** Please report security issues privately via **Security → Report a vulnerability** on GitHub or via support at [sped-hub.com](https://sped-hub.com), not as a public issue. For antivirus warnings, verify the installer's SHA-256 checksum from the release and send us the scanner name, detection name, file and version. We will submit false positives to the vendor.

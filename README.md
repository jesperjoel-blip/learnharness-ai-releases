# LearnHarness – Downloads

Hier liegen **nur die fertigen Windows-Installer** und die Update-Datei (`latest.yml`) der
LearnHarness-Desktop-App. Der Quellcode liegt im privaten Repo
[`learnharness-ai`](https://github.com/jesperjoel-blip/learnharness-ai) und ist hier nicht enthalten.

## Download

[**Neueste Version herunterladen**](https://github.com/jesperjoel-blip/learnharness-ai-releases/releases/latest)
– dort liegt der Installer der aktuellen Version (`LearnHarness-Setup-<version>.exe`).

## Installation und Updates

1. Installer herunterladen und ausführen (pro Benutzer, keine Admin-Rechte nötig).
2. Ab Version **1.1.0** prüft die App ~6 Sekunden nach dem Start automatisch auf Updates und meldet
   neue Versionen mit einem Hinweis unten im Fenster („Jetzt aktualisieren“).
   Zusätzlich: **Einstellungen → App & Updates → Nach Updates suchen**.
3. Updates ersetzen nur die Programmdateien. Die App startet neu und bleibt **dieselbe App** –
   Sitzungen, Lernkarten und Einstellungen bleiben erhalten.

Versionen **vor 1.1.0** enthalten noch keinen Updater. Deshalb `1.1.0` einmal manuell installieren;
ab dann laufen alle weiteren Updates automatisch.

### Hinweise

- Der Installer ist **nicht codesigniert**. Windows SmartScreen kann „Unbekannter Herausgeber“ melden
  („Weitere Informationen“ → „Trotzdem ausführen“).
- Die Dateien in einem Release nicht umbenennen: Die App lädt exakt die in `latest.yml` genannten
  Namen (`LearnHarness-Setup-<version>.exe`, `latest.yml`, `.blockmap`).
- Die App wird pro Benutzer nach `%LOCALAPPDATA%\Programs\LearnHarness` installiert.
- Lerndaten liegen unter `%APPDATA%\learnharness-ai` (Update-Log: `updates.log` im selben Ordner) und
  werden von Updates und Deinstallation nicht gelöscht.

## Warum ist dieses Repo öffentlich?

Auto-Update läuft ohne Anmeldung: Die App ruft
`https://github.com/jesperjoel-blip/learnharness-ai-releases/releases/latest/download/latest.yml` ab.
Bei einem privaten Repo antwortet GitHub mit „401 Login required“. Öffentlich sind hier nur die
Installer – der Quellcode bleibt privat.

## Releases veröffentlichen

Nicht hier, sondern im Quellcode-Repo:

```powershell
npm run release        # baut und lädt hierher hoch (bump vorher die Version)
# oder: Tag pushen, GitHub Actions macht den Rest
git tag v1.1.1; git push origin v1.1.1
```

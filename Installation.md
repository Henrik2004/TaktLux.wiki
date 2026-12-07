# Installation
 
## Voraussetzungen
- [Node.js](https://nodejs.org/) ab Version 18
- Nur für USB-DMX: Python 3. Unter macOS und Linux zusätzlich `pip install pyserial`. Unter Windows sind keine `pip`-Pakete nötig.
 
Ein `npm install` ist nicht nötig, TaktLux hat keine Abhängigkeiten.
 
## Herunterladen
```bash
git clone https://github.com/Henrik2004/TaktLux.git
cd TaktLux
```
Alternativ ein Archiv von der [Releases-Seite](https://github.com/Henrik2004/TaktLux/releases) laden und entpacken.
 
## Starten
| System | Befehl |
|---|---|
| Windows | Doppelklick auf `start.bat` |
| macOS / Linux | `./start.sh` |
| Überall | `node server.js` |
 
Das Dashboard läuft auf `http://localhost:8765`. Die Startskripte öffnen den Browser selbst.
 
## Erste Schritte
TaktLux startet im **Standby**: Es wird kein Show-DMX gesendet, bis du **Show starten** klickst. So kannst du in Ruhe patchen.
Zum Ausprobieren ohne Musik gibt es **Demo 128 BPM** und **Demo 142 BPM**.
 
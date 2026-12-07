# Konfiguration
 
## Umgebungsvariablen
| Variable | Standard | Zweck |
|---|---|---|
| `PORT` | `8765` | Port des Webservers |
| `HOST` | `0.0.0.0` | Netzwerkadresse, an die der Server bindet |
| `TAKTLUX_DATA_DIR` | `data/` | Ordner für Konfiguration und Cache |
 
`start.bat` öffnet immer Port 8765 im Browser, auch wenn `PORT` anders gesetzt ist.
 
## Dateien
- `data/config.json`: deine Einstellungen. Vorlage: `data/config.example.json`.
- `fixtures/`: mitgelieferte Profile.
 
## Backup und Umzug
Die Show lässt sich als `.taktlux.json` exportieren und auf einem anderen Rechner importieren. Übernommen werden unter anderem Rig, eigene Fixtures, Cues, Szenen sowie MIDI-, OS2L-, Art-Net- und sACN-Einstellungen. Den USB-DMX-Port stellst du am neuen Rechner neu ein.
 
## Tests
```bash
node tests/verify.mjs
```
 
# Fernsteuerung per Handy und Tablet
 
1. TaktLux am PC starten und dort die Show laufen lassen.
2. Handy ins selbe WLAN bringen.
3. Oben **Handy / WLAN** klicken und den QR-Code scannen (oder `http://<PC-IP>:8765` öffnen).
 
Läuft die PC-Show, wird das Handy zur Fernsteuerung. Der PC bleibt Master für Audio, DMX, MIDI und OS2L. Ist am PC kein Dashboard offen, arbeitet das Handy eigenständig.
 
Über das Browser-Menü lässt sich TaktLux **zum Startbildschirm hinzufügen**. Der Button **Wach** hält den Bildschirm an, sofern der Browser das unterstützt. Über eine unverschlüsselte `http://`-Adresse im WLAN bieten viele Browser diese Funktion nicht an.
 
## Sicherheit
Der Server ist standardmäßig im ganzen Netzwerk erreichbar und hat **keine Anmeldung**. Jeder im selben Netz kann die Show steuern und Einstellungen ändern.
- Nutze ein eigenes, passwortgeschütztes WLAN, kein Gäste-WLAN der Location.
- Gib den Port nie ins Internet frei.
- Ohne Fernsteuerung kannst du den Zugriff auf den PC beschränken: `HOST=127.0.0.1 node server.js` (PowerShell: `$env:HOST="127.0.0.1"; node server.js`).
 
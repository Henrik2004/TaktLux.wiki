# Fehlerbehebung
 
## Die Lampen bleiben dunkel
- Wurde **Show starten** (bzw. **DMX LIVE** in SHOW) geklickt? Im Standby wird kein Show-DMX gesendet.
- Ist ein Ausgang verbunden (USB-DMX, Art-Net oder sACN)?
- Stimmen Startadresse, Universe und Kanalmodus mit der Lampe überein?
- Ist Blackout aktiv oder ein Master auf 0?
 
## Keine Reaktion auf Musik
- Beim Teilen **Systemaudio teilen** aktiviert?
- Richtiges Eingangsgerät gewählt und **Eingang starten** geklickt?
 
## Handy lädt die Seite nicht
- Sind PC und Handy im selben Netz? Gäste-WLANs trennen Geräte oft voneinander.
- Windows-Firewall: Node.js im **privaten** Netzwerk zulassen. Der Dialog **Handy / WLAN** kann den passenden PowerShell-Befehl kopieren (als Administrator ausführen).
 
## USB-DMX verbindet nicht
- Ist Python 3 installiert? Unter macOS/Linux auch `pyserial`?
- Nutzt ein anderes Programm den Adapter?
- Linux: Hat dein Benutzer Zugriff auf `/dev/ttyUSB*` (oft Gruppe `dialout`)?
 
## Weiterhin Probleme?
[Issue eröffnen](https://github.com/Henrik2004/TaktLux/issues) und Betriebssystem, Node-Version, Adapter und Fehlermeldung angeben.
 
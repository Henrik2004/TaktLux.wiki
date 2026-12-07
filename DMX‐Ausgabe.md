# DMX-Ausgabe
 
## USB-DMX
Unterstützt werden **Enttec Open DMX / FTDI RS485** und **Enttec DMX USB Pro**. Wähle das passende Protokoll und klicke **Verbinden**.
 
| System | Treiberweg | Zusätzlich nötig |
|---|---|---|
| Windows | FTDI D2XX (`ftd2xx.dll`), sonst COM-Port | Python 3 |
| macOS | `/dev/cu.usbserial*` | Python 3, `pyserial` |
| Linux | `/dev/ttyUSB*`, `/dev/ttyACM*` | Python 3, `pyserial` |
 
## Art-Net
UDP, Port 6454. Standardziel ist `255.255.255.255` (Broadcast), Universe 0. Im Dashboard Ziel-IP und Universe einstellen, dann **Art-Net an**.
 
## sACN (ANSI E1.31)
UDP, Port 5568. Bleibt die Ziel-IP leer, wird per Multicast (`239.255.0.x`) gesendet, sonst per Unicast. Standard: Universe 1, Priorität 100.
 
## Lampen patchen
1. Im **EDITOR** die Lampe anklicken.
2. Im Inspector Profil und Startadresse setzen. Der Button **Frei** sucht die nächste freie Adresse.
3. Mit dem **Test-Flash (2 s)** prüfen, ob die richtige Lampe reagiert.
 
## Hardware-Schutz
Der LED-Strobe blitzt reinweiß. Halogen-Blinder erhalten 6 % Vorheizung, maximal 85 % und kein Strobo-Flackern. Dafür muss der Kanal die Rolle **Halogen Blinder** haben.
 
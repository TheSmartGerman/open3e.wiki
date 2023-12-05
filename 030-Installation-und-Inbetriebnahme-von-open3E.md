
# Raspberry aufsetzen
Im Internet gibt es genug Anleitungen ein Raspberry aufzusetzen. Diese ist sicher sehr Umfangreich: https://www.raspberrypi.com/documentation/computers/getting-started.html

Empfehlung (persönlicher Geschmack):
- Mit Raspberry Pi Imager SD-Karte erstellen
- Lite OS (ohne Desktop)
- Alle Einstellungen am Raspberry Pi Imager vornehmen
-- Wifi Netzwerk / Password
-- Sprache / Zeitzone
-- Hostname
-- SSH aktiviren
-- alternativen User (nicht Pi)

Im prinzip kann, wenn alles aufgesetzt ist und der Pi nur noch von CAN auf MQTT umsetzt die SD Karte auf "nur lesen" gesetzt werden. 
https://www.hamspirit.de/10871/raspberry-pi-mit-read-only-filesystem-optimieren-ideal-fuer-den-portablen-einsatz/




# Open3E Installieren
Anweisungen auf der Startseite folgen:
- readme.md

## Open3e von Gibhub updaten
Die Entwicklung schreitet stetig vorran. Wie kann ich die aktuellsten Daten von GitHub laden.

ToDo

# Scannen der Systems

wir haben das Tool Open3E_depictSytem.py hinzugefügt, was das System abscannt und die  Konfigurationsdatei devices.json sowie die datapoints_Xy.py erzeugt. Open3Eclient dann mit der Kommandozeilenoption `-cnfg devices.json` ausführen

# Args per File übergeben

ihr könnt jetzt die Kommandozeilenargumente in eine Datei schreiben und die einfach mit '@FILENAME' aufrufen. Ein Template mit Namen args ist auch beigefügt, drin steht

![HerrP_0-1700582677300](https://github.com/TheSmartGerman/open3e/assets/9676982/dbc5339f-a4a7-4724-b4ab-4d9330ba2034)

Sollte in vielen Fällen passen, ansonsten einfach entsprechend bearbeiten. Der Aufruf von open3e erfolgt dann einfach mit

![HerrP_1-1700582839508](https://github.com/TheSmartGerman/open3e/assets/9676982/54619d4a-1995-4632-9f29-6b7c11a29a72)

ihr könnt auch noch Argumente wie -r 256 und so dahinter schreiben und natürlich auch im args File ergänzen.

Hier noch eine Umfangreichere Konfig:

```
--can
can0
--dev
vcal
--read
268,269,271,274,284,318,320,321,322,324,325,355,381,389,391,396,1043,1769,1771,1772,1775,1776,2333,2334,2346,2351,2487,2488,2496,2735,3016
--timestep
30
--mqtt
192.168.178.100:1883:open3e/vitocal250
--mqttformatstring
{device}_{ecuAddr:03X}_{didNumber:04d}_{didName}
--mqttuser
mqttusr:mqttpw
--listen
open3e/cmnd
--config
devices.json

```

## MQTT mit Username/Password

Falls Du MQTT mit Username und Passwort verwendest, musst Du diese Angaben in einer Option zusammenfassen, siehe Readme:

`-muser MQTTUSER:PASSW`

# Vorlagen
https://github.com/MyHomeMyData/iob.vis.vitocal250

# Script bei Systemstart automatisch starten

Hier verwendet _systemd_ letztlich hat [diese Anleitung](https://www.codementor.io/@ufuksfk/how-to-run-a-python-script-in-linux-with-systemd-1nh2x3hi0e) zum Erfolg geführt -> Script im Verzeichnis ausführen. Mit dem Ausführen des Python Scripts in _/usr/bin/python_ mit dem Übergabeparamter @args war nicht möglich. Vermutlich muss das "args" File auch kopiert werden. Daher die folgende Lösung:

Erst einmal einen Service anlegen:

`sudo nano /lib/systemd/system/open3e.service`

Script anlegen, Achtung auf User verzeichniss anpassen

![grafik](https://github.com/TheSmartGerman/open3e/assets/9676982/aa8b0be0-7138-43ce-b115-cdff0746b5f8)

```shell
[Unit]
Description=Open3e Service Script
After=multi-user.target

[Service]
Type=simple
Restart=on-failure
User=bege
ExecStart=/bin/bash -c 'cd /home/bege/open3e/ && python Open3Eclient.py @args'

[Install]
WantedBy=multi-user.target
```
![grafik](https://github.com/TheSmartGerman/open3e/assets/9676982/7c56cfd9-6502-4c5e-8ddc-33bed0f301a5)





 
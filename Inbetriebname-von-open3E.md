
# Raspberry aufsetzen

# Open3E Installieren
- readme.md

## aktuelles Projekt laden

# Scannen der Systems

wir haben das Tool Open3E_depictSytem.py hinzugefügt, was das System abscannt und die  Konfigurationsdatei devices.json sowie die datapoints_Xy.py erzeugt. Open3Eclient dann mit der Kommandozeilenoption `-cnfg devices.json` ausführen

# Args per File übergeben

ihr könnt jetzt die Kommandozeilenargumente in eine Datei schreiben und die einfach mit '@FILENAME' aufrufen. Ein Template mit Namen args ist auch beigefügt, drin steht

![HerrP_0-1700582677300](https://github.com/TheSmartGerman/open3e/assets/9676982/dbc5339f-a4a7-4724-b4ab-4d9330ba2034)

Sollte in vielen Fällen passen, ansonsten einfach entsprechend bearbeiten. Der Aufruf von open3e erfolgt dann einfach mit

![HerrP_1-1700582839508](https://github.com/TheSmartGerman/open3e/assets/9676982/54619d4a-1995-4632-9f29-6b7c11a29a72)

ihr könnt auch noch Argumente wie -r 256 und so dahinter schreiben und natürlich auch im args File ergänzen.

## MQTT mit Username/Password

Falls Du MQTT mit Username und Passwort verwendest, musst Du diese Angaben in einer Option zusammenfassen, siehe Readme:

`-muser MQTTUSER:PASSW`

# Vorlagen
https://github.com/MyHomeMyData/iob.vis.vitocal250

# Script bei Systemstart automatisch starten

Hier verwenden wir _systemctl_ https://tecadmin.net/setup-autorun-python-script-using-systemd/

Erst einmal einen Service anlegen:

`sudo nano /lib/systemd/system/open3e.service`

Script anlegen, Achtung auf User verzeichniss anpassen

`[Unit]
Description=My test service
After=multi-user.target[Service]
Type=simple
Restart=always
ExecStart=/usr/bin/python3 /home/<username>/open3e/Open3Eclient.py @args

[Install]
WantedBy=multi-user.target`




 
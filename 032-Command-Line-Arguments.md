# Kommandozeilen-Argumente von Open3Eclient.py
## Kommunikations-Schnittstelle
Es muss genau eine Kommunikations-Schnittstelle angegeben werden, über die Open3E Daten überträgt
### -c | --can

### -d | --doip

## Lesen & Schreiben per Kommandozeile
### -r | --read

### -w | --write

### komplexe Adressierung

## zyklisches Lesen per Kommandozeile
### -t | --timestep

## Lesen aller Datenpunkte
### -a |--scanall

## Raw Modus, Ausgabeformate, Verbose Information
### -raw | --raw

### -j | --json

### -v | --verbose

## MQTT Verbindung und Darstellung
### -m | --mqtt

### -muser | -- mqttuser

### -mfstr | --mqttformatstring

## MQTT Listener Modus
### -l | --listen

## ECU (Electronic Control Unit - Steuergerät)
Ein Viessmann One-Base (E3 Generation) System umfasst gewöhnlich mehrere ECUs. Die folgenden Parameter dienen dazu, Open3E Informationen zu dem System an die Hand zu geben. 

Grundsätzlich ist es nicht notwendig, auch nur einen der folgenden Parameter anzugeben. In diesem Fall arbeitet Open3E mit dem kompletten Informationssatz aus Open3Edatapoints.py primär auf die Adresse der MCU (Main Control Unit - Führungsgerät) 0x680. In diesem Fall ist von einem `--scanall` abzusehen, weil im Zuge eins Solchen früher oder später versucht wird, einen Datenpunkt auszulesen, der bei der angesprochenen ECU nicht existiert. Gewöhnlich steigt Open3E dann mit der Fehlermeldung 'Conditions not correct - 22h' aus.
 
### -dev | --device

### -tx | --ecuaddr

### -cnfg | --config

### Die Konfigurationsdatei

## Kommandozeilen-Parameter in Datei 
### @argsfile

# Kommandozeilen-Argumente von Open3E_depictSystem.py
## Kommunikations-Schnittstelle
### -c | --can

### -d | --doip

## Schreiben der Snapshot Daten-Dateien 
### -s | --simul



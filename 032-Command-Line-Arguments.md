# Kommandozeilen-Argumente von Open3Eclient.py
## Kommunikations-Schnittstelle
Es muss genau eine Kommunikations-Schnittstelle angegeben werden, über die Open3E Daten überträgt
### -c | --can
Bei Benutzung eines CAN Adapters wird hier der Name des CAN Device angegeben, gewöhnlich 'can0', so das Interface nicht vorher umbenannt wurde. Also z.B.

`-c can0`

Seit neuesten ist 'can0' als Default programmiert, man kann es also komplett weg lassen, wenn man den Interface-Kanal 'can0' verwendet. 

### -d | --doip
dieses Argument muss angegeben werden, wenn statt eines CAN Adapters eine Verbindung per Access Point Modus des E3 Gerätes hergestellt werden soll. In diesem Fall ist die entsprechende IP Adresse anzugeben, also bsw.

`-d 192.168.12.34`

Diese Option überschreibt die Angabe eines CAN Interfaces, wenn `-d` angegeben wurde, wird auf jeden Fall versucht, eine DoIP Verbindug herzustellen.

## Lesen & Schreiben per Kommandozeile
### -r | --read
Mit diesem Argument zeigt man Open3E an, dass Datenpunkte ausgelesen werden sollen. Hierzu wird die Nummer des Datenpunktes - der Data Identifier (DID) hinter dem -r angegeben. Soll die BusIdentification des Führungsgerätes gelesen werden, schreibt man 

`-r 256`

Es können mehrere zu lesende Datenpunkte mit Komma getrennt benannt werden. Möchte man ein paar DTC Listen auslesen, lautet die Angabe bsw.

`-r 257,258,259,260`

Soll von einem anderen als dem Führungsgerät (bzw. von einer von der Default ECU Adresse abweichenden Adresse) gelesen werden, so muss diese Adresse per Punkt getrennt vorangestellt werden, bsw. 

`-r 0x68C.256` oder gleichbedeutend `-r 1676.256`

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



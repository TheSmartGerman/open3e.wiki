# Homeassistant
## MQTT Sensor in configuration.yaml anlegen

Um die Übersichtlichkeit der configuration.yaml zu wahren, können getrennte MQTT-Config-Dateien genutzt werden.<br>
Sinnvoll ist es z.B. pro angebundener Hardware eine Datei zu generieren.<br>

Folgende Programmzeile ist in der "config/configuration.yaml" zu hinterlegen:

```yaml
mqtt:
  -sensor: !include_dir_merge_list mqtts/
```

Die einzelnen MQTT-Konfigurationen werden dann in einem Unterverzeichnis namens "mqtts" hinterlegt. Dieses muss händisch erstellt werden.

In diesem Verzeichnis können die .yaml gesammelt werden (bestehende MQTT-Sensoren und die neuen).

Die .yaml Datei muss die passenden MQTT Topics enthalten um zu den DIDs passende Sensoren abzubilden z.B.

```yaml
    - state_topic: open3e/vitocal/268
      name: Open3e Vitocal 268      
      unique_id: open3e_vitocal_268
      icon: mdi:tbd
```

Nun müssen die .yaml Dateien an dieser Stelle abgelegt werden.
HomeAssistant wird jede der Dateien beim Boot einlesen und auswerten.

## Beispielkonfigurationen
Basieren auf dieser Vorlage: https://github.com/MyHomeMyData/iob.vis.vitocal250 Daten für Homeassistant. 
* [Vitocal250](../homeautomation/homeassistant.txt)

Weitere Vorlagen könnten hier abgelegt werden.
* VX3
* ...


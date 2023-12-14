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

## MQTT Topics
Je nach Formatierung des Formatstrings, sehen die Topic unterschiedlich aus. diese müssen ggf. in der YAML angepasst werden.

```
-mfstr MQTTFORMATSTRING, --mqttformatstring MQTTFORMATSTRING
                        mqtt formatstring e.g. {ecuAddr:03X}_{device}_{didNumber:04d}_{didName}
```

TBD - Sinnvolle Formatierung



## Einfaches Beispiel

```
mqtt:
  sensor:
    - name: "Heizung_Aussentemperatur"
      unique_id: "Heizung_Aussentemperatur"
      state_topic: "open3e/OutsideTemperatureSensor/Actual"
      unit_of_measurement: "°C"
      state_class: measurement
      device_class: temperature
```


Ergibt:

![Stefan_Ge_0-1702142209325](https://github.com/TheSmartGerman/open3e/assets/9676982/4f18f1a0-3a80-4b56-aaa7-ef2b841f1420)


## Homeassistant Thermostat anlegen


## Homeassistant Water_Heater Entity anlegen (Entity/Card/Service)

Beispielkonfiguration in der configuration.yaml für eine Vitodens 300-W für die MQTT Water_Heater Integration bzw. Entity/Card, sowie den Water Heater Service:
```
mqtt:
  water_heater:
    - name: "Heizung_Wasserboiler"
      unique_id: "Heizung_Wasserboiler"
      modes:
        - "off"
        - "gas"
      mode_state_topic: "open3e/DomesticHotWaterOperationState/State"
      mode_state_template: "{{'off' if value_json == 0 else 'gas'}}"
      mode_command_topic: "open3e/cmnd"
      mode_command_template: >
        {% set values = { 'gas':'0101', 'off':'0000'} %}
        {% set cmd = {'mode': 'write-raw', 'data':[[531, values[value]]]} %}
        {{ cmd | to_json }}
      payload_on: "1"
      payload_off: "0"
      power_command_topic: "open3e/cmnd"
      power_command_template: >
        {% set values = { '1':'0101', '0':'0000'} %}
        {% set cmd = {'mode': 'write-raw', 'data':[[531, values[value]]]} %}
        {{ cmd | to_json }}
      temperature_state_topic: "open3e/DomesticHotWaterTemperatureSetpoint"
      temperature_command_topic: "open3e/cmnd"
      temperature_command_template: >
        {% set cmd = {'mode': 'write', 'data':[[396, value]]} %}
        {{ cmd | to_json }}
      current_temperature_topic: "open3e/DomesticHotWaterSensor/Actual"
      precision: 0.1
      max_temp: 60
      min_temp: 10
      temperature_unit: "C"
```

## Homeassistant Werte schreiben 

## Beispielkonfigurationen
Basieren auf dieser Vorlage (ioBroker): https://github.com/MyHomeMyData/iob.vis.vitocal250 Daten für Homeassistant. 
* [Vitocal250](../homeautomation/homeassistant/mqtt_sensors.txt)
direkter Link geht wohl nicht, habe hier aktuell einen branch aufgemacht:
- open3e -> Branch:Homeassistant -> Homeautomation / Homeassistant

Weitere Vorlagen könnten hier abgelegt werden.
* VX3
* ...

## MQTT Explorer als Hilfestellung
Mit Hilfe des MQTT Explorer können die Topics eingesehen und eingepflegt werden

![grafik](https://github.com/TheSmartGerman/open3e/assets/9676982/42896b55-5814-4e5e-94ac-528677036ddc)





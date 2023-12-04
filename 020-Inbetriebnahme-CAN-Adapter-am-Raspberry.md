# USB-CAN Adapter
## USB2CAN Adapter von INNO-Maker
Der USB2CAN Adapter von INNO Maker ist z.B. bei Amazon zu bekommen: https://www.amazon.de/dp/B07Q812QK8?ref=ppx_yo2ov_dt_b_product_details&th=1

![HerrP_0-1692178527286](https://github.com/TheSmartGerman/open3e/assets/9676982/ee04bbb2-9002-495f-b95f-0a06d6fda793)

Dieser wird auch gleich mit einem passenden DSUB-9 Adapter geliefert.

![grafik](https://github.com/TheSmartGerman/open3e/assets/9676982/be23146a-29cc-4914-ace2-aa51e7a53f36)

Eine Treiberinstallation ist i.d.R. nicht notwendig.

### Handbücher zum CAN2USB-Adapter
Hier noch einige Referenzen zum USB2CAN-Adapter, hier wird auch die Inbetriebnahme / Testen etc. beschrieben.
- https://github.com/INNO-MAKER/usb2can
- https://docs.rs-online.com/5b40/A700000008257389.pdf

## Weitere CAN-Adapter

weitere CAN-Adapter hier einfügen

# CAN Interface auf Funktion testen
Der CAN Adapter sollte vom System automatisch erkannt werden mit `ls usb` können angeschlossene USB Geräte angezeigt werden. Ist dies der Fall sollte als weiters Interface _can0_ zur Verfügung stehen.

Mit ‘ifconfig -a’ kann geprüft werden ob Geräte ‘can0’ im System vorhanden ist

 `ifconfig -a`

![grafik](https://github.com/TheSmartGerman/open3e/assets/9676982/85b71286-ae36-4687-ae1b-b86ee69199ca)

Ist der CAN-Adapter nicht im System vorhanden, kann mit _dmesg_ geprüft werden, ob es eine entsprechende Fehlermeldung im System gibt. 

Man kann die Ausgabe auch auf _CAN_ Filtern:

`dmesg | grep CAN`

![grafik](https://github.com/TheSmartGerman/open3e/assets/9676982/a86a92b4-4300-493b-9ace-872db29cbeae)

## Tool zum CAN Testen installieren
Die Installation eines Tools, in diesem Fall _CAN-Utils_ ist nicht zwingend notwendig. Kann aber bei der Fehlersuche helfen.

![grafik](https://github.com/TheSmartGerman/open3e/assets/9676982/d94ca988-50ae-4369-ba4e-3bcbfb7bd7f2)

### Tool CANDUMP mit Filter

`$ candump can0,680:7FFFFF,690:7FFFFF`
`can0 680 [4] 03 22 01 0C`
`can0 690 [8] 10 0C 62 01 0C 1C 01 17`
`can0 680 [3] 30 00 00`
`can0 690 [8] 21 01 4E 02 1B 01 00 55`

## Testen ob alles tut
`$ python3 Open3Eclient.py -c can0 -dev vcal -r 268 -v `

![grafik](https://github.com/TheSmartGerman/open3e/assets/9676982/3e869d36-caac-46ee-b431-caf4209a425d)


# CAN Interface automatisch starten

Persönlich gefällt mir die Varianten mit _systemd-networkd_

Hier die gesamte Anleitung: https://www.pragmaticlinux.com/2021/07/automatically-bring-up-a-socketcan-interface-on-boot/


    `sudo systemctl start systemd-networkd`

    `sudo systemctl enable systemd-networkd`


### CAN Statu abfragen

`ip -details link show can0`


Welcome to the open3e wiki!

Inbetriebnahme:

USB2CAN von Amazon: https://www.amazon.de/Konverter-Raspberry-Computer-Support-Windows/dp/B07Q812QK8/ref=sr_1_5?crid=1BWMLM8XOGAO9&keywords=can%2Binterface&qid=1701545021&sprefix=can%2Binter%2Caps%2C135&sr=8-5&th=1

![HerrP_0-1692178527286](https://github.com/TheSmartGerman/open3e/assets/9676982/ee04bbb2-9002-495f-b95f-0a06d6fda793)


# Handbücher
https://github.com/INNO-MAKER/usb2can
https://docs.rs-online.com/5b40/A700000008257389.pdf

# CAN interface testen
Mit ‘ifconfig -a’ kann geprüft werden ob Geräte ‘can0’ im System vorhanden ist
 `ifconfig -a`
![grafik](https://github.com/TheSmartGerman/open3e/assets/9676982/85b71286-ae36-4687-ae1b-b86ee69199ca)

Die Ausgabe von "dmesg" zu prüfen kann ebenfalls nicht schaden
`dmesg | grep CAN`
![grafik](https://github.com/TheSmartGerman/open3e/assets/9676982/a86a92b4-4300-493b-9ace-872db29cbeae)


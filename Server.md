# Server
Als Hardware für den Server kommt folgende Hardware zum Einsatz:
 * [Raspberry Pi 3 B+](https://www.reichelt.de/?ARTICLE=217696)
 * [SD-Karte](https://www.reichelt.de/SD-Karten-Micro-/INTENSO-3413470/3/index.html?ARTICLE=126587)
 * Netzteil MicroUSB 2,5A


## Vorbereitung
Das Image wird von der [Rasbian Seite](https://www.raspberrypi.org/downloads/raspbian/) geladen, entpackt und auf die SD-Karte kopiert. (Stand 04/2018: 2018-03-13-raspbian-stretch-lite.img)


### Linux
`
$ unzip 2018-03-13-raspbian-stretch-lite.zip
$ rm 2018-03-13-raspbian-stretch-lite.zip
$ sudo dd bs=4M if=2018-03-13-raspbian-stretch-lite.img of=/dev/mmcblk0 conv=fsync
`

## Grundinstallation
Auf der Bootpartition wird eine leere Datei mit dem Name `ssh` erzeugt. Dadurch wird SSH direkt beim ersten Start aktiviert.

Die WLAN Konfiguration wird in die Datei `wpa_supplicant.conf` geschrieben:
`
country=DE  #omit if US
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
network={
       ssid="<SSID>"
       psk="<PASSWORD>"
       key_mgmt=WPA-PSK
}
`

Danach kann der Server gestartet werden und ist unter mit `ssh pi@raspberrypi` erreichbar.

## raspi-config
Folgende Einstellungen werden mit dem Tool durchgeführt:

 * 1 Change User Password -> ****N**-master
 * 2 Network Options -> N1 Hostname -> homeNet

Ab hier ist der Server per SSH unter `pi@homeNet` und dem neuen Passwort erreichbar.


## Installation
`
$ sudo apt update
$ sudo apt upgrade
$ sudo apt install python3 python3-pip
`
 

## 433 MHz
`
$ pip3 install rpi-rf
` 
https://github.com/milaq/rpi-rf
UNDER CONSTRUCTION

# How to use Zigbee in Domoticz

## Links
How To Domoticz Zigbee2MQTT : [https://www.domoticz.com/wiki/Zigbee2MQTT](https://www.domoticz.com/wiki/Zigbee2MQTT)  
Firmware for CC2531 (zip-file) : [CC2531_DEFAULT_20201127.zip](https://github.com/Koenkk/Z-Stack-firmware/raw/master/coordinator/Z-Stack_Home_1.2/bin/default/CC2531_DEFAULT_20201127.zip)  

## Flash Hardware (on Raspberry)
Steps:  
1. Create a working directory (zigbee-mqtt)
1. Get the firmware and unzip
1. Get and build the software to flash
1. Flash the firmware

Commands:

> `mkdir zigbee-mqtt`  
> `cd zigbee-mqtt`  
> `wget "https://github.com/Koenkk/Z-Stack-firmware/raw/master/coordinator/Z-Stack_Home_1.2/bin/default/CC2531_DEFAULT_20201127.zip"`  
> `unzip CC2531_DEFAULT_20201127.zip`  

> `git clone https://github.com/dashesy/cc-tool.git`  
> `cd cc-tool`  
> `./configure`  
> `make`  

> `sudo ./cc-tool -e -w ../CC2531ZNP-Prod.hex`  

## Install Zigbee2MQTT Software


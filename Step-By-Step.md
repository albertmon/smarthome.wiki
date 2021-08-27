# Smarthome Step By Step 

## Make sure you have the hardware
Depending on your needs you must have
1. A computer   
  For the computer we selected the Raspberry 4 with  
   * memory: 4Gb or 8 Gb (preferred with Rhasspy),  
   * power adapter: 3A or 5A (with more than 1 transceiver or touch display),  
   * MicroSDHC memory card 32Gb or larger (for your music library with Kodi)  
   * Touch Display: Optional for easy manual control of Domoticz  
1. Hardware to communicate with sensors and switches:  
   Depending on your switches and sensors:
     * RFXCOM-XL (or other) Transceiver 433.92 Mhz  
     * Zigbee Dongle. We chose **CC2531**, but other hardware is now recommended for Zigbee2MQTT (see [here](https://www.zigbee2mqtt.io/information/supported_adapters.html))  
1. Only when using Rhasspy or other voice communication:  
     * Speaker and microphone (we use Jabra Speak 410)  
1. Remote controlled switches, sensors etc. 433Mhz or Zigbee

## Install your Raspberry Pi
Install your Raspberry Pi with the distributionFor the installation and configuration we use docker-compose. This makes all installation activities easy and keeps your system clean.
Follow the instructions on the official RaspberryPi website: [https://www.raspberrypi.org/documentation/computers/getting-started.html](https://www.raspberrypi.org/documentation/computers/getting-started.html)  

When your raspberry pi is up and running, connect to it:
* [Using Putty](../using-putty)
* [Using VNC](../using-vnc)

On the RPi get the smarthome software from github:
> `git clone https://github.com/albertmon/smarthome.git`  

goto the downloaded repository:  
> `cd smarthome`

Check your system and update/upgrade  
> `sudo scripts/system-check`

The tasks to perform are:  
2. [Install docker-compose](#install-docker-compose)  
3. [Install and configure MQTT](#install-and-configure-mqtt) (or use existing MQTT)  
4. [Install and configure Zigbee2MQTT](#install-and-configure-zigbee2mqtt)  
5. [Install Domoticz Zigbee2MQTT plugin](#install-domoticz-zigbee2mqtt-plugin)  
6. [Configure Domoticz](#configure-domoticz)  

## Install docker-compose  
The simplest way to install docker-compose (after installing docker) is by using pip (package installer for Python).  
Make sure you have pip3 installed by running
> `pip3 --version`  

If this commands returns an error, you have to install pip3:  

> `sudo apt update`  
> `sudo apt install python3-venv python3-pip`  

Install docker-compose:  

> `sudo pip3 install docker-compose`  

## Install and configure MQTT  

## Install and configure Zigbee2MQTT  

A simple (my preferred) way of connecting Zigbee devices to Domoticz is using **docker-compose**  
See [InstallDocker](../InstallDocker)  

## Install Domoticz Zigbee2MQTT plugin  
## Configure Domoticz  


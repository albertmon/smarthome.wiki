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
Install your Raspberry Pi (RPi) with the distribution including desktop (you can use this on your touch-screen)  
Follow the instructions on the official RaspberryPi website: [https://www.raspberrypi.org/documentation/computers/getting-started.html](https://www.raspberrypi.org/documentation/computers/getting-started.html)  

When your RPi is up and running, connect to it:
* [Using Putty](../using-putty)
* [Using VNC](../using-vnc)

On the RPi get the smarthome software from github:
First check if git is installed:

> `git --version`

When this command returns an error execute:

> `sudo apt install git`

Install the smarthome software
  
You have to perform the next tasks:  

1. Decide what you want and need:  
   * Decide where you want the software installed  
     I suggest a directory in your Home directory with a simple name e.g. `smart`, or `domo`
   * Do you want to install Domoticz?  
     * Do you use a Zigbee transceiver?  
     * Do you use an RFX or RFLink transceiver?  
   * Do you want to install Rhasspy?  
     * If so, what language do you want
     * What is your sound device?  

1. Set up the necessary software
   * Install the smarthome software.  
     The smarthome software contains tools and for the installation of Domoticz and Rhasspy.  
     You also get configuration files and additional software for Rhasspy to get it working (in English and Nederlands)    
     Create the directory where all the smarthome stuff will come. You can choose any name you want. I will name it **`domo`** in my commands. :
     > `mkdir ~/domo`  
     > `cd ~/domo`  
     > `git clone https://github.com/albertmon/smarthome.git`  

     Create a directory where your installation must come. You can choose any name you want. I will name it **`system`** in my commands.  
     > `mkdir system`  
     > `cd system`  
     
     Now you can run scripts to install and configure the necessary software

   * Check your system and update/upgrade and install necessary packages  
     Run the script that checks the necessary packages or adds them to your pi (docker, python pip  etc.)  

     > `sudo ../smarthome/scripts/system-check` 

     Now run the script that will install everyting using [docker-compose](https://docs.docker.com/compose/)  
     It will also create a tool in $HOME/bin called `doco` (I am lazy and did not want to type docker-compose everytime).
     **`dc`** is a very old UNIX program and I did not want to hide it, so I settled for doco. For some functions you get a shorthand
     (e.g. dcup to rebuild an start all containers)   
     The script will want to know several configuration variables (and give reasonable default suggestions)  

     > `sudo ../smarthome/scripts/software-setup`  

If all went well, you can now start your Home automation system with:

> `dcup`  


    If `dcup` returns: -bash: dcup: command not found 
    (or something like this) you must logout and login again on your pi  

All systems are running (enter dctop or dcps to check) but no lamps will be switched and no voice control is possible  
You will have to tell the computer about your lamps and other things and learn the computer to understand you when you speak and learn to talk back.
For more information click [here](../Home#the-simplest-way)  


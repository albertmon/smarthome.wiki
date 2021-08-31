# Smarthome Step By Step 

## Make sure you have the hardware
Depending on your needs you must have
1. A computer   
  For the computer we selected the Raspberry 4 [(see here)](https://www.raspberrypi.org/products/) with  
   * memory: 4Gb or 8 Gb (preferred with Rhasspy),  
   * power adapter: 3A or 5A (with more than 1 transceiver or touch display),  
   * MicroSDHC memory card 32Gb or larger (if you want to copy your music library for use with Kodi: No network traffic)  
   * Touch Display: Optional for easy manual control of Domoticz  
1. Hardware to communicate with sensors and switches:  
   Depending on your switches and sensors:
     * RFXCOM-XL (or other) Transceiver 433.92 Mhz  
     * Zigbee Dongle. We chose **CC2531**, but other hardware is now recommended for Zigbee2MQTT (see [here](https://www.zigbee2mqtt.io/information/supported_adapters.html))  
1. Only when using Rhasspy or other voice communication:  
     * (USB) Speaker and microphone (we use Jabra Speak 410, but other can be used)  
1. Remote controlled switches, sensors etc. 433Mhz or Zigbee. You can buy them almost everywhere.  
  **Make sure your controller device can communicate with your sensors and switches.**  

## Install your Raspberry Pi
Install your Raspberry Pi (RPi) with the distribution including desktop (you can use this on your touch-screen)  
Follow the instructions on the official RaspberryPi website: [https://www.raspberrypi.org/documentation/computers/getting-started.html](https://www.raspberrypi.org/documentation/computers/getting-started.html)  

When your RPi is up and running, connect to it:
* Using Putty Download from [www.putty.org](https://www.putty.org/)
* Using VNC Download from [www.realvnc.com](https://www.realvnc.com/en/connect/download/viewer/)

On the RPi get the smarthome software from github:
First check if git is installed:

> `git --version`

When this command returns an error execute:

> `sudo apt install git`

## Install the smarthome software
  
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

## Configure Domoticz  
If you do not use Domoticz you can skip this part  
When you have followed the Step-By-Step Guide so far, Domoticz is running.  
You can use the use your browser to read the [Domoticz Configuration](https://www.domoticz.com/wiki/Configuration) page in the Domoticz wiki  
You can connect to Domoticz on your pi using the url:  
> `http://\<ip or hostname of your pi\>:8080`  
Where you must fill in the correct ip or hostname of your pi.  

## Configure Rhasspy
Now you can configure Rhasspy.  
You can access your Rhasspy with the url:  
> `http://\<ip or hostname of your pi\>:12101`  
Where you must fill in the correct ip or hostname of your pi.  
**If you changed the Rhasspy port you have to change 12101 by that port number**  

Rhasspy has a good manual and it is good to read the Tutorials. You can read the documentation by clicking the last icon on the icon bar on the left.  

Software to handle intents is located in the smarthome repository.  
You can use this by copying it to the rhasspy profile directory:  

> (cd to directory `system`)  `sudo cp -rp ../smarthome/rhasspy/* volumes/rhasspy/profiles/nl/`  

After copying, you can configure Rhasspy to use this software by changing the Intent Handling settings:  
Intent Handling : Local Command  
Program : /profiles/nl/handler/intenthandler.py  

Do NOT forget to save the settings and restart Rhasspy

* When adding hardware you must restart the system (`dcrestart` or `sudo reboot`)
* When the system does not seem to work you can check by calling `dctop`.  
  You should see many lines with process info for every subsystem  
* For more info about the smarthome intenthandler goto [Tutorial Smarthome](TutorialSmarthome)


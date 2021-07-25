# Install Domoticz
For our smarthome I have chosen for Domoticz (Open Source, reliable community).  
Because I wanted to keep my system clean, all my tools are running in Docker-containers (for information about Docker, see [Install Docker](InstallDocker))

References: [Domoticz Wiki](https://www.domoticz.com/wiki/Main_Page)  

The installation of Domoticz using Docker is simple, with one exception: you have to grant the container access to devices, such as the transceiver to switch the lights.

I have written a script to do this automagically for all USB devices.  
You can find the scripts [here](https://github.com/albertmon/smarthome/tree/main/scripts)

You can run the script `docker-run-domoticz` in the shell with  
> `scripts/docker-run-domoticz`

The script will create a container named domoticz_1 running domoticz with access to all USB devices and create a directory named /home/_\<user\>_/domoticz with all the userdata .

Now you should be able to connect to domoticz on the pi at port 8080

You can add Hardware (Setup > Hardware) and add Devices. See the Domoticz [Configuration Page](https://www.domoticz.com/wiki/Configuration) in the Wiki



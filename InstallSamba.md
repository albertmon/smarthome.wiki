# Samba install in 2 steps
1. Download and install Samba  
  Execute the next commands in your shell:  
  `sudo apt-get update`  
  `sudo apt-get upgrade`  
  `sudo apt-get install samba`  
2. Share your directory  
  We assume that the directory you want to share is `/home/pi/Public`  
  First set the access for the directory to Read/Write/Execute for all and add the sticky bit to avoid inadvertently removing the directory:  
  (if the directory does not exist execute: `mkdir /home/pi/Public`)
  `chmod 1777 /home/pi/Public`  
  To share the directory, add the next lines at the end of the file /etc/samba/smb.conf:  
  `[share]`  
  `comment = Public shared folder`  
  `path = /home/pi/Public`  
  `browseable = yes`  
  `writable = yes`  
  `create mask = 0777`  
  `directory mask = 0777`  
  `public = yes`  


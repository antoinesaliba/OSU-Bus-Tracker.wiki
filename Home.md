# Welcome to the OSU-Bus-Tracker wiki!

***

## How to execute the python code in the server:

To execute the updater (python code): 
 1. Login via SSH  
    `ssh osubus@moxie.oswego.edu `
 2. To execute the updater in background and keep it running forever  
    `nohup python updaterXML.py > & /dev/null &` 
   
* If some modifications are done, you need to kill the process and execute it again. So, to kill the process:  
     `kill "PID_number"`   
 
* To see if the code is already running and to check the PID:  
     `top –U osubus` 
  
***
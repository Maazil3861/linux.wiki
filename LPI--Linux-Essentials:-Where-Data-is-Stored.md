# Linux Processes    
Note : processes directory is /proc  
* `ps` : list the processes currently running on the system.  
* `-u` : list the processes for a specific user.  
* `-e` : list the processes running on the system.    
* `H`  : list the processes with indented output showing the hierarchy.  
* `-f` : Full format listing including command argument. 
* `top` : Show statistics on the processor,RAM and running processor.   
    
`view hierarchy process` $ ps -rH |less 
`check which process is run for other user account` $ ps -u username  
`show all process run on the system for all user` $ ps -e   
`show all process with hierarchy run on the system for all user` $ ps -eH  
`show all process run on the system` $ ps -e --forest    
`show all process run on the system` $ ps -efH  
`top running process ` $ top  
Note : Kill the process to enter their PID .  


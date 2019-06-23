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

# System Logging 
Note : Log files use administrator for security and other purpose. More log files under /var/log directory.   
Not : log folder and their description (which information is store on this log file).    
`show the log file` # ls 
boot.log file : This file record information of system boot.  
messages file also known sys log file :  what is going on in the system.It's general purpose of log file that content information of various services run on computer not every services.  
secure log file : basically user defense report.  
`open log file `# dmesg | less  
`specific log` # demsg | grep console   
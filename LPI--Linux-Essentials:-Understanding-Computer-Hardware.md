# Hardware   
* `cat/proc/cupinfo` : view the cupinfo file to gather details on the processor.  
* `free` : view RAM statistics for the system.  
* `-m` : show output in MB  
* `-g` : show output in GB  
* `dmidecode` : Show details about the motherboard,BIOS,processor and RAM on a system.  
* `lsblk` : View free disk space on a hard disk.  
* `-h` : show output in human readable format.  
* `top` : Show statistics on the processor,RAM and running processor.    

`processor information` # cat/proc/cupinfo  
`RAM information ` # free  
`RAM information in MB ` # free -m  
`information of motherboard,BIOS,processor and RAM on a system` # dmidecode  
` information of hard disk` # lsblk      
` information of hard disk without human readable form` # df   
` information of hard disk with human readable form` # df -h  
Note: /dev all hard disk location. name of hard disk is dev/sda second dev/sdb third dev/sdc and partition is dev/sda1 ,dev/sd2 etc.         
 
# File and Directory Permissions    
* permission are broken into three group   
1) user 2) group 3) other/world    
* symbol permission     
   * `r` : read permission  
   * `w` : write permission   
   * `x` : execute permission 
   * `-` : no permission   
* Octal permission    
   * `4` : read permission  
   * `2` : write permission   
   * `1` : execute permission 
   * `0` : no permission     
* For example  
U | G | O  
rwxrwxr-x = 775 .calculate using 3 character.   
rw-r--r-- = 644 .calculate using 3 character.   

* permission of files 
   * `d` : for directory  
   * `-` : regular file (script,binary,archive files etc).  
   * `b` : block device (hard disk,disk drive etc). 
   * `c` : character device (terminal,keyword,mouse,video monitor   

`see the directories and files` $ ls  
 Note : drwxrwxr-x maazil maazil |username | groupname     
# Modifying Permissions         
Note : Only root user change `user ownership`   
* `chown` : change ownership of a file and directory.  
* `chmod` : change mode of a file and directory effecting the permission.    
* `chgrp` : change ownership of a file and directory.     
* `R` : Recursively change permission   
* `u` : for user   
* `g` : for group  
* `o` : other   
* `-` : remove permission  
* `+` : Add permission  

`see the directories and files` $ ls   
`change mode of a file and directory for permission` $ chmod o-r filename   
`change mode of a file and directory for permission recursively` $ chmod  R o-r directoryname/*  
`change mode of a file and directory for octal read,write permission ` $ chmod 600 filename    
`change group ownership not change user ownership same` $ chown :newgroupname  filename    
`change group ownership not change user ownership same` $ chown .newgroupname filename    
`change group ownership not change user ownership` $ chgrp newgroupname filename       
`change user ownership and change group ownership same` #  chown newusername:newgroupname filename        
`change user ownership and change group ownership same` #  chown newusername.newgroupname directoryname/filename    
`change user ownership` #  chown newusername directoryname/filename    


 




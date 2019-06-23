# Linux Users  
* `who` : see who is logged into the system.  
* `w` : see who is logged into the system with more detail.  
* `id` : view user and group ID's of a specified user,command and by itself show ID's current user.  
* `sudo` : execute a command as another user.  
* `/etc/passwd` : primary configuration file for all user on a system.  
* `/etc/group` : primary configuration file for group  on a system.    

`who is logged into the system` $ who  
`who is logged into the system with more detail` $ w  
`information of logged into the system` $ id  
userid |primary group id |second group id  |   
`information of user logged into the system` $ id user  
unique userid | unique primary group id |second group id ,10(wheel)|    
`switch the account to root` $ su -  
`content of sudo file` # less /etc/sudoers     
Note : user account information  /etc/passwd.  
`user account information` $ /etc/passwd  
user name | The passed is encrypted x |Uerid of account |primary group id |::home Directory |default login shell   
`group account information` $ /etc/group  
group name | The passed is encrypted x | group id | list of user in group  
* There are three types of user  in system.  
root user | regular user | system user |   
regular user login shell,Home directory  
system user no login shell,No home directory 

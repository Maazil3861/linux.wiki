# Adding Users 
* `groupadd` : add a new group to the system.  
* `useradd` : add a new user to the system.    
* `passwd` : set a password for a user.  
* `/etc/default/useradd` : defines some default behavior for the useradd command.  
* `/etc/skel` : contents within this directory are copied into home directory of newly created users.  
* `/etc/shadow` : primary configuration file for all encrypted password for users on a system.  

`create group same ` # groupadd groupname    
`create group same ` $ sudo groupadd groupname   
`check group ID and more information` $ cat/etc/group   
`create user ` # useradd -G groupID -m -c "usr full name" username     
Note : -G is second group |-m is for create home directory for new user.| user name is use for login.    
`verify the userID` $ id eva     
` group information  ` $ cat /etc/default/useradd    
`new user file allocate automatically` $ ls -a /etc/skel   
`change user password` $ sudo password username    
`user account password save encrypted location`$ cat /etc/shadow   
username | password encrypted | password last change | number of days change password | max days to change password | password warning period   
`check user login` $ last  
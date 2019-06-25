# Symbolic Links   
* `ln` : create a link to files or directory.  
* `ln -s` : create a symbolic link.  
* `unlink` : remove a link from a file or directory.    
* `l` : in permission show for start character is called link file.  
Note : its is use to quick access the file. if original file in under more directory.  
Note : If any change in original file then it's change in link of this file.     
Note : If any change in link  file then it's change in original of this file.   
Note : if move the original file into another directory then color of link file change.means if open this file its's empty.   
Note : if move the original file into their original directory then color of link file change and link file is restore.  


`create symbolic link to files or directory ` $ ln -s directory/filename filename.lnk  
`file name with there direction` $ ls    
`remove a link from a file or directory` $ unlink link_file_name    
# Special Files and Folders, and the Sticky Bit     
Note : The creator can change,delete and modify any thing of this file.      
* `/var/tmp` :` contains files that do not get deleted on reboot.  
* `/tmp`: contains temporary that do get deleted on reboot.    
* `sticky bit` : a permission that only allows users that create their own files and folder can delete theirs and not another user.    
* `t` :  Sticky Bit for first letter in permission.   
* Apply the sticky bit to a folder.  
  * chmod 0+t /path/to/directory.  
  * chmod 1777  /path/to/directory.    
* There are two directory which contains files temporary files and application.  
Note : Any one can write and delete another user file in./tep   
`temporary files and application` $ ls /var/tmp    
`temporary files and application` $ ls /tmp  
`show permission of files and directory` $ ls -ld  /tmp    
`create Sticky Bit for directory` # chmod 0+t /path/to/directory     
`remove Sticky Bit for directory` # chmod 0-t /path/to/directory   
`create Sticky Bit for directory for octal method` # chmod 1777 /path/to/directory   
`remove Sticky Bit for directory for octal method same` # chmod 0777 /path/to/directory    
`remove Sticky Bit for directory for octal method same` # chmod 777 /path/to/directory 






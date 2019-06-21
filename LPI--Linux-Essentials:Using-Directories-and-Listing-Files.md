# The Linux File System 
*  The role of the Linux file system   
  
Where computer data is stored on a storage device within a certain manner.  
1. The data is organized and easily located.  
1. The data can be saved in a persistent manner.  
1. Data integrity is preserved.  
1. The data can be quickly retrieved for a user in a later point in time.   

* [File system Hierarchy Standards (FHS)](http://www.pathname.com/fhs/)    
* Directory Structure   
  * `inverted tree` with a single root  
  * Case sensitive  
  * paths are delimited by a / (forward slash)   
  * Any folder or file whose name is preceded by a.(dot) are hidden normal view  
  * A single .(dot) in a directory refers to the current directory  
  * A double ..(dot) refers to the parent directory of any particular directory,one directory up in the file hierarchy  

`bin` Executable program regular use on the system. 
`boot` necessary files get boot system.  
`dev` all device information.   
`etc` configuration files   
`lib`,`lib64` share code to many application . lib for 32-bit and lib64 for 64-bit  
`media` cd drive,USB drive  
`mnt` access other HD connect to the system  
`apt` optional location application stored which are non-located  
`proc` provide information of Linux system  
`root` Its home directory of user  
`sbin` Administration tool and program located. The root user access this location  
`srv` serve application example web server  
`sys` information hardware on the system  
`temp` application is use to store temporary data     
`usr` contain own set directory that close the root directory,find more application and system documentation  
`var` log files,printer files etc 
 # Absolute and Relative Paths    
`cd .` show the current directory  
`cd ..` go to one directory up   
`cd -` return to last directory. which access previously    
`cd ~` change to home directory   
* Absolute path start form root directory (/) 
* Relative Path not start form root directory (/)   
`Recursively show directory and files` $ ls -R documents/   
`go to three directory up` $ cd ../../..   
 








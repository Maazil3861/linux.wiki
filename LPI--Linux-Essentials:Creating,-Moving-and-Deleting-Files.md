# Files and Directories  
* `mkdir` : make a new directory.    
* `mkdir` with `-p` :  make a parent directory along with a sub-directory.     
* `rmdir` : Remove an empty directory.     
* `thouch` : make a new file and update file timestamp.    
* `cp` : copy file and folder.     
* `-R` : copy file and folder recursively.   
* `-v` : verbose display what the copy command is doing.  
* `mv` : move or rename a file and folder.  
* `rm` : remove a file and folder.   
* `-r` : recursively remove a folder and its contents.  

`create new one directory` $ mkdir directoryname    
`create new multiple directory` $ mkdir directoryname1 directoryname2 directorynameN    
`create new multiple sub-directory` $ mkdir -p directoryname1/directoryname2/directorynameN    
`show recursively directory` $ ls -R directoryname  
`remove empty directory` $ rmdir directoryname  
`remove  file and folder(directory) ` $ rm directoryname   
`remove  file and folder(directory) recursively ` $ rm -r directoryname 
`create new one file` $ touch filename.extension     
Note: if file is already created then change file timestamp otherwise create a new file.   
`copy file and folder(directory)` $ cp filename destinationname    
`copy file and folder(directory) recursively ` $ cp -R filename destinationname  
`move file and folder(directory)` $ mv filename destinationname    
`rename file and folder(directory) name` $ mv oldfilename newfilename  
   


  



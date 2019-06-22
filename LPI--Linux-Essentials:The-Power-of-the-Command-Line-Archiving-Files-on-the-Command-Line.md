# Archives and Compression   

Note : The order is mater use in tar file.  
 
*  `tar` : Manipulate archive files.  
* `-c` : create a new archive.  
* `-z` : pass the archive through `gzip` compression.  
* `-j` : pass the archive through `bzip` compression.  
* `-f` : file name of archive to create.  
* `-x` : extract an archive.  
* `-v` : verbose output. what command doing.   
* `-t` :  check inside file and folder of tar file  
* `zip` : create new compressed file.  
* `-r` : recursively create a compressed file of directory and its contents.  
* `unzip` : extract a `zip` archive.  
* `gzip` : create a `gzip` archive.  
* `gunzip` : extract a `gzip` archive.   
* `bzip2` : create a `bzip2` archive.       
* `bzip2` : extract  a `bzip2` archive.   
`tar` : stands for tape archive.  
`create tar archive file` $ tar -cf filename.tar originalfilename  
`check inside file and folder of tar file without extract` $ tar -tf  tarfilename.tar  
`copy tar file to other directory` $ cp tarfilename.tar  directoryname  
`extract tar file ` $ tar -xf tarfilename.tar ` The extract file has same name of extract file name `.  
`remove all files and directory ` $ rm -r *   
`compression gzip file same ` $ tar -czf  originafilename.tgz    
`compression gzip file same ` $ tar -czf  compressionfilename.tar.gz originafilename   
`compression bzip2 file ` $ tar -cjf compressionfilename.tar.bz2 originafilename   
`extract gzip file ` $ tar -xzf  compressionfilename.tar.gz   
`extract bzip2 file ` $ tar -xvjf  compressionfilename.tar.bz2    
`create zip file recursively ` $ zip -r compressionfilename.zip originafilename   
`extract zip file  recursively ` $ unzip -r compressionfilename.zip    
`create gzip file` $ gzip compressionfilename.epub `what is epub`  
`extract gzip file` $ gunzip compressionfilename.gz     
`create bzip2 file` $ bzip2 compressionfilename.pdf `what is pdf`   
`extract bzip2 file` $ bunzip2 compressionfilename.bz2  






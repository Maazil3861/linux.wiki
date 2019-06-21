# Man  
* `man` manual page command invoked by entering man `command`  
* `whatis` Command that list summaries and related man pages based on search term invoked by entering wahtis `command` and same result man -f `command`  
* `apropos` command that search man page for appearances for the keyword provided invoked by entering apropos `keyword`and same result  man -k `keyword`  
* press `q` to exit page.
* search word `\word` enter.  
* `[n]` to jump to hightlighted text   
* search word `?word` enter.   

* Manual section    

section number | Description                             
---------------|-----------------------------------------
1              |Executable programs and shell command 
2              |system calls provided by the kernel        
3              |Library calls provider by the program libraries    
4              |Device file ( Usually stored in/dev)             
5              |File formats                                     
6              |Games                                              
7              |Miscellaneous ( Macro packages,Conventions and so on)    
8              |system administration commands (programs run mostly or exclusively by root)    
9              |Kernel routines                                                               

`use man command ` $ man command     
` Go to any man page directly using page number ` $ man 5 man    
# Info  
* `info` information utility command invoked by entering info `command`  
* It is use for hyperlink  
* Free software foundation release first info mage and then release man page  
* Navigating and using the info utility   
     
symbol         | Description                             
---------------|-----------------------------------------
?              |Display help information 
N              |Move to the next node in a linked series or level        
P              |Move back in a series or level   
U              |Move up one level in the node hierarchy            
Arrow keys     |Move the cursor around the screen to select links                                    
Page Up,Down   |Scroll up and scroll down within single node                                          
Enter          |move to a new node once you have selected it     
L              |Displays the last info page you red 
T              |Displays the top page for a topic             
Q              |Exits form the info page system                                                              
 
# More Local Documentation  
* Documentation on Linux outside of man,info page on those directories.  
/usr/doc/packagenaem  
/usr/share/doc/packagename  
/usr/shar/doc/packages/packagename   
`Go to any one directory` cd /usr/share/doc    
`check what is in the documentation` which packagename  
`open the documentation contents` cat which packagename/README  
`#=` comments lines of text ignored by scripts   


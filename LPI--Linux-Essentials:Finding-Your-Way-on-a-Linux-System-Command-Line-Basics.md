# Command Line Syntax - ls     
* ls : list the contents of a directory and their attributes.      
`It show home directory`$  ls   
`hide and unhide  directories and files show `$ ls -a    
`Long listing, showing file and directory ownership,permissions ans sizes`$ ls -l   
Type and permission ( file mode) | owner name of file | group owner | Size in byte | month date year last modify | file name  
`large file at top same`$ ls -Sl  " why S is capital "   
`large file at top same`$ ls -l is   
`large file at bottom`$ ls -lrS " why S is capital "    
`Working ls Directly form directories`$ ls -l directoryname or ls directoryname  
`list directories recursively` ls -R .config  
`displaying last time modify files and directories at top`$ ls -t    
# Command Line Syntax - $PATH and Case Sensitivity   
* `env` list all the environment variables set for current shell environment.  
* The `PATH` environment variable contains all list of all the directories that bash will lock in for application or script to run.  
`show current ls directory`$  which ls   
`show current directory contains `$ /directoryname/ls   
`environment variables`$ env    
`path environment variables` $ echo $PATH   
Note: /home/user not in PATH .Because the script is run in home directory we require to change the command .use   .filename.extensionoffile example .hello.sh or right full directory name with file name example /home/user/hello.sh       
. = Current directory    
.. = One directory up    
`Run script without directory name`$  filename.extensionoffile example hello.sh
# Command Line Syntax - Basic Commands  
`display your currently logged in user` $ whoami    
`display your currently logged in user` $ echo $LOGNAME  
`Substitute user change to another user on the system` $ su username   
`exit the user account` & exit  
`switch root account` su -    
Note : shutdown,reboot command by administration  
`rebooting system without administration` $ init 6   
`shutdown system without administration` $ init 0  
`shutdown system without administration` $ halt   
`shutdown system without administration` $ poweroff  
`shutdown system by using shutdown and switch` shutdown --help  
`display top running process on system` $ top     
# Command Line Syntax - uname  
`Display kernel name same` $ uname  
`Display kernel name same` $ uname -s  
`Display kernel number` $ uname -r   
`Display kernel build version ` $ uname -v  
`Display machine type ` $ uname -m   
`Display machine type( processor information ` $ uname -p    
`Display operating system name` $ uname -o  
`Display all information above the syntax` $ uname -a  
 # Command Line Syntax - cd and pwd   
* `Pwd` print working directory the current directory that you are in.  
* `cd` change directory to path specified i.e cd/path/to/folder .if entered by itself with on path, you will change back to the home directory of the user you are currently logged in with.  
`current directory show same` $ pwd  
`current directory show same` $ echo $PWD  
`change directory same ` $  cd.direcoryname   
`change directory same ` $  cd direcoryname  
 `change directory same ` $  cd/path/to/directory  
`Go to home directory`$  cd        
`back to previous diretory` $ cd -          
`back to previous diretory` $ cd ~      
Note [user@username ~] $ here ~ is show home directory.  
# Command Line Syntax - Command History and Command Completion   
* `.bash history file` Hidden file within the home directory that contains a log of commands entered at the bash prompt.  
* `TAB` key is your friend when  it comes to command completion and having long file and directory name autocomplete at the bash prompt for you     
`show contents of file` cat filename       
`environment variable keep how many lines of history` $ echo $HISTFILESIZE  
`environment variable that modifies bash history behavior` $ echo $HISTCONTROL   
`show history of command with their index number` $ history  
`Run history command` $ ! number of command in history   
# Shell Configuration Files  
  

The Bash configuration file Order - login shell  
1) during a login shell,these configuration script files are called in this order   
     * /etc/profile : system wide environment and startup program used a login shell 
    * THen the order branches out ,the first file that is found is used ,all of the others are ignored even if they exist.  

       * ~/.bash_profile : system wide environment and startup program used a login shell 
       * ~/.bash_login   
       * ~/.profile
       * Next bashrc is called followed /etc/bashrc
       * /etc/bash  : system wide function and  aliases              
etc/profile.d : location of extra environment startup
.bash profile: used to set user specific shell environment preferences.   
.bash logout  : Run when the user logs out of a login shell, not terminal does not exist  on every system.  
.bashrc : non-login file that stores user specific function and aliases.   
# Shell Variables
`check the PWD environment variable `$ echo $PWD  
`check the OLDPWD environment variable` $ echo $OLDPWD  
Note : system change the value of environment variable based on how we done.  
`List out all environment variables in alphabetic order` $ set      
`create own environment variable` variablename="contents of variable"    
`show the value of specific environment variable` $ echo $environmentvariablename  
`Open new bash` $ bash  
`show the value of specific environment variable after open new bash` $ echo $environmentvariablename   
Note : That time new environment variable  value is not show  .Because I am create local environment variable.  
`export variable and its value to other shell` $ export environmentvariablename       
Note : Then open new shell . That time old environment variable value is not change.    
`show the value of specific environment variable after open new bash` $ echo $environmentvariablename  
Note : If the environment variable directory is not show in `PATH` command then add environment variable in directory.Then go add directory and run the command using $PATH. if $ signed not use then old value is change.    
`Add the environment variable path` $ PATH=$PATH:/directory  
# Globbing   
* `*` Matches zero or more characters.  
* `?` Matches any single character.  
* `[abc]` Match any one of the characters in the list, case sensative.  
* `[^abc]` Match any one of the character except those in the list, case sensative.
* `[0-9]` Matches a range of number.  
* `[Aa]` Search file but don't know file character is small and big   
* `[A]` search start file name with character `A`      
`All text files of current directory` $ ls *.text  
`beginning file name of all files` $ ls test*   
`search number of character of files` $ ls ?????.text ( It search five character text file)  
`Search file but don't known file number` $  ls test??.text  
`Search file but don't know file character is small and big` ls [Aa]*.csv  
`Ignore file which start these characters and whatever after the character in directory ` ls [^Aa]*    
For example : $ ls[Ww]eather[Rr]eport199[0-9]?2017*   
`check inside of directory` ls directoryname/*/    
# Quoting
* "" double quotes contains strings and any variable or commands within them get evaluated or acted on.  
* '' Single quotes anything within these gets treated literally, disables any special character functionally.  
* \ Backslash, escape character disables any special character functionally that immediately follows it.  
* Quotes around spaces or an  escape character preceding a space will be treated literally.    
`value is given to echo variable `$ echo "The currently logged on user is $LOGNAME"         
`NO-hide $ in string using single quote and assign value to variable` $ echo 'The currently logged on user is $LOGNAME'         
`Hide the $ in string and assign the value to variable` $ echo "Hay ,Can I borrow $3.5  It not show $3  
`NO-Hide the $ in string and assign the value to variable` $ echo "Hay ,Can I borrow \$3.5  It show $3.5        
`Use for file and directory full name with white space cover same ` $ ls maaz\shaikh   
`Use for file and directory full name with white space cover same ` $ ls 'maaz shaikh'     
`Use for file and directory full name with white space cover same ` $ ls "maaz shaikh"       
`extend the command line using \ backslash` $ ls \ `new line add the command`      
# Formatting Commands  
for example [user@maazil ~] 
user login | @ separate hostname to username|After @ hostname computer name itself | After hostname ~ show home directory  
$ = regular user and # = root user  
$ ls -l documents/   
ls is command | -l is parameter | documents is optional   
Command : what to do? | options : how to do it? | arguments : What to do it on?  

# Locate, Find, and Whereis    
* `locate` search a local database of files and folders looking for item that match the search criteria.  
* `find` search the file system for files that match the search criteria. find/path/to/folder filename  
* when using the find command to search for part of a file name use globbing within single quotes. find/path/to/folder 'filename'  
* `whereis` locates binary source and manual page for a command.     

`search with their name` $ locate passwd  
`search with their name`  $ find /home/user/.config -name '*.text'  
`search command,source file and manual page` $ whereis cd   
Note find bit slow to locate.But is provide accurate result.locate search or directory which is update daily basis.find   search itself. find command if the directory is not written then it search on current directory










# nano 
Note : nano with file name . if exist then open a file and if file is not create then save the file.  
Note : The bottom is show the help. its combination of `^=Ctrl key`    
Ctrl+0 = save file.  
Ctrl+g = help view. 
Ctrl+w = search word. 
Alt+6 = copy a line of text. 
Ctrl+u =  past a line of text. 
Ctrl+t  = spell check.   
Ctrl+\ = search and replace text.  
Ctrl+x =  save and exit.  
`open nano text editor` $ nano   
# vi/vim   
Note: `vi` one of the original text editors of UNIX like operating system. installed by default on most distributions.  
Note: `vim` successor of the `vi` text editor. Offers the same functionality plus extra features.  
open command,`i` insert mode, `v` visual mode,`esc` return command mode.   
key for moving h,k,l,j. `h`= move left, `k` = move up, `l` = move right , `j` = move down.  
* `i` : insert text under cursor.  
* `A` : append text at end of file.  
* `u` : undo last change in file.  
* `dw`: delete word under cursor.  
* `dd` : delete whole line under cursor.   
* `:w` : writes the file out to disk.    
* `:wq` : writes the file to disk  then quit.  
* `:q!` : quit but do not writes the file to disk.     
*  `y` : `yank` or copy hightlighted text. then return visual mode   
* `p` : `put` or past text.  
* `:` : exit mode allow me . its save the file press `w` after`:` 
* `name of file ` `:w` then space and write name of file.    
  
shift+g = go to bottom of file.    
gg = go to top of file.   
shift+a = append text end of line.  
`open vi/vim text editor` $ vi/vim    
* if you learn extra then use `vimtutor` vim tutorial .  
# Shell Scripting Part 1 
Note : perform series of command.not fixed .ssh extension is script file  
`#!/bin/bash` : The "shebang" the first line in a bash script that tells bash what scripting language is being used.  
`#` being a comment a line that is ignored in the script but acts as documentation for someone viewing the script contents.  
* `basic if statement`   
if [something]  
then  
do this thing  
fi    
* `basic if-else statement`    
if [something]    
then    
do this thing  
else   
do this other thing instead   
fi  
  
* check permission   
-rwxr-xr-x   
rwx user | r-x group | r-x other | x means executable  |  
 
`open script file` $ vim filename.ssh     
`change the mode of file permission` $ chmod +x failename    
`create `din` directory ` $ makdir bin   
` move `din` director  in to `PATH` `  mv filename din/   
Note : if move script file in PATH then file of name using run script.  
`create if condition`$ if [ "1"== "1" ]; then echo "string" fi .The `;` is optional.   
`create if-else condition ` $ if [ "$PWD" == "$HOME" ]; then echo "string1" else "string2" fi .The `;` is optional.   
  
# Shell Scripting Part 2  
Note : create for loop in script. 
* for variable in item1 item2 item3 do command to execute on $variable done      

`creating for loop in script` for `i` in item1 item2 item3 do echo "$i" done      
`creating for loop in script` for `i` in {1..10} do echo "$i" done




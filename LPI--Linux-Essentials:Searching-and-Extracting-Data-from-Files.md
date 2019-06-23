# Viewing Text   
* `less` : view a text file with the ability to scroll through the pages of the file.   
* `head` : view the first ten line of a file.    
* `-n<number>` : view the first number lines of a file specified.  
* `tail` : view the last ten lines of a file.  
* `-n<number>` : view the last number lines of a file specified.  
* `-f` : follow the text file as new data is written to it in real time.   
   
Note : `less` command is view only one page in memory. There for it not waste memory.      
Note: Ctrl+C is cancel the command in linux.         
`view file using less` $ less filename  
`view file using head` $ head filename     
`view file first 20 line using head` $ head -n 20 filename       
`view file using tail` $ tail filename  
`view file first 20 line using tail` $ tail -n 20 filename     
`follow file real time` # tail -f /directory/directory/filenmane for example # tail -f /var/log/secure   
# Analyzing Text       
Note : stdout is bucket is catch the output.  
Note : copy one file output to other file using head,tail,sort etc.  
Note : how to give bucket of output for command i don't know .    

* `cut` : Remove text from file and print specified field to screen.  
* `-d` : specified delimiter (white space) to user.  
* `-f` : specified which filed print.  
* `sort` : sort content of file alphabetically based on first character in file.  
* `-n` : sorts contents of file numerically.  
* `wc`: word count,prints number of lines word and character in file.  
* `l` : print number of lines in file.  
* `-w` : print number of word in file.   
* `>` : redirects standard output to new location.if output goes to file replaces contents of file with output from stdout.  
* `>>` : redirects standard output to new location.appends stdout to file.   
     
`display one file output to other file ` $ head -n 10 outputfilename > ouputshiftfilename  
`copy one file output to other file no change original file content` $ head -n 10 outputfilename >> ouputshiftfilename  
`copy one file output to other file change original file content` $ head -n 10 outputfilename > ouputshiftfilename    
`remove file 6 delimiter in file form left side for every line ` $ cut -d" " -f 6- filename    
`sort content of file its depend first word of every word` $ sort filename  
`number of word in file` $ wc -lw filename   
`bucket of output for command step 1` $ echo >> filename  `and then` 
`bucket of output for command step 2` $ echo "string" >> filename    
# Pipes and Regular Expressions    
* `grep` : show the line in a file that match a given pattern.  
* `-i` : perform a case sensitive search.  
* `-v` : return lines that do not contain that pattern.  
* `-r` : perform recursive search.  
* `l` : pipe character used to send output of one command as input to another command.For example command1 | command2  
* Regular Expressions : ^ , $ = search beginning of line,search end of line .(dot) = stands for single character.  
* `[abc]` : search specified characters.  
* `[^abc]` : search for other except for those character.  
* `*` : match zero or more of the preceding character or expression.  
  
Note : pattern means words,number and any symbol.      
     
`search the word in file` $ grep pattern filename  
`search case sensitive  word in file` $ grep -i pattern filename   
`give output to command` $ grep -i pattern filename | less  
`search the word in file using output of another command `$ grep -i pattern filename | wc -l     
`search word for beginning of file` $ grep -i '^pattern` filename 
`search word for end of file` $ grep -i 'pattern$` filename  
`search specified character for file` $ grep  '^[abc]` filename   
`Not display specified character for file` $ grep  '^[^abc]` filename `?`  
`search the single character in second letter` $ grep '^.[h]' filename  
`search at lest www in file ` $ grep 'www*' filename   
`search specific www in file ` $ grep '\bwww\b*' filename   


 

 


 
  
**Goal of this tutorial section: Intro to basic file system commands and relative/absolute file path ---> skipping(currently but may change) memory usage,in-built directories, mounting**

# Cases --> if(CommandLine.value.substr(0,...) == "mkdir")
* add to file structure
* convert name properly(make all spaces \" " ) 
else if(...)

# Global Variables to store:
* Hashtable(http://pietschsoft.com/post/2015/09/05/JavaScript-Basics-How-to-create-a-Dictionary-with-KeyValue-pairs): var ht = {"hi":[2,3,4]};
ht["hi"].push(5);

* Current_Working_Directory(for pwd and hashtable structure)
* hashtable --> hashtable["name of directory"] =  {[DIRECTORIES]     [1234(everyone else is a string)]<--Line separates file from directories   [FILES]}--->vector
* hashtable that holds strings that represent files and executables

# Commands [https://www.tutorialspoint.com/unix/unix-file-system.htm]
*cd "into_a_directory" --> check if it possible by going into hashtable[Current_Working_Directory] --> if "into_a_directory" there go into it --> Current_Working_Directory =  "into_a_directory"

*mkdir --> add directory to hashtable[Current_Working_Directory] 

* rm (file) ---> check if it possible by going into hashtable[Current_Working_Directory]--->  if (file) there go into it -->delete file_hashtable[(file)] and delete file from directory hashtable as well
1. [delete keyword https://stackoverflow.com/questions/346021/how-do-i-remove-objects-from-a-javascript-associative-array]
2. [Check length/size: Object.keys(file_hashtable).length {https://stackoverflow.com/questions/10563251/length-of-a-javascript-associative-array}]


*rmdir(dir) --> same thing as rm but a directory instead --> delete hashtable[(dir)]
*mv(not handling multi file transfer)[used Computerhope.com] --> both files or directories then rename :
1. For file rename--> delete old element in directory hash table and add new one --> in file hashtable copy contents of old to new.
2. For directory rename--> delete old element in directory hash table and add new one --> in directory hash table copy contents of old to new.
3. For file move into new directory --> copy old file --> go to new directory and add it there --> delete old file from old directory
*cp --> copy old file --> go to new directory and add it there
*touch --> create file in file and directory hashtable[in current_directory]
### Info commands
**ls,cat,head,tail,pwd, whereis,which,more,file,less.(Don't forget that piping is a thing and make all output "pipeable" and redirectable**
*ls[no flags currently :( ] --> print contents of current directory

***
Parsing and command resolution(O_O)
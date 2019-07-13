**Goal of this tutorial section: Intro to _**basic**_ file system commands and relative/absolute file path ---> skipping(currently but may change) memory usage, mounting**

# BIG CHANGE(6/22/2019):
* Now focus is on providing full file-system experience and piping and redirection (VIM,BASH,GIT,and Valgrind lessons have been postponed). So neccessary command functionality below is full priority :)

# Cases --> if(CommandLine.value.substr(0,...) == "mkdir")
* add to file structure
* convert name properly(make all spaces \" " ) 
else if(...)

# Global Variables to store:
* Hashtable(https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)
* Current_Working_Directory(for pwd and hashtable structure)
* hashtable --> hashtable["name of directory"] =  {[DIRECTORIES]     ["|"]<--Line separates file from directories   [FILES]}--->vector
* hashtable that holds strings that represent files and executables

# Commands [https://www.tutorialspoint.com/unix/unix-file-system.htm]
* cd "into_a_directory" --> check if it possible by going into hashtable[Current_Working_Directory] --> if "into_a_directory" there go into it --> Current_Working_Directory =  "into_a_directory"

* mkdir --> add directory to hashtable[Current_Working_Directory] 
* rm (file) ---> check if it possible by going into hashtable[Current_Working_Directory]--->  if (file) there go into it -->delete file_hashtable[(file)] and delete file from directory hashtable as well
1. [delete keyword https://stackoverflow.com/questions/346021/how-do-i-remove-objects-from-a-javascript-associative-array]
2. [Check length/size: Object.keys(file_hashtable).length {https://stackoverflow.com/questions/10563251/length-of-a-javascript-associative-array}]

* rmdir(dir) --> same thing as rm but a directory instead --> delete hashtable[(dir)]
* mv(not handling multi file transfer)[used Computerhope.com] --> both files or directories then rename :
1. For file rename--> delete old element in directory hash table and add new one --> in file hashtable copy contents of old to new.
2. For directory rename--> delete old element in directory hash table and add new one --> in directory hash table copy contents of old to new.
3. For file move into new directory --> copy old file --> go to new directory and add it there --> delete old file from old directory
* cp --> copy old file --> go to new directory and add it there[https://www.geeksforgeeks.org/cp-command-linux-examples/]
* touch --> create file in file and directory hashtable[in current_directory]
### Info commands ==> each output given to one of two functions: the redirection/pipe function or terminal output 
**ls,cat,head,tail,pwd,whereis,which,more,file,less.(Don't forget that piping is a thing and make all output "pipeable" and redirectable**
* ls[no flags currently :( ] --> print contents of current directory
* cat --> prints contents of file[checks if file in current directory]
* [Currently not planned/implemented]head(also tail) [https://www.geeksforgeeks.org/head-command-linux-examples/] --> print first 10 lines of file if number not specified[checks if file in current directory]
* pwd --> print current directory
* whereis,which,more,file,less --> currently not planned/implemented[might be in future tough]

***
# Piping and file/output redirection
For piping and redirection : search for the | or >/< and then --> we call use the redirection/pipe function otherwise the terminal output function. 
* terminal output function --> puts stuff on old commands table.
* redirection/pipe function --> each output command resolved-->becomes output for the piped command
***
# Parsing and command resolution
0. check for piping and redirection (set local variable here)
1. split command into an array--> separated by spaces.
2. if arr[0] is a valid command --> check if valid parameters exist (later --> internal command checks)
3. function for each command --> call it --> return "all good" or output(depending if this a command like ls or mv)
4. if piping and redirection involved call redirection/pipe function (internal calls command functions to resolve initial command that has the redirection and pipping) -->does end up calling terminal output function--> otherwise  terminal output function
5. reset local piping and redirection flag.
6. if command doesn't exist tell user --> it doesn't exist(who would of thought 😨 )

***

# Order of Implementation

1. Path Resolution ==> new path and file path [NO TAB FUNCTIONALITY BECAUSE--> Javascript doesn't support that type of behavior :/(limiting focus with tab)]
2. Commands(all + flags(less flags now..I am not very patient 👌 🔥 💯 )) ==> Make then their own functions and they return their output[Also no chmod..soz]
3. Piping and redirection
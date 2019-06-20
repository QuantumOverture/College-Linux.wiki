**Goal of this tutorial section: Intro to basic file system commands and relative/absolute file path ---> skipping(currently but may change) memory usage,in-built directories, mounting**

1) Cases --> if(CommandLine.value.substr(0,...) == "mkdir")
* add to file structure
* convert name properly(make all spaces \" " ) 
else if(...)

2) Global Variables to store:
* Hashtable(http://pietschsoft.com/post/2015/09/05/JavaScript-Basics-How-to-create-a-Dictionary-with-KeyValue-pairs): var ht = {"hi":[2,3,4]};
ht["hi"].push(5);
* Current_Working_Directory(for pwd and hashtable structure)
* hashtable --> hashtable["name of directory"] =  {[DIRECTORIES]     [1234(everyone else is a string)]<--Line separates file from directories   [FILES]}--->vector
* hashtable that holds strings that represent files and executables

3) Commands [https://www.tutorialspoint.com/unix/unix-file-system.htm]
*cd "into_a_directory" --> check if it possible by going into hashtable[Current_Working_Directory] --> if "into_a_directory" there go into it --> Current_Working_Directory =  "into_a_directory"
*mkdir --> add directory to hashtable[Current_Working_Directory] 
* Info commands ls,cat,head,tail,pwd, whereis,which,more,file,less.(Don't forget that piping is a thing and make all output "pipeable" ---> think about them later[write'em down here]
* rm
*rmdir,mv,cp,touch --> priorities


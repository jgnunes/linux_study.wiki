* The default mode of sending data to a program is through the keyboard, via **_stdin_**  
* The default mode for a program to show information to the user is through the monitor, via **_stdout_**, representado pelo número 1
* The default mode for a program to send error messages to the user is through the monitor as well, via **_stderr_**, representado pelo número 2
* There are three main commands that can handle information that is being sent to or received from a program:
    * pipe (|): sends the output from a program as an input to another 
        * `$ du -m | sort -nr` gets a list of the biggest files in current directory 
            
    * write (>): writes the output from a program to a file, erasing any existing content
        * `$ ls > lista.txt` will store a list of all files/folders from the current directory at lista.txt file
    * append (>>): appends the output from a program to the end of a file
* The **cat** command is the most common way of showing a file's content and concatenating files (from where it got its name)
    * `$ cat filename.ext` will display all content frmo filename.ext at the monitor
    * `$ cat filename.ext | head -20` will display the first 20 lines of filename.ext (useful if filename.ext is too big)
    * `$ cat filename.ext >> firstfile.ext` will append all content from filename.ext to the end of firstfile.ext
    * `$ cat file1.ext file2.ext > mergedfile.ext` will concatenate file1.ext and file2.ext into a unique mergedfile.ext
        * **Important: file1.ext and file2.ext will not be modified**
* Although the cat command could be used to create an empty file (`$ cat /dev/null > file1.ext`), the command most suited for this action is **touch**: `$ touch file1.ext file2.ext file3.ext` will create three empty files.
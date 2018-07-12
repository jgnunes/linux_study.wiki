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
    * `$ cat filename.txt` will display all content frmo filename.txt at the monitor
    * `$ cat filename.txt | head -20` will display the first 20 lines of filename.txt (useful if filename.txt is too big)
    * `$ cat filename.txt >> firstfile.txt` will append all content from filename.txt to the end of firstfile.txt
    * `$ cat file1.txt file2.txt > mergedfile.txt` will concatenate file1.txt and file2.txt into a unique mergedfile.txt
        * **Important: file1.txt and file2.txt will not be modified**
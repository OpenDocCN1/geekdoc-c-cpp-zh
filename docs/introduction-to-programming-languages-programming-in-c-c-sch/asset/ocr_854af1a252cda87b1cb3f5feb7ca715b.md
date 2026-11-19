To change into a different directory within the current directory, type

```
cd directoryName ; enter the directory
cd .. ; return to the parent directory
```

Type cd, a space, and two full stops (periods) to move one level up in the directory structure or back into the parent directory.

# Unix online manual

To read the description of a command, type

```
man commandName
```

For example, man cd. If you do not know the exact command, you may try apropos keyword and a list of possible commands relating to the keyword will be printed. A full help description of commands listed above can then be displayed using man.

Table B.1 below lists most commands that you may need. You can use the online manual to check the options available to each command and the full description of each command. The commands are alphabetically sorted.

| Unix command | Description |
| :--- | :--- |
| cat [options] file | concatenate and print on standard output |
| cd [directory] | change directory |
| chgrp [options] group file | change the group of the file |
| chmod [options] file | change file or directory access permission mode |
| chown [options] owner file | change the ownership of a file |
| cmp [options] file1 file2 | compare two files and list where differences occur (text or binary files) |
| compress [options] file | compress the file and save it as file.z |
| cp [options] file1 file2 | copy file1 into file2 |
| date [options] | report the current date and time |
| diff [options] file1 file2 | compare the two files and display the differences (text files only) |
| df [options] [resource] | report the summary of disk blocks free and in use |
| du [options] [directory or file] | report amount of disk space in use |
| echo [text string] | echo the text string to stdout |
| ed or ex [options] file | Unix line-oriented text editor |
| emacs [options] file | full-screen editor |
| file [options] file | report the file type |
| find directory [options] [actions] | find files matching a type or pattern |
| finger [options] username@hostname | report information about users on local and remote machines |
| ftp [options] hostname | file transfer using file transfer protocol |
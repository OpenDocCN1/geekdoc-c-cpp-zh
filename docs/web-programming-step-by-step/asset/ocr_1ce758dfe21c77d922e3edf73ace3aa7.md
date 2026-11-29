# 5.4.5 File I/O

As stated at the beginning of this chapter, one of the most useful reasons for server-side web programming is that it allows you to access resources on the server. One of the most useful resources that can reside on a server is its files. In this section we’ll discuss how to open, read and write files. PHP has many functions for accessing the server’s file system, listed in Table 5.23.

| Function | Description |
| :--- | :--- |
| chmod(f, mode), chgrp(f, group), chown(f, owner) | change file's permissions, group, or owner |
| copy(src, dst) | copy a file to another location |
| disk_free_space(dir) | number of bytes available on given file system |
| file(f) file(f, flags) | returns lines of given file as an array of strings (use FILE_IGNORE_NEW_LINES to strip \n) |
| file_exists(f) | returns TRUE if the given file is found |
| file_get_contents(f) | returns the text of a given file as a string |
| file_put_contents(f, text) file_put_contents(f, text, flags) | writes text into a file, replacing prior contents (use FILE_APPEND flag to append instead) |
| glob(pattern) | returns array of file names that match the pattern |
| filemtime(f) | integer timestamp of file's last modification time |
| fileperms(f) | octal integer for file's permissions |
| filesize(f) | returns size of given file as an int |
| is_dir(f) | returns TRUE if file is found and is a directory |
| is_readable(f), is_writable(f) | returns TRUE if file can be read/written |
| mkdir(dir) mkdir(dir, perms, recursive) | create a new directory |
| rename(src, dst) | rename a file to a new name |
| rmdir(dir) | remove a directory (must be empty) |
| scandir(dir) | returns array of all file names in directory |
| unlink(f) | delete a file |

Table 5.23 File I/O functions

You can get a lot of mileage out of file_get_contents, which accepts a file path string as a parameter and returns the file’s contents as a string. (If the file doesn’t exist, an empty string is returned and a warning is issued.) To read and output the contents of example.txt, you could write:

```
print file_get_contents("example.txt");
```

(If you’re printing the file’s contents in a web page, the browser will mangle the whitespace and line breaks in the file unless you enclose it in a pre block or otherwise preserve the whitespace.)
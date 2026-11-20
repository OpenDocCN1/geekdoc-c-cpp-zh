and set the file pointer to the beginning of the file. If the file already exists then it resets its size to 0. When an error occurs in the creation or the updating of a file then it returns -1. Following is the general declaration of this function:

```
int creat(const char *file_path, int mode);
```

This function takes two arguments *file_path that specifies the path of the file we want to create and the second argument mode that takes the constant values of the “SYS\STAT.H” header file. The program # 19 demonstrates this function in details.

# creatnew

This function is used to create a file on the disk in binary mode. When the file is already exist on the disk then it returns an error message because this function cannot overwrite the existing files. When this function successfully created the file then it returns the file handle, otherwise it returns –1. Following is the general declaration of this function:

```
int creatnew(const char *file_path, int file_nature);
```

This function takes two arguments *file_path and file_nature. The first argument *file_path specifies the path of a file we want to create on the disk and the second argument file_nature specifies the nature of a file we want to create on the disk. The second argument has the following constant values: FA_RDONLY: It is used to create a read only file. FA_HIDDEN: It is used to create a hidden file. FA_SYSTEM: It is used to create a system file. These constant values are declared in the header file “DOS.H”. The program # 19 demonstrates this function in details.

Assuming this code is stored in a file named fileseek.c, then compiling it and executing it on the data.txt file from above produces the following output:

```
ahover@video> gcc -o fileseek fileseek.c
ahover@video> fileseek data.txt
Byte 0: 97 (a)
Enter #bytes (+ or -) to move, or 0 to quit: 2
Byte 2: 99 (c)
Enter #bytes (+ or -) to move, or 0 to quit: 3
Byte 5: 102 (f)
Enter #bytes (+ or -) to move, or 0 to quit: -4
Byte 1: 98 (b)
Enter #bytes (+ or -) to move, or 0 to quit: 0
ahover@video>
```

The ftell() function takes only one argument, the stream, and returns its current file pointer byte value. The fseek() function takes three arguments. The first argument is the stream, the second and third arguments indicate where to move the file pointer. The third argument is the base value, which can indicate the beginning of the file (SEEK_SET), the end of the file (SEEK_END), or the current file pointer position (SEEK_CUR). The second argument gives an offset from the base value. These options provide some flexibility in manipulating the file pointer.

## 5.4.2 File Attributes

If a file is only a one-dimensional array of bytes, where is all the other stuff that is associated with a file? How does a system know when a file was last modified, or if the file is an executable program, or if the file is write protected? How does a system know the size of a file (the number of bytes)? A file listing produces a great deal of information about a file. For example:

```
ahover@video> ls -l
total 40
-rwxr--r-- 1 ahover fusion 808 Jul 5 16:58 fileseek.c
-rwxr-xr-x 1 ahover fusion 14196 May 28 16:18 ls1
-rwxr--r-- 1 ahover fusion 468 May 28 20:21 ls1.c
-rwxr--r-- 1 ahover fusion 803 Jul 5 16:58 statfile1.c
-rwxr----- 1 ahover fusion 758 Jul 5 16:58 statfile2.c
-rwxr----- 1 ahover fusion 7 Jul 5 16:58 testme.txt
ahover@video>
```

In this list, each row provides information about a file. The filename itself is in the rightmost column. The first column provides the permissions of the file, which indicate who is allowed to access the file, and what types of access are allowed. The letters "r", "w" and "x" stand for read, write, and execute. The first rwx applies to the owner of the file, the second rwx applies to the group of the file, and the last rwx applies to any user. A hyphen (-) indicates that particular permission is denied. Thus, the file ls1 in the list above can be read or executed by anyone, but it can be written only by the owner of the file. The file statfile2.c can be read or written only by the owner of the file and cannot be executed at all. On a Unix system, the permissions of a file can be changed using the chmod system program. For example,

```
ahover@video> chmod g+w ls1.c
ahover@video> ls -l ls1.c
-rwxrwxr-- ahover fusion 468 May 28 20:21 ls1.c
ahover@video>
```

This command added the write permission to the group of the file. A full description for the chmod program can be found in its man page.

Returning to the file listing, the second column identifies the owner of the file and the third column identifies the group of the file. For the example listing, all the files are owned by the user "ahover" and belong to the group "fusion." A group is a name for a set of users working together, who may all need access to a file. The fourth column identifies the size of the file, in bytes. Thus, the file ls1 is 14,196 bytes, and the file testme.txt is only 7 bytes. The remaining columns prior to the filename indicate the date and time that the file was last modified.

This is only about half the information that a Unix system maintains about each file. All of this information is stored in tables managed by the system. The information for a file can be accessed using the stat() function call. The following program demonstrates its usage:

```
#include <stdio.h>
#include <sys/stat.h> /* needed for stat() function */
int main(int argc, char *argv[])
{
    struct stat fileinfo; /* returned info about file */
    int i;
    if (argc != 2)
    {
        printf("Usage: statfile filename\n");
        exit(0);
    }
    i=stat(argv[1],&fileinfo);
    if (i == -1)
    {
        printf("Unable to stat %s\n",argv[1]);
        exit(0);
    }
    printf("size: %d\n",fileinfo.st_size);
    printf("permissions: %d\n",fileinfo.st_mode);
    printf("last modified: %d\n",fileinfo.st_mtime);
}
```

Notice that the program never opens the file. Instead, it calls stat() on the given filename. This is because the extra file information is not contained in the one-dimensional array of bytes that is the file; rather, it is maintained in tables managed by the system. Assuming that this code is stored in a file named statfile.c, then compiling it and executing it on the file ls1.c from above produces the following output:

```
ahover@video> gcc -o statfile statfile.c
ahover@video> statfile ls1.c
size: 468
permissions: 33188
last modified: 1212020479
ahover@video>
```

The size of the file matches the size (468 bytes) displayed from the file listing. The other two fields look strange because they are encoded. For the permissions, each possible permission requires only 1 bit to store. The individual bits can be printed out using the following code:

```
for (i=9; i>=0; i--)
    if (fileinfo.st_mode & (1 << i))
        printf("1");
    else
        printf("0");
    printf("\n");
```

Recompiling and running the program now produces the following:

```
ahover@video> gcc -o statfile statfile.c
ahover@video> statfile ls1.c
size: 468
permissions: 33188
01100100100
last modified: 1212020479
ahover@video>
```

Comparing the sequence "-rw-r--" to the bit pattern for 33188 reveals that for each permission granted, there is a value of 1 in the related bit:

```
-rw-r--r--
01100100100
```

The last modified date for a file is also encoded. Dates on a Unix system are stored as a whole number giving the number of seconds since midnight (UTC) of January 1, 1970. Thus, approximately 1.2 billion seconds after January 1, 1970, or May 28, 2008, is when the file ls1.c was last modified.

The stat() function returns other information besides that covered in this section. A full description can be found in its man page.

## 5.4.3 Directories

A directory is an organizational tool for files. It is used to group together a set of files. Technically, a directory is a list of filenames and auxiliary information for each file. But it can be conceptualized as a one-dimensional array of filenames. For example, consider the following file listing:

```
ahover@video> ls -a
./ ../ data.txt fileseek.c ls1 ls1.c
ahover@video>
```

The directory for the above file listing can be written as follows:

| Entry | Filename |
|---|---|
| 0 | ./ |
| 1 | ../ |
| 2 | data.txt |
| 3 | fileseek.c |
| 4 | ls1 |
| 5 | ls1.c |

The output shows ./ and ../ at the start of the list of filenames. These “filenames” are used to provide a tree-like hierarchical structure for directories. The filename ./ refers to the current directory, which is the directory containing the listed files. The filename ../ refers to the parent directory, which is the directory containing the filename of the current directory. The directory entries for these two filenames are used to link directories together, allowing one directory to be placed “inside” another.

The O/S manages directories in much the same manner as it manages files. It maintains tables that contain directory filename lists as well as additional data for each filename. These tables can be accessed using the opendir(), readdir(), and closedir() functions. For example, consider the following code:

```
#include <stdio.h>
#include <dirent.h>

int main(int argc, char *argv[])
{
	DIR *directory; /* the directory */
	struct dirent *entry; /* each entry */
	directory=opendir(".");
	if (directory == NULL)
	{
		printf("Unable to open directory .\n");
		exit(0);
	}
	while (1)
	{
		entry=readdir(directory);
		if (entry == NULL)
			break;
		printf("%s\n",entry->d_name);
	}
	closedir(directory);
}
```

This program opens up the current working directory “.” and reads through all its directory entries, printing out the filename for each entry. If this code is stored in a file named ls1.c, then compiling and executing it in the same directory as the example above produces the following output:

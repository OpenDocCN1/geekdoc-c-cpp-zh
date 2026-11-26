Both the initial stat() and the O_NONBLOCK are needed. Dropping the stat() and just relying on O_NONBLOCK is insufficient because

+   1. POSIX states that open() with O_NONBLOCK doesn't block for a device “that supports non-blocking opens.” This leaves open the possibility that devices can exist that don't support nonblocking opens, and open() would block despite being called with O_NONBLOCK.

+   2. Just opening some devices may cause something to happen.

+   3. Solaris has device files in the /dev/fd directory that, when opened, cause an open file descriptor to be duplicated (as if by dup()). For example, open("/dev/fd/3", O_WRONLY) is equivalent to dup(3). Performing an fstat() on the new fd reports the file type of the file that was open on the duplicated fd, not the file type of the /dev/fd/3 file. Assume that the application has a database open on fd 3 and then opens and writes to an output file. If the initial stat() is not performed and the application can be made to use /dev/fd/3 (or any device file with the same major and minor numbers) as the name of the output file, then fstat() will report that the file is a regular file, and the output will be written to the database, corrupting it.

For Windows systems, the GetFileType() function can be used to determine if the file is a disk file, as shown in Example 8.10.

# Example 8.10. Using GetFileType() in Windows

![](bbox=[0.05, 0.37, 0.2, 0.39])

```
01 HANDLE hFile = CreateFile(
02     pFullPathName, 0, 0, NULL, OPEN_EXISTING, 0, NULL
03 );
04 if (hFile == INVALID_HANDLE_VALUE) {
05     /* handle error */
06 }
07 else {
08     if (GetFileType(hFile) != FILE_TYPE_DISK) {
09         /* handle error */
10     }
11     /* operate on file */
12 }
```

# File Attributes

Files can often be identified by other attributes in addition to the file name, for example, by comparing file ownership or creation time. Information about a file that has been created and closed can be stored and then used to validate the identity of the file when it is reopened. Comparing multiple attributes of the file increases the likelihood that the reopened file is the same file that had been previously operated on.

The POSIX stat() function can be used to obtain information about a file. After the call to stat() in the following example, the st structure contains information about the file “good.txt”:

![](bbox=[0.05, 0.73, 0.2, 0.75])

```
1 struct stat st;
2 if (stat("good.txt", &st) == -1) {
3     /* handle error */
4 }
```

The fstat() function works like stat() but takes a file descriptor. You can use fstat() to collect information about a file that is already open. The lstat() function works like stat(), but if the file is a symbolic link, lstat() reports on the link and stat() reports on the linked-to file. The stat(), fstat(), and lstat() functions all return 0 if successful or –1 if an error occurs.

The structure returned by stat() includes at least the following members:
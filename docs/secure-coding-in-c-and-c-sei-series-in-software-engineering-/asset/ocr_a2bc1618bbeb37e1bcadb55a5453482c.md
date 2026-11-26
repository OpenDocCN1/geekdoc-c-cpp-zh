![](bbox=[0.25, 0.0, 0.8, 0.25])

# Figure 8.8. Restricting file permissions using umask

A process inherits the value of its umask from its parent process when the process is created. Normally, when a user logs in, the shell sets a default umask of

+   - 022 (disable group- and world-writable bits), or
+   - 02 (disable world-writable bits)

Users may change the umask. Of course, the umask value as set by the user should never be trusted to be appropriate.

The C Standard fopen() function does not allow specification of the permissions to use for the new file, and, as already mentioned, neither the C Standard nor the POSIX Standard defines the default permissions on the file. Most implementations default to 0666.

The only way to modify this behavior is either to set the umask before calling fopen() or to call fchmod() after the file is created. Using fchmod() to change the permissions of a file after it is created is not a good idea because it introduces a race condition. For example, an attacker can access the file after it has been created but before the permissions are modified. The proper solution is to modify the umask before creating the file:

Click here to view code image

```
1 mode_t old_mask = umask(~S_IRUSR);
2 FILE *fout = fopen("fred", "w");
3 /* ... */
4 fclose(fout);
```

Neither the C Standard nor the POSIX Standard specifies the interaction between these two functions. Consequently, this behavior is implementation defined, and you will need to verify this behavior on your implementation.

Annex K of the C Standard, “Bounds-checking interfaces,” also defines the fopen_s() function. The standard requires that, when creating files for writing, fopen_s() use a file permission that prevents other users from accessing the file, to the extent that the operating system supports it. The umask can be used to create a file with the system default file access permissions. These are the same permissions that the file would have had it been created by fopen().

For example, if the file fred does not exist, the following statement:

```
if (err = fopen_s(&fd, "fred", "w") != 0)
```

creates the file fred, which is accessible only by the current user.

The POSIX open() function provides an optional third argument that specifies the permissions to use when creating a file.

For example, if the file fred does not yet exist, the following statement:

```
fd = open("fred", O_RDWR|O_CREAT|O_EXCL, S_IRUSR);
```

creates the file fred for writing with user read permission. The open() function returns a file descriptor for the named file that is the lowest file descriptor not currently open for that process.

Other functions, such as the POSIX mkstemp() function, can also create new files. Prior to POSIX 2008, mkstemp() required calling umask() to restrict creation permissions. As of POSIX 2008, the mkstemp() function creates the file as if by the following call to open():

```
1 open(
2     filename,
3     O_RDWR|O_CREAT|O_EXCL,
```
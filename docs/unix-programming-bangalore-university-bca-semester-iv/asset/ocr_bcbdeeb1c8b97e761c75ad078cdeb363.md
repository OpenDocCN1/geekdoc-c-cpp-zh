```
[amrood]$cd /usr/local/bin
[amrood]$
```

Changes to the directory /usr/local/bin. From this directory you can cd to the directory /usr/home/amrood using the following relative path:

```
[amrood]$cd ../home/amrood
[amrood]$
```

# Renaming Directories

The mv (move) command can also be used to rename a directory. The syntax is as follows:

```
[amrood]$mv olddir newdir
[amrood]$
```

You can rename a directory mydir to yourdir as follows:

```
[amrood]$mv mydir yourdir
[amrood]$
```

# The directories . (dot) and .. (dot dot)

The filename . (dot) represents the current working directory and the filename .. (dot dot) represent the directory one level above the current working directory, often referred to as the parent directory.

If we enter the command to show a listing of the current working directories files and use the -a option to list all the files and the -l option provides the long listing, this is the result.

```
[amrood]$ls -la
drwxrwxr-x 4 teacher class 2048 Jul 16 17.56 .
drwxr-xr-x 60 root 1536 Jul 13 14:18 ..
------- 1 teacher class 4210 May 1 08:27 .profile
-rwxr-xr-x 1 teacher class 1948 May 12 13:42 memo
[amrood]$
```

# PATHNAMES

In UNIX, the filename used by the operating system to uniquely identify the file has all the directory names start from the root directory as part of the filename. This allows you to use the same filename for different files present under a different
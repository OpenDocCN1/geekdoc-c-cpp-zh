```
$ ls -l             see what files we have
total 96
-rwxr-xr-x 1 steveboc staff 19956 Jul 24 14:33 copy
-rw-r--r-- 1 steveboc staff 1484 Jul 24 14:32 copy.m
-rw-r----- 1 steveboc staff 1403 Jul 24 13:00 file1.m
drwxr-xr-x 2 steveboc staff 68 Jul 24 14:40 newdir
-rw-r--r-- 1 steveboc staff 1567 Jul 24 14:12 path1.m
-rw-r--r-- 1 steveboc staff 84 Jul 24 13:22 testfile
$ copy              try with no args
Usage: copy src dest
$ copy foo copy2
Can't read foo
$ copy copy.m backup.m
Copy of copy.m to backup.m succeeded!
$ diff copy.m backup.m  compare the files
$ copy copy.m newdir   try copy into directory
Copy of copy.m to newdir/copy.m succeeeded!
$ ls -l newdir
total 8
-rw-r--r-- 1 steveboc staff 1484 Jul 24 14:44 copy.m
$
```
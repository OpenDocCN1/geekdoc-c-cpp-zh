# Chapter 16: Working with Files

```
if ([fm copyPath: source toPath: dest handler: nil] == NO) {
    NSLog (@"Copy failed!");
    return 3;
}

NSLog (@"copy of %@ to %@ succeeded!", source, dest);

[pool drain];

return 0;
}
```

# Program 16.6 Output

```
$ ls -l    see what files we have
total 96
-rw-r--r--  1 stevekoc  staff   19956 Jul 24 14:33 copy
-rw-r--r--  1 stevekoc  staff   1484 Jul 24 14:32 copy.m
-rw-r--r--  1 stevekoc  staff    68 Jul 24 13:00 file.in
drwxr-xr-x  2 stevekoc  staff    68 Jul 24 14:12 newdir
-rw-r--r--  1 stevekoc  staff   1567 Jul 24 14:12 pathin.m
-rw-r--r--  1 stevekoc  staff    84 Jul 24 13:22 testfile
$ cp    try with no args
Usage: copy source_file dest_file
$ cp foo copy2?
Can't read file foo?
$ copy copy.m backup.m
Copy of copy.m to backup.m succeeded!
$ diff copy.m backup.m    compare the files
$ copy copy.m newdir    try copy into directory
Copy of copy.m to newdir/copy.m succeeded!
$ ls newdir
total 8
-rw-r--r--  1 stevekoc  staff  1484 Jul 24 14:44 copy.m
$
```

NSProcessInfo’s arguments method returns an array of string objects. The first element of the array is the name of the process, and the remaining elements contain the arguments typed on the command line.

You first check to ensure that two arguments were typed on the command line. This is done by testing the size of the array args that is returned from the arguments method. If this test succeeds, the program then extracts the source and destination filenames from the args array, assigning their values to source and dest, respectively.

The program next checks to ensure that the source file can be read, issuing an error message and exiting if it can’t.

```
[fm fileExistsAtPath: dest isDirectory: &isDir];
```
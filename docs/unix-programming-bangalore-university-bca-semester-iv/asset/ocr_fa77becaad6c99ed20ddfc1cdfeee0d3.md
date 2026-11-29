# STORAGE AND COMPRESSION FACILITIES

# COMPRESS COMMAND

Compress command compresses a file and returns the original file with .z extension, to uncompress this filename.Z file use uncompress filename command.

```
Syntax: compress [options] files
```

+   Common Options:
+   - -bn limit the number of bits in coding to n.
+   - -c write to standard output (do not change files).
+   - -f compress conditionally, do not prompt before overwriting files.
+   - -v Print the resulting percentage of reduction for files.

# UNCOMPRESS COMMAND.

Uncompress file uncompresses a file and return it to its original form.

```
Syntax: uncompress filename.Z
```

This uncompresses the compressed file to its original name.

+   Common Options:
+   - -c write to standard output without changing files

# CPIO COMMAND.

cpio command is useful to backup the file systems. It copy file archives in from or out to tape or disk, or to another location on the local machine.

```
Syntax: cpio flags [options]
```

It has three flags, -i, -o, -p

+   cpio -i [options] [patterns]
+   * cpio -i copy in files who names match selected patterns.
+   * If no pattern is used all files are copied in.
+   * It is used to write to a tape.

+   cpio -o
+   * Copy out a list of files whose name are given on standard output.

+   cpio -p
+   * copy files to another directory on the same system.

return 3;
}
NSLog (@"Copy of %@ to %@ succeeded!", source, dest);
}
return 0;
}

## Program 16.6 Output

Click here to view code image

```
$ ls -1             see what files we have
total 96
-rwxr-xr-x  1 stevekoc  staff  19956 Jul 24 14:33 copy
-rw-r--r--  1 stevekoc  staff  1484  Jul 24 14:32 copy.m
-rw-r--r--r-- 1 stevekoc  staff  1403 Jul 24 14:00 file1.m
drwxr-xr-x  2 stevekoc  staff    68  Jul 24 14:40 newdir
-rw-r--r--r-- 1 stevekoc  staff  1567 Jul 24 14:12 path1.m
-rw-r--r--r-- 1 stevekoc  staff    84  Jul 24 13:22 testfile
$ copy              try with no args
Usage: copy src dest
$ copy foo foo2
Can't read foo
Can't copy foo
$ copy copy.m backup.m
Copy of copy.m to backup.m succeeded!
$ diff copy.m backup.m   compare the files
$ copy copy.m newdir     try copy into directory
Copy of copy.m to newdir/copy.m succeeded!
$ ls -l newdir
total 8
-rwxr-xr-x  1 stevekoc  staff  1484 Jul 24 14:44 copy.m
$
```

## Note

The output shown will differ on your system based on the files you have stored in your current directory when you run this program.

NSProcessInfo's arguments method returns an array of string objects. The first element of the array is the name of the process, and the remaining elements contain the arguments typed on the command line.

You first check to ensure that two arguments were typed on the command line. This is done by testing the size of the array args that is returned from the arguments method. If this test succeeds, the program then extracts the source and destination filenames from the args array, assigning their values to source and dest, respectively.

The program next checks to ensure that the source file can be read, issuing an error message and exiting if it can't.

The statement

Click here to view code image

```
[fm fileExistsAtPath: dest isDirectory: &isDir];
```

checks the file specified by dest to see whether it is a directory. As you've seen previously, the answer (YES or NO) is stored in the variable isDir.

If dest is a directory, you want to append the last path component of the source filename to the end of the directory's name. You use the path utility method stringByAppendingPathComponent: to do this. So, if the value of source is the string ch16/copy1.m and the value of dest is /Users/stevekochan/progs and the latter is a directory, you change the value of dest to /Users/stevekochan/progs/copy1.m.

The copyPath:ToPath:handler: method doesn't allow files to be overwritten. Thus, to avoid an error, the program tries to remove the destination file first by using the removeFileAtPath:handler: method. It doesn't really matter whether this method succeeds because it will fail anyway if the destination file doesn't exist.

Upon reaching the end of the program, you can assume all went well and issue a message to that effect.

## Basic File Operations: NSFileHandle

The methods provided by NSFileHandle enable you to work more closely with files. At the beginning of this chapter, we listed some of the things you can do with these methods.

In general, follow these three steps when working with a file:

- 1. Open the file and obtain an NSFileHandle object to reference the file in subsequent I/O operations.
- 2. Perform your I/O operations on the open file.
- 3. Close the file.

Table 16.7 summarizes some commonly used NSFileHandle methods. In this table fh is an NSFileHandle object, data is an NSData object, path is an NSString object, and offset is an unsigned long long.

| Method | Description |
|---|---|
| +(id) fileHandleForReadingAtPath: path | Opens a file for reading |
| +(id) fileHandleForWritingAtPath: path | Opens a file for writing |
| +(id) fileHandleForUpdatingAtPath: path | Opens a file for updating (reading and writing) |
| -(NSData *) availableData | Returns data available for reading from a device or channel |
| -(NSData *) readDataToEndOfFile | Reads the remaining data up to the end of the file (UINT_MAX bytes max) |
| -(NSData *) readDataOfLength: (NSUInteger) bytes | Reads a specified number of bytes from the file |
| -(void) writeData: data | Writes data to the file |
| -(unsigned long long) offsetInFile | Obtains the current file offset |
| -(void) seekToFileOffset: offset | Sets the current file offset |
| -(unsigned long long) seekToEndOfFile | Positions the current file offset at the end of the file |
| -(void) truncateFileAtOffset: offset | Sets the file size to offset bytes (pad if needed) |
| -(void) closeFile | Closes the file |

## Table 16.7 Common NSFileHandle Methods

Not shown here are methods for obtaining NSFileHandles for standard input, standard output, standard error, and the null device. These are of the form fileHandleWithDevice, where Device can be StandardInput, StandardOutput, StandardError, or NullDevice. Also not shown here are methods for reading and writing data in the background (that is, asynchronously).

Note that the NSFileHandle class does not provide for the creation of files. That has to be done with NSFileManager methods, as already described. So, both fileHandleForWritingAtPath: and fileHandleForUpdatingAtPath: assume the file exists and return nil if it doesn't. In both cases, the file offset is set to the beginning of the file, so writing (or reading for update mode) begins at the start of the file. Also, if you're used to programming under UNIX, you know that opening a file for writing does not truncate the file. You have to do that yourself if that's your intention.

Program 16.7 opens the original testfile file you created at the start of this chapter, reads in its contents, and copies it to a file called testout.

```
// Some basic file handle operations
// Assumes the existence of a file called "testfile"
// in the current working directory

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSFileHandle     *inFile, *outFile;
        NSData           *buffer;

        // Open the file testfile for reading

        inFile = [NSFileHandle fileHandleForReadingAtPath: @"testfile"];

        if (inFile == nil) {
            NSLog (@"Open of testfile for reading failed");
            return 1;
        }

        // Create the output file first if necessary

        [[NSFileManager defaultManager] createFileAtPath: @"testout"
                                         contents: nil attributes: nil];

        // Now open outfile for writing

        outFile = [NSFileHandle fileHandleForWritingAtPath: @"testout"];

        if (outFile == nil) {
            NSLog (@"Open of testout for writing failed");
            return 2;
        }

        // Truncate the output file since it may contain data

        [outFile truncateFileAtOffset: 0];

        // Read the data from inFile and write it to outFile

        buffer = [inFile readDataToEndOfFile];

        [outFile writeData: buffer];

        // Close the two files

        [inFile closeFile];
        [outFile closeFile];

        // Verify the file's contents

        NSLog (@"%@", [NSString stringWithContentsOfFile: @"testout"
                                  encoding: NSUTF8StringEncoding error: NULL]);
    }

    return 0;
}
```

## Program 16.7 Output

Click here to view code image

```
This is a test file with some data in it.
Here's another line of data.
And a third.
```

The method readDataToEndOfFile: reads up to UINT_MAX bytes of data at a time, which is defined in <limits.h> and equal to 0xFFFFFFFF. This will be large enough for any application you'll have to write. You can also break up the operation to perform smaller-sized reads and writes. You can even set up a loop to transfer a buffer full of bytes between the files at a time, using the readDataOfLength: method. Your buffer size might be 8,192 (8KB) or 131,072 (128KB) bytes, for example. A power of 2 is normally used because the underlying operating system typically performs its I/O operations in chunks of data of such sizes. You might want to experiment with different values on your system to see what works best.

If a read method reaches the end of the file without reading any data, it returns an empty NSData object (that is, a buffer with no bytes in it). You can apply the length method to the buffer and test for equality with zero to see whether any data remains to be read from the file.

If you open a file for updating, the file offset is set to the beginning of the file. You can change that offset by seeking within a file and then perform your read or write operations on the file. So, to seek to the 10th byte in a file whose handle is databaseHandle, you can write the following message expression:

Click here to view code image

```
[databaseHandle seekToFileOffset: 10];
```

Relative file positioning is done by obtaining the current file offset and then adding to or subtracting from it. So, to skip over the next 128 bytes in the file, write the following:

Click here to view code image

```
[databaseHandle seekToFileOffset:
    [databaseHandle offsetInFile] + 128];
```

And to move back the equivalent of five integers in the file, write this:

Click here to view code image

```
[databaseHandle seekToFileOffset:
    [databaseHandle offsetInFile] - 5 * sizeof (int)];
```

Program 16.8 appends the contents of one file to another. It does this by opening the second file for writing, seeking to the end of the file, and then writing the contents of the first file to the second.

## Program 16.8

Click here to view code image

```
// Append the file "fileA" to the end of "fileB"
```

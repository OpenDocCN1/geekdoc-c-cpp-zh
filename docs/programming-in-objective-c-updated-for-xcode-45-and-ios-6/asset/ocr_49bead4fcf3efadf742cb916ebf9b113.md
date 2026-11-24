# Table 16.6 Common NSFileHandle Methods

| Method | Description |
| --- | --- |
| -(NSData *) readDataToEndOfFile | Reads the remaining data up to the end of the file (UINT_MAX) bytes max |
| -(NSData *) readDataOfLength: (NSUInteger) bytes | Reads a specified number of bytes from the file |
| -(void) writeData: data | Writes data to the file |
| -(unsigned long long) offsetInFile | Obtains the current file offset |
| -(void) seekToFileOffset: offset | Sets the current file offset |
| -(void) seekToEndOfFile | Positions the current file offset at the end of the file |
| -(void) truncateFileAtOffset: offset | Sets the file size to offset bytes (pad if needed) |
| -(void) closeFile | Closes the file |

Not shown here are methods for obtaining NSFileHandles for standard input, standard output, standard error, and the null device. These are of the form fileHandleWithDevice:, where Device can be StandardInput, StandardOutput, StandardError, or NullDevice.

Also not shown here are methods for reading and writing data in the background, that is, asynchronously.

You should note that the fileHandle class does not provide for the creation of files. That has to be done with fileManager methods, as we’ve already described. So, both fileHandleForWritingAtPath:, and fileHandleForUpdatingAtPath: assume the file exists and return nil if it doesn’t. In both cases, the file offset is set to the beginning of the file, so writing (or reading for update mode) begins at the start of the file. Also, if you’re used to programming under UNIX, you should note that opening a file for writing does not truncate the file. You have to do yourself if that’s your intention.

Program 16.7 opens the original testfile you created at the start of this chapter, reads in its contents, and copies it to a file called testout.

# Program 16.7

```
// Some basic file handle operations
// Assumes the existence of a file called "testfile"
// in the current working directory

#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>
#import <Foundation/NSFileHandle.h>
#import <Foundation/NSFileManager.h>
```
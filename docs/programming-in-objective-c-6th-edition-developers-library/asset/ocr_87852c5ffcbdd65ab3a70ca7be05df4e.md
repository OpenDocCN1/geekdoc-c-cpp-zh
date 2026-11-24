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

# Table 16.7 Common NSFileHandle Methods

Not shown here are methods for obtaining NSFileHandles for standard input, standard output, standard error, and the null device. These are of the form fileHandleWithDevice, where Device can be StandardInput, StandardOutput, StandardError, or NullDevice. Also not shown here are methods for reading and writing data in the background (that is, asynchronously).

Note that the NSFileHandle class does not provide for the creation of files. That has to be done with NSFileManager methods, as already described. So, both fileHandleForWritingAtPath: and fileHandleForUpdatingAtPath: assume the file exists and return nil if it doesn't. In both cases, the file offset is set to the beginning of the file, so writing (or reading for update mode) begins at the start of the file. Also, if you're used to programming under UNIX, you know that opening a file for writing does not truncate the file. You have to do that yourself if that's your intention.

Program 16.7 opens the original testfile file you created at the start of this chapter, reads in its contents, and copies it to a file called testout.
# Basic File Operations: NSFileHandle 401

```
#import <Foundation/NSFileHandle.h>.
#import <Foundation/NSFileManager.h>.
#import <Foundation/NSAutoreleasePool.h>.
#import <Foundation/NSData.h>.
int main (int argc, char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSFileHandle
        *inFile,
        *outFile;
    NSData
        *buffer;
// Open the file fileA for reading
inFile = [NSFileHandle fileHandleForReadingAtPath: @"fileA"];
if (inFile == nil) {
    NSLog (@"Open of fileA for reading failed");
    return 1;
}
// Open the file fileB for updating
outFile = [NSFileHandle fileHandleForWritingAtPath: @"fileB"];
if (outFile == nil) {
    NSLog (@"Open of fileB for writing failed");
    return 2;
}
// Seek to the end of outFile
[outFile seekToEndOfFile];
// Read inFile and write its contents to outFile
buffer = [inFile readDataToEndOfFile];
[outFile writeData: buffer];
// Close the two files
[inFile closeFile];
[outFile closeFile];
[pool drain];
return 0;
}
```

Contents of FileA before running Program 16.8
This is line 1 in the first file.
This is line 2 in the first file.
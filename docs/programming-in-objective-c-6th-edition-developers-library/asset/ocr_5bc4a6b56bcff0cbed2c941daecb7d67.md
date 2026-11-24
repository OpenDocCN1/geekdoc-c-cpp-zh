```
// Some basic file handle operations
// Assumes the existence of a file called "testfile"
// in the current working directory

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
  @autoreleasepool {
    NSFileHandle   *inFile, *outFile;
    NSData         *buffer;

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
  }
}
```
storage areas. We introduce methods from this class in this chapter and in succeeding chapters as well.

Program 16.2 shows how easily you can read the contents of a file into a buffer in memory.

The program reads the contents of your file newfile2 and writes it to a new file called newfile3. In a sense, it implements a file copy operation, although not in as straightforward a fashion as the copyItemAtPath:toPath:error: method.

# Program 16.2

Click here to view code image

```
// Make a copy of a file
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSFileManager    *fm;
        NSData           *fileData;

        fm = [NSFileManager defaultManager];

        // Read the file newfile2

        fileData = [fm contentsAtPath: @"newfile2"];

        if (fileData == nil) {
            NSLog (@"File read failed!");
            return 1;
        }

        // Write the data to newfile3

        if ([fm createFileAtPath: @"newfile3" contents: fileData
                        attributes: nil] == NO) {
            NSLog (@"Couldn't create the copy!");
            return 2;
        }

        NSLog (@"File copy was successful!");

        return 0;
    }
}
```

# Program 16.2 Output

File copy was successful!

The contentsAtPath: method simply takes a pathname and reads the contents of the specified file into a storage area that it creates, returning the storage area object as the result or nil if the read fails (for example, if the file doesn't exist or can't be read by you).

The createFileAtPath:contents:attributes: method creates a file with the specified
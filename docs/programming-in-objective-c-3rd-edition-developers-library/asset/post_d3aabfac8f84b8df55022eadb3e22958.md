
```objective-c
NSLog(@"Files are Not Equal!");
    return 3;
}

// Now let's rename the copy

if ([fm moveItemAtPath: @"newfile" toPath: @"newfile2"
    error: NULL] == NO) {
    NSLog(@"Rename Failed");
    return 4;
}

// get the size of the newfile2

if ((attr = [fm attributesOfItemAtPath: @"newfile2" error: NULL])
    == nil) {
    NSLog(@"Couldn't get file attributes");
    return 5;
}

NSLog(@"File size is %llu bytes",
    [(attr objectForKey: NSFileSize) unsignedLongLongValue]);

// And finally, let's delete the original file

if ([fm removeItemAtPath: fname error: NULL] == NO) {
    NSLog(@"File removal failed");
    return 6;
}

NSLog(@"All operations were successful");

// Display the contents of the newly-created file
NSLog(@"%@", (NSString stringWithContentsOfFile:
    @"newfile2" encoding:NSUTF8StringEncoding error:NULL));

    [pool drain];
    return 0;
}
```

## Program 16.1 Output

File size is 84 bytes
All operations were successful!

This is a test file with some data in it.
Here's another line of data.
And a third.

The program first tests whether testfile exists. If it does, it makes a copy of it and then tests the two files for equality. Experienced UNIX users should note that you can't move or copy a file into a directory simply by specifying the destination directory for the copyItemAtPath:toPath:error: and moveItemAtPath:toPath:error: methods; the filename within that directory must be explicitly specified.

> Note
> You can create testfile with Xcode by selecting File, New, New File.... In the left pane that appears, highlight Other, and then select Empty in the right pane. Enter testfile as the name of the file and be sure to create it in the same directory as your executable file. If you have trouble locating the directory, use the currentDirectoryPath: method as described later in this section.

The moveItemAtPath:toPath: method can be used to move a file from one directory to another. (It can also be used to move entire directories.) If the two paths reference files in the same directory (as in our example), the effect is to simply rename the file. So, in Program 16.1, you use this method to rename the file newfile to newfile2.

As noted in Table 16.1, when performing copying, renaming, or moving operations, the destination file cannot already exist. If it does, the operation will fail.

The size of newfile2 is determined by using the attributesOfItemAtPath:error: method. You test to make sure a non-nil dictionary is returned and then use the NSDictionary method objectForKey: to get the file’s size from the dictionary using the key NSFileSize. The integer value from the dictionary is then displayed.

The program uses the removeItemAtPath:error: method to remove your original file testfile.

Finally, NSString’s stringWithContentsOfFile:encoding:error: method is used to read the contents of the file newfile2 into a string object, which is then passed as an argument to NSLog to be displayed. The encoding argument specifies how the character data in the file is represented. The choices to use for this argument are defined in the header file NSString.h. NSUTF8StringEncoding can be used to specify a file containing normal UTF8 ASCII characters.

Each of the file operations is tested for success in Program 16.1. If any fails, an error is logged using NSLog, and the program exits by returning a nonzero exit status. Each nonzero value, which by convention indicates program failure, is unique based on the type of error. If you write command-line tools, this is a useful technique because another program can test the return value, such as from within a shell script.

## Working with the NSData Class

When working with files, you frequently need to read data into a temporary storage area, often called a buffer. When collecting data for subsequent output to a file, a storage area is also often used. Foundation’s NSData class provides an easy way to set up a buffer, read the contents of the file into it, or write the contents of a buffer out to a file. And just in case you’re wondering, for a 32-bit application, an NSData buffer can store up to 2GB. For a 64-bit application, it can hold up to 2EB (that’s exabytes) or 8 billion gigabytes of data! As you would expect, you can define either immutable (NSData) or mutable (NSMutableData) storage areas. We introduce methods from this class in this chapter and in succeeding chapters as well.

Program 16.2 shows how easily you can read the contents of a file into a buffer in memory.

The program reads the contents of your file newfile2 and writes it to a new file called newfile3. In a sense, it implements a file copy operation, although not as straightforward a fashion as the copyItemAtPath:toPath:error: method.

## Program 16.2

```
// Make a copy of a file
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSFileManager *fm;
    NSData *fileData;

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
        NSLog (@"Couldn't create the file!");
        return 2;
    }

    NSLog (@"File copy was successful!");

    [pool drain];
    return 0;
}
```

## Program 16.2 Output

File copy was successful!

The contentsAtPath: method simply takes a pathname and reads the contents of the specified file into a storage area that it creates, returning the storage area as the result or nil if the read fails (for example, if the file doesn't exist or can't be read by you).

The createFileAtPath:contents:attributes: method creates a file with the specified attributes (or uses the default if nil is supplied for the attributes argument). The contents of the specified NSData object are then written to the file. In our example, this data area contains the contents of the previously read file.

## Working with Directories

Table 16.2 summarizes some of the methods provided by NSFileManager for working with directories. Many of these methods are the same as those for ordinary files, as listed in Table 16.1.

| Method | Description |
|---|---|
| -(NSString *) currentDirectoryPath | Gets the current directory |
| -(BOOL) changeCurrentDirectoryPath: path | Changes the current directory |
| -(BOOL) copyItemAtPath: from toPath: to error: err | Copies a directory structure (to cannot previously exist) |
| -(BOOL) createDirectoryAtPath: path withIntermediateDirectories: (BOOL) flag attributes: attr | Creates a new directory |
| -(BOOL) fileExistsAtPath: path isDirectory: (BOOL *) flag | Tests whether the file exists and is a directory (YES/NO result is stored in flag) |
| -(NSArray *) contentsOfDirectoryAtPath: path error: err | Lists the contents of the directory |
| -(NSDirectoryEnumerator *) enumeratorAtPath: path | Enumerates the contents of the directory |
| -(BOOL) removeItemAtPath: path error: err | Deletes an empty directory |
| -(BOOL) moveItemAtPath: from toPath: to error: err | Renames or moves a directory (to cannot previously exist) |

Program 16.3 shows basic operations with directories.

## Program 16.3

```
// Some basic directory operations

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSString *dirName = @"testdir";
    NSString *path;
    NSFileManager *fm;

    // Need to create an instance of the file manager

    fm = [NSFileManager defaultManager];

    // Get current directory

    path = [fm currentDirectoryPath];
    NSLog(@"Current directory path is %@", path);

    // Create a new directory
    if ([fm createDirectoryAtPath: dirName withIntermediateDirectories: YES
        attributes: nil error: NULL] == NO) {
        NSLog(@"Couldn't create directory!");
        return 1;
    }

    // Rename the new directory
    if ([fm moveItemAtPath: dirName toPath: @"newdir" error: NULL] == NO) {
        NSLog(@"Directory rename failed!");
        return 2;
    }

    // Change directory into the new directory
    if ([fm changeCurrentDirectoryPath: @"newdir"] == NO) {
        NSLog(@"Change directory failed!");
        return 3;
    }

    // Now get and display current working directory
    path = [fm currentDirectoryPath];
    NSLog(@"Current directory path is %@", path);
    NSLog(@"All operations were successful!");

    [pool drain];
    return 0;
}
```

## Program 16.3 Output

```
Current directory path is /Users/stevekochan/progs/ch16
Current directory path is /Users/stevekochan/progs/ch16/newdir
All operations were successful!
```

Program 16.3 is relatively self-explanatory. The current directory path is first obtained for informative purposes.

> **Note**
> 
> The output shows what I got for my current directory when I ran the program using Terminal. If I run this program with Xcode, I get this as my current directory: /Users/steve_kocham/Library/Developer/Xcode/DerivedData/Prog2-g2noljiycneopiodwzdyraqbybiza/Build/Products/Debug. Your current directory path will be different than mine and that shown in the

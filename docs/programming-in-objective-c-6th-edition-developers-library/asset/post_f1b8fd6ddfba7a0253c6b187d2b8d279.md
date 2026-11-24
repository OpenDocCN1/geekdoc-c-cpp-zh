
set1:
{ 3 10 1 5 }
set2:
{ 100 3 -5 5 }
set1 is not equal to set2
set1 contains 10
set2 does not contain 10
set1 after adding 4 and removing 10:
{ 3 1 5 4 }
set1 intersect set2:
{ 3 5 }
set1 union set3:
{ 12 3 5 200 }

```objective-c
-(AddressCard *) lookup: (NSString *) theName
{
    NSUInteger result = [book indexOfObjectPassingTest:
    ^ (id obj, NSUInteger idx, BOOL *stop)
    {
        if ([[obj name] caseInsensitiveCompare: theName] == NSOrderedSame) {
            return YES;
        }
        else
            return NO; // keep looking
    } ];

// See if we found a match
if (result != NSNotFound) // there should only be one element
    return book[result];
else
    return nil;
}
```

```objective-c
- (NSIndexSet *) lookupAll: (NSString *) theName
{
    NSIndexSet *result = [book indexesOfObjectsPassingTest:
        ^(id obj, NSUInteger idx, BOOL *stop)
        {
            if ([[obj name] caseInsensitiveCompare: theName] == NSOrderedSame)
                return YES; // found a match, keep going
            else
                return NO; // keep looking
        } ];

    // Return the result

    return result;
}
```

```objective-c
- (unsigned long) elapsedDays: (NSDate *) theDate;
```

```objective-c
- (BOOL) removeName: (NSString *) theName;
```

```objective-c
NSFileManager *fm;
...
fm = [NSFileManager defaultManager];
```

```objective-c
[fm removeItemAtPath: @"todolist" error: NULL];
```

```objective-c
if ([fm removeItemAtPath:@"/todolist" error: NULL] == NO) {
NSLog (@"Couldn't remove file todolist");
return 1;
}
```

This is a test file with some data in it.
Here's another line of data.
And a third.

```objective-c
// Basic File operations
// Assumes the existence of a file called "testfile"
// in the current directory

#import <Foundation/Foundation.h>

int main (int argc, const char * argv[]) {
    @autoreleasepool {
        NSString    *fName = @"testfile";
        NSFileManager   *fm;
        NSDictionary    *attr;

        // Need to create an instance of the file manager

        fm = [NSFileManager defaultManager];

        // Let's make sure our test file exists first

        if ( [fm fileExistsAtPath: fName] == NO ) {
            NSLog(@"File doesn't exist!");
            return 1;
        }

        //now let's make a copy

        if ( [fm copyItemAtPath: fName toPath: @"newfile" error: NULL] == NO ) {
            NSLog(@"File Copy failed!");
            return 2;
        }

        // Now let's test to see if the two files are equal

        if ( [fm contentsEqualAtPath: fName andPath: @"newfile"] == NO ) {
            NSLog(@"Files are Not Equal!");
            return 3;
        }

        // Now let's rename the copy

        if ( [fm moveItemAtPath: @"newfile" toPath: @"newfile2"
            error: NULL] == NO ) {
            NSLog(@"File rename Failed");
            return 4;
        }

        // get the size of the newfile2

        if ((attr = [fm attributesOfItemAtPath: @"newfile2" error: NULL])
        == nil) {
            NSLog(@"Couldn't get file attributes!");
            return 5;
        }

        NSLog(@"File size is %llu bytes",
            [[attr objectForKey: NSFileSize] unsignedLongLongValue]);

        // And finally, let's delete the original file

        if ([fm removeItemAtPath: fName error: NULL] == NO) {
            NSLog(@"file removal failed");
            return 6;
        }

        NSLog(@"All operations were successful");

        // Display the contents of the newly created file

        NSLog(@"%@", [NSString stringWithContentsOfFile:
            @"newfile2" encoding:NSUTF8StringEncoding error:NULL]);

        return 0;
    }
}
```

File size is 84 bytes
All operations were successful!

This is a test file with some data in it.
Here's another line of data.
And a third.

```objective-c
// Make a copy of a file
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSFileManager   *fm;
        NSData          *fileData;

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
    }
    return 0;
}
```

```objective-c
// Some basic directory operations

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString     *dirName = @"testdir";
        NSString     *path;
        NSFileManager *fm;

        // Need to create an instance of the file manager
        fm = [NSFileManager defaultManager];

        // Get current directory
        path = [fm currentDirectoryPath];
        NSLog (@"Current directory path is %@", path);

        // Create a new directory
        if ([fm createDirectoryAtPath: dirName withIntermediateDirectories: YES
                    attributes: nil error: NULL] == NO) {
            NSLog (@"Couldn't create directory!");
            return 1;
        }

        // Rename the new directory
        if ([fm moveItemAtPath: dirName toPath: @"newdir" error: NULL] == NO) {
            NSLog (@"Directory rename failed!");
            return 2;
        }
    }
}
```

```objective-c
// Change directory into the new directory

if ([fm changeCurrentDirectoryPath: @"newdir"] == NO) {
    NSLog (@"Change directory failed!");
    return 3;
}

// Now get and display current working directory

path = [fm currentDirectoryPath];
NSLog (@"Current directory path is %@", path);

NSLog (@"All operations were successful!");
}
return 0;
}
```

Current directory path is /Users/stevekochan/progs/ch16
Current directory path is /Users/stevekochan/progs/ch16/newdir
All operations were successful!

```objective-c
// Enumerate the contents of a directory

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString    *path;
        NSFileManager   *fm;
        NSDirectoryEnumerator *dirEnum;
        NSArray     *dirArray;

        // Need to create an instance of the file manager
        fm = [NSFileManager defaultManager];

        // Get current working directory path
        path = [fm currentDirectoryPath];

        // Enumerate the directory
        dirEnum = [fm enumeratorAtPath: path];

        NSLog (@"Contents of %@", path);

        while ( (path = [dirEnum nextObject]) != nil)
            NSLog (@"%@", path);

        // Another way to enumerate a directory
        dirArray = [fm contentsOfDirectoryAtPath:
                    [fm currentDirectoryPath] error: NULL];
        NSLog (@"Contents using contentsOfDirectoryAtPath:error:");

        for ( path in dirArray )
            NSLog (@"%@", path);
    }
    return 0;
}
```

Contents of /Users/stevekochan/mysrc/ch16:
a.out
dir1.m
dir2.m
file1.m
newdir
newdir/file1.m
newdir/output
path1.m
testfile

Contents using contentsOfDirectoryAtPath:error:
a.out
dir1.m
dir2.m
file1.m
newdir
path1.m
testfile

```objective-c
dirEnum = [fm enumeratorAtPath: path];

NSLog (@"Contents of %@", path);
while ((path = [dirEnum nextObject]) != nil)
    NSLog (@"%@", path);
```

```objective-c
while ((path = [dirEnum nextObject]) != nil) {
    NSLog (@"%@", path)
}

[fm fileExistsAtPath: path isDirectory: &flag];
if (flag == YES)
    [dirEnum skipDescendents];
}
```

```objective-c
// Some basic path operations

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString            *fName = @"path.m";
        NSFileManager       *fm;
        NSString            *path, *tempdir, *extension, *homedir, *fullpath;
        
        NSArray             *components;
        
        fm = [NSFileManager defaultManager];
        
        // Get the temporary working directory
        
        tempdir = NSTemporaryDirectory ();
        
        NSLog (@"Temporary Directory is %@", tempdir);
        
        // Extract the base directory from current directory
        
        path = [fm currentDirectoryPath];
        NSLog (@"Base dir is %@", [path lastPathComponent]);
        
        // Create a full path to the file fName in current directory
        
        fullpath = [path stringByAppendingPathComponent: fName];
        NSLog (@"fullpath to %@ is %@", fName, fullpath);
        
        // Get the filename extension
        
        extension = [fullpath pathExtension];
    }
}
```

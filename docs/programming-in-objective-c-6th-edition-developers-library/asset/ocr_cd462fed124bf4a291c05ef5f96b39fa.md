```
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
```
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
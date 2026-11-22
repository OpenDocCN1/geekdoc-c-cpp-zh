A function does not typically return an NSError object; instead, it returns the expected result if it succeeds and nil otherwise. Always use the function’s return value to discover problems; never use the existence or absence of an NSError object to determine whether an operation was successful. Error objects are intended to describe a possible error, not indicate if one happened.

First, we create a file path to ~/Desktop/SomeContent.txt. Then, we construct an NSError reference and provide it to the stringWithContentsOfFile:encoding:error: method to record any issues when loading the file. We’ve sent a reference to the ‘error pointer’, which indicates that the function is asking for a pointer to a pointer (i.e., a double pointer). This allows the method to supply the variable with its content. Finally, we examine the return value (rather than the existence of the error variable) to determine if stringWithContentsOfFile:encoding:error: succeeded or failed. If it does, we may work with the content variable’s value; otherwise, we utilize the error variable to show information about what went wrong.

```
#import <Foundation/Foundation.h>

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        // Generate desired file path.
        NSString *filename = @"SomeContent.txt";
        NSArray *paths =
        NSSearchPathForDirectoriesInDomains(
        NSUserDomainMask, YES
        );
        NSString *desktopDir = [paths
        objectAtIndex:0];
        NSString *path = [desktopDir
        stringByAppendingPathCompo
nt:filename];
        // Try to load the file.
        NSError *error;
        NSString *content = [NSString
        stringWithContentsOfFile:path
        encoding:NSUTF8StringEncoding
        error:&error];
    }
}
```
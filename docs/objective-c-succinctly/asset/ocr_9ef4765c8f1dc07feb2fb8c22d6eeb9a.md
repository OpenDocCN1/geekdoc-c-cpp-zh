application. Apple suggests that domains take the form of
com.<company>.<project>.ErrorDomain.

# Capturing Errors

There are no dedicated language constructs for handling NSError instances (though several
built-in classes are designed to handle them). They are designed to be used in conjunction with
specially designed functions that return an object when they succeed and nil when they fail.
The general procedure for capturing errors is as follows:

+   1. Declare an NSError variable. You don't need to allocate or initialize it.
+   
+   2. Pass that variable as a double pointer to a function that *may* result in an error. If anything
+   goes wrong, the function will use this reference to record information about the error.
+   
+   3. Check the return value of that function for success or failure. If the operation failed, you
+   can use NSError to handle the error yourself or display it to the user.

As you can see, a function doesn't typically *return* an NSError object—it returns whatever value
it's supposed to if it succeeds, otherwise it returns nil. You should always use the return value
of a function to detect errors—never use the presence or absence of an NSError object to
check if an action succeeded. Error objects are only supposed to describe a potential error, not
tell you if one occurred.

The following example demonstrates a realistic use case for NSError. It uses a file-loading
method of NSString, which is actually outside the scope of the book. The iOS Succinctly book
covers file management in depth, but for now, let's just focus on the error-handling capabilities
of Objective-C.

First, we generate a file path pointing to ~/Desktop/SomeContent.txt. Then, we create an
NSError reference and pass it to the stringWithContentsOfFile:encoding:error: method
to capture information about any errors that occur while loading the file. Note that we're passing
a reference to the *error pointer, which means the method is requesting a pointer to a pointer
(i.e. a double pointer). This makes it possible for the method to populate the variable with its
own content. Finally, we check the *return value* (not the existence of the error variable) to see
if stringWithContentsOfFile:encoding:error: succeeded or not. If it did, it's safe to work
with the value stored in the content variable; otherwise, we use the error variable to display
information about what went wrong.

```
#import <Foundation/Foundation.h>
int main(int argc, const char * argv[]) {
@autoreleasepool {
// Generate the desired file path.
NSString *filename = @"SomeContent.txt";
NSArray *paths = NSSearchPathForDirectoriesInDomains(
NSDesktopDirectory, NSUserDomainMask, YES
);
NSString *desktopDir = [paths objectAtIndex:0];
NSString *path = [desktopDir
stringByAppendingPathComponent:filename];
```
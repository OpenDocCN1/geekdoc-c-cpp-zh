
The following example creates a function for generating random integers between a defined interval. The function throws a custom error if the caller supplies an improper interval.

```
#import <Foundation/Foundation.h>

int generateRandomInteger(int minimum, int maximum) {
    if (minimum >= maximum) {
        // Create exception.
        NSException *exception = [NSException
exceptionWithName:@"RandomNumberIntervalException"
               reason:@"*** generateRandomInteger(): "
"maximum parameter not greater than minimum parameter"
               userInfo:nil];
        // Throw exception.
        @throw exception;
    }
    // Return a random integer.
    return arc4random_uniform((maximum - minimum) + 1) + minimum;
}

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        int result = 0;
        @try {
            result = generateRandomInteger(0, 10);
        }
        @catch (NSException *exception) {
            NSLog(@"Problem!!! Caught exception: %@", [exception name]);
        }
        NSLog(@"The Random Number is: %i", result);
    }
    return 0;
}
```

This code will not throw an error since it supplies a valid interval (0, 10) to generateRandomInteger(). Change the interval to something like (0, -10), and we'll see the @catch() block in action. When the framework receives exceptions, this is what happens beneath the hood (e.g., the NSRangeException raised by NSArray).

We may also re-throw exceptions that you've already caught. This is handy if we want to be notified when an exception occurs but do not want to handle it ourselves. We may easily omit the argument to the @throw directive as a convenience:

```
@try {
    result = generateRandomInteger(0, -10);
}
@catch (NSException *exception) {
    NSLog(@"Problem! Caught exception: %@", [exception name]);
}

// Re-throw current exception.
@throw
}
```

The caught exception is then sent up to the next-highest handler, which in this case is the top-level exception handler. This should show the output of our @catch() block and the standard Terminating program due to an uncaught exception ... message, followed by an abrupt shutdown.

The @throw directive isn't restricted to NSException objects; it may throw anything. Instead of a standard exception, the following example throws an NSNumber object. Also, observe how we may target distinct objects by following the @try block with numerous @catch() statements:

```
#import <Foundation/Foundation.h>
int generateRandomInteger(int minimum, int maximum) {
    if (minimum >= maximum) {
    // Generate number using the "default"
    interval.
    NSNumber *guess = [NSNumber
    numberWithInt:generateRandomInteger(0, 10)];
```
// Throw number.
@throw guess;
}
// Return random integer.
return arc4random_uniform((maximum - minimum) + 1) + minimum;
}

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        int result = 0;
        @try {
            result = generateRandomInteger(30, 10);
        }
        @catch (NSNumber *guess) {
            NSLog(@"Warning: Used default interval");
            result = [guess intValue];
        }
        @catch (NSException *exception) {
            NSLog(@"Problem! Caught exception: %@", [exception name]);
        }

        NSLog(@"The Random Number: %i", result);
    }
    return 0;
}
```

The generateRandomInteger() attempts to create a new integer between specified “default” boundaries rather than producing an NSException object. The example demonstrates how to use @throw with various objects, but it isn’t the ideal application architecture, nor is it the most efficient use of Objective-C exception-handling facilities. If we truly want to use the thrown value, as the preceding code does, we would be better served with a simple conditional check using NSError, as detailed in the next section.

Furthermore, several of Apple’s core frameworks anticipate an NSException object to be thrown, so use caution when integrating with the standard libraries.

## ERROR HANDLING

Errors are intended to be an efficient and easy method to determine if an activity was successful or not, while exceptions are intended to alert programmers when something has gone wrong. In contrast to exceptions, errors are intended to be utilized in routine control flow statements.

## THE NSError CLASS

The only similarity between errors and exceptions is that they are both implemented as objects: the NSError class incorporates all information required to indicate errors:

- code – An NSInteger that provides a unique identification for the error.
- Domain – An instance of NSString that defines the error’s domain (described in more detail in the next section).
- userInfo – An instance of NSDictionary containing application-specific data about the problem. This is used far more often than the userInfo dictionary of NSException.

In addition to these essential characteristics, NSError contains many variables that help in displaying and processing errors. These are all shortcuts into the userInfo dictionary given in the preceding list.

- localizedDescription – An NSString holding the error’s whole explanation, often including the failure’s cause. Typically, this figure is shown to the user via an alert panel.
- localizedFailureReason – An NSString offering an independent explanation of the error’s cause. This is only used by customers that want to separate the error’s cause from its entire explanation.
- recoverySuggestion – An NSString provides the user with instructions on how to recover from the mistake.
- localizedRecoveryOptions – An NSArray of titles for the error dialog’s buttons. A single OK button to dismiss the warning is presented if this array is empty.

- helpAnchor – An NSString to show when the Help anchor button is pressed in an alert panel.

Similar to NSException, the initWithDomain:code:userInfo function may be used to initialize NSError objects with specific data.

## ERROR DOMAINS

An error domain is essentially a namespace for error codes. Codes must be distinct within a single domain, although they may overlap with codes from different domains. In addition to avoiding code clashes, domains give information about the source of an issue. NSMachErrorDomain, NSOSIXErrorDomain, NSOSStatusErrorDomain, and NSCocoaErrorDomain are the four primary built-in error domains. The NSCocoaErrorDomain includes error codes for most of Apple's standard Objective-C frameworks; however, some frameworks define their own errors (e.g., NSXMLParserErrorDomain).

If we need to generate new error codes for your libraries and Apps, we should always add them to your error domain; you should never expand any predefined error domains. Creating our domain is a simple endeavor. Because domains are just strings, we need to specify a string constant that does not clash with any of the application's other error domains. Apple recommends that domains use the form of com.<company>.<project>.ErrorDomain.

## DETECTING ERRORS

There are no language constructs devoted to handling NSError objects (though several built-in classes are designed to handle them). They are intended for use with functions that return an object when successful and nil when unsuccessful. Following is the standard approach for capturing errors:

- Declare a variable named NSError. It does not need allocation or initialization.
- Pass this variable as a double pointer to a potentially error-prone function. If anything goes wrong, the function will utilize this reference to log error-related information.
- Check the function's return value for success or failure. If the action was unsuccessful, we may use NSError to handle or show the problem.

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
        stringByAppendingPathComponent:filename];
        // Try to load the file.
        NSError *error;
        NSString *content = [NSString
        stringWithContentsOfFile:path
        encoding:NSUTF8StringEncoding
        error:&error];
    }
}
```

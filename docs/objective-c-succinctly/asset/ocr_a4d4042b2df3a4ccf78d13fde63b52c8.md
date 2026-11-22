```
NSLog(@"%@", [crew objectAtIndex:10]);
}
return 0;
}
```

When it encounters an uncaught exception, Xcode halts the program and points you to the line that caused the problem.

![](bbox=[0.132, 0.252, 0.872, 0.292])

Next, we'll learn how to catch exceptions and prevent the program from terminating.

# Catching Exceptions

To handle an exception, any code that may result in an exception should be placed in a @try block. Then, you can catch specific exceptions using the @catch() directive. If you need to execute any housekeeping code, you can optionally place it in a @finally block. The following example shows all three of these exception-handling directives:

```
@try {
    NSLog(@"%@", [crew objectAtIndex:10]);
}
@catch (NSException *exception) {
    NSLog(@"Caught an exception");
    // We'll just silently ignore the exception.
}
@finally {
    NSLog(@"Cleaning up");
}
```

This should output the following in your Xcode console:

```
Caught an exception!
Name: NSRangeException
Reason: *** -[__NSArrayI objectAtIndex:]: index 10 beyond bounds [0 .. 2]
Cleaning up
```

When the program encounters the [crew objectAtIndex:10] message, it throws an NSRangeException, which is caught in the @catch() directive. Inside of the @catch() block is where the exception is actually handled. In this case, we just display a descriptive error message, but in most cases, you'll probably want to write some code to take care of the problem.

When an exception is encountered in the @try block, the program jumps to the corresponding @catch() block, which means any code after the exception occurred won't be executed. This
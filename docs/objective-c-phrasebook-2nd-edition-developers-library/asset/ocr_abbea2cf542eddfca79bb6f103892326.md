that C++ exceptions will still not be caught in this block, so you still need an @finally block to handle cleanup if you are unwinding with a foreign exception. You can set the pointer to the autorelease pool to nil in the @catch clause to prevent it from being released twice.

# Passing Error Delegates

```
NSFileManager *fm = [NSFileManager defaultManager ];
[fm copyPath: source
toPath: destination
handler: [ErrorHandler new]];
```

From: errordelgate.m

In Common Lisp, you have the idea of resumable exceptions. These are contrasted with unwinding exceptions like those found in Objective-C, Java, C++, and so on. A resumable exception does not unwind the stack; it runs the exception-handling code and then continues.

In Objective-C there is no direct analogue, but you can achieve the result by passing an error delegate as an argument to a method. The older APIs in NSFileHandle work this way. The last argument to them is an object that is sent messages when the operation encounters a problem.

This method returns a BOOL indicating whether the operation should proceed. You can combine
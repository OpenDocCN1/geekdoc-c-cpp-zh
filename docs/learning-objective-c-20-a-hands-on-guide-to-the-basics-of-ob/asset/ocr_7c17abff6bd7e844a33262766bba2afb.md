```
NSColor *color = [NSColor redColor];
float linewidth = 2.0;

[drawInvocation setArgument:&color atIndex: 2];
[drawInvocation setArgument:&linewidth atIndex: 3];
```

To set up an invocation, NSInvocation needs to know the return type of the message being encapsulated and the types of the message's arguments. The message's selector is just a name and doesn't carry any type information, so you must obtain the type information by calling the target's methodSignatureForSelector:. This is a method that all classes inherit from NSObject. It returns an NSMethodSignature object, which is an encoded representation of the selector's return type and argument types. Finally, you pass the returned NSMethodSignature to NSInvocation's invocationWithMethodSignature: class method to create the invocation.

> **Note**
> In Listing 16.2, the call to methodSignatureForSelector: is nested inside the call to invocationWithMethodSignature: so there is no explicit NSMethodSignature variable.

Next, you set the invocation's target and selector with setTarget: and setSelector:. An NSInvocation does not retain its target or any of its arguments by default. If you are going to save an invocation for future execution, you should ask the invocation to retain its target and arguments by sending the invocation a retainArguments message. This prevents the target and arguments from being released before the invocation is invoked. The arguments for the encapsulated message are set with the setArgument:atIndex: method.

+   - You pass the address of the variable being used for the argument, not the variable itself. You can't use a value directly in setArgument:atIndex: message: [drawInvocation setArgument: 2.0 atIndex: 3]; // WRONG!
+   - If the selector has an argument that is not an object (an argument that is a primitive C type such as int or float), you may use the address of the primitive type directly. There is no need to wrap the width argument in an NSNumber object.
+   - The arguments are identified by their position in the message. Notice that indices start at 2. Indices 0 and 1 are reserved for the hidden message arguments self and _cmd. (For an explanation of a methods hidden arguments, see Chapter 5, “Messaging.”)

Now that you have created drawInvocation, you can store it or hand it off to other code. When you are ready to draw the line, you simply execute the following line of code: [drawInvocation invoke];

An invocation like the preceding one could be used as part of a display list scheme in a drawing program. Each invocation, stored in an array, encapsulates the message required
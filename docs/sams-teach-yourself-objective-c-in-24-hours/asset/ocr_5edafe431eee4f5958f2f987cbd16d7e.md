# # Create a Message Signature

As with all class methods, you invoke it from the class itself and not an instance. Here are the steps:

+   1. Create the message signature. Use the NSObject method instanceMethodSignatureForSelector for the class and method you want. If you want a message signature for myMethod in MyClass, use this code:

```
NSMethodSignature * mySignature =
[MyClass instanceMethodSignatureForSelector:@selector(myMethod:)];
```

+   2. Create the NSInvocation instance, as follows:

```
NSInvocation * myInvocation =
[NSInvocation invocationWithMethodSignature:mySignature];
```

# ## Using NSInvocation Properties

After you have your NSInvocation instance, you set its properties. You can use a newly created instance, or you can reuse an existing one if it is created for the right message signature. This is most commonly done if you want to reinvoke the invocation with a minor modification of its target or arguments or at a different time. The following sections cover the setters you use.

GO TO > Hour 16, “Managing Memory and Runtime Objects,” p. 221, for more information on memory aspects of NSInvocation.

# ## Setting the Target

You use setTarget to set the target. Here is the declaration:

```
- (void)setTarget:(id)anObject
```

Following on from the NSInvocation created in the Try It Yourself activity, if you have an instance of MyClass called myInstance, you can write:

```
[myInvocation setTarget:myInstance];
```

The corresponding getter is:

```
- (id)target
```

## Setting the Selector

You can set the selector as long as it is compatible with the message signature you used in creating the NSInvocation instance. You use setSelector; here is the declaration:

```
- (void)setSelector:(SEL)selector
```

You frequently see the same selector used here as was used in creating the message signature. That certainly ensures compatibility because they are identical, but as long as they are compatible, you are fine:

```
[myInvocation setSelector:@selector(myMethod)];
```

The corresponding getter is:

```
- (SEL)selector
```

## Setting the Arguments

The arguments for the NSInvocation instance are in a buffer. The zeroth element is the target, and the first is the selector. You use the accessors just described to access those, so you start working with element 2 of the array. Here is the declaration to set an argument:

```
- (void)setArgument:(void *)buffer atIndex:(NSUInteger)index
```

When you are setting an argument to an object, remember to pass in a pointer to it, as shown in the following line of code:

```
[myInvocation setArgument:&myObjectForArgument atIndex:2];
```

The corresponding getter is:

```
- (void)getArgument:(void *)buffer atIndex:(NSUInteger)index
```

Remember that you pass in a pointer so that to retrieve the same argument set in the previous code, you write:

```
[myInvocation getArgument:&anArray atIndex:2];
```

## Getting the Result

When you send a message in your code, you receive the result back and can assign it to a variable, or you can use it in an expression. When you are invoking a message at some time in the future, you have to retrieve the result from the invocation. Here is the getter:

```
- (void)getReturnValue:(void *)buffer
```

You have two ways of using this getter: one for objects and another one for C variables other than pointers and objects.

In the case of an object, you declare it in the code where you want to access the result just as you normally would. You then get it from the NSInvocation and pass in a pointer to your variable as in this code:

```
[myInvocation getReturnValue:&myLocallyDeclaredVariable];
```

If the result is not an object, you allocate a buffer of the right size and pass that in. You can get the size of the returned value by asking the method signature. And, because you used the method signature in creating your NSInvocation instance, you can ask that instance for the signature. Here is an example:

```
NSUInteger length = {[myInvocation methodSignature] methodReturnLength};
buffer = (void *)malloc(length);
[myInvocation getReturnValue:buffer];
```

## Invoking an NSInvocation

After you have your instance of NSInvocation and have set its target, selector, and arguments, you can invoke it with the following:

- - (void)invoke

You simply write:

```
[myInvocation invoke];
```

You can short-circuit the process by using the following:

- - (void)invokeWithTarget:(id)anObject

This means you can write:

```
[myInvocation invokeWithTarget: myInstance];
```

In this case, you need to set the selector and the arguments, but you do not need to set the target separately.

In addition to these methods, you can use the NSTimer subclass of NSObject to invoke NSInvocation instances.

## Testing Whether an Instance Can Respond to a Selector

As noted previously, the messaging structure in Objective-C is implemented in large part in the runtime. This provides a great deal of flexibility, but it also means that you can generate errors at runtime that, in other languages, would have been caught at compile time. This is not merely a matter of the error appearing at a different time. It means in most cases that the error is seen by the end user rather than by the developer.

To avoid such circumstances, you can check to see if a class can respond to a selector. Here is the declaration:

```
- (BOOL)respondsToSelector:(SEL)aSelector
```

You can write:

```
BOOL myBool = [self.myCurrencyConverter respondsToSelector:@selector (calculate)];
```

or

```
BOOL myBool = [self.myCurrencyConverter respondsToSelector: mySelector];
```

This is declared in the NSObject protocol, so it is available for all instances of all classes.

A companion class method lets you test a class:

```
+ (BOOL)instancesRespondToSelector:(SEL)aSelector
```

## Summary

Messages are at the core of Objective-C and represent one of the biggest differences between it and some other object-oriented programming languages. In this hour, you have examined how messages are constructed as well as how you can construct them yourself in code. You have also seen how you can perform and invoke them not only when you need to, but also as prepackaged messages that can be sent as the need arises.

## Q&A

**Q. How do you choose between using performSelector and using NSInvocation?**

**A.** performSelector works for messages with zero, one, or two arguments. Also, they must be of type id and must be objects.

**Q. What is the runtime?**

**A.** It is the data structures and functions that implement the runtime dynamic features of Objective-C. It is not optional, but it’s there for you and you rarely need to worry about it. It is written mostly in C and Assembler. It provides the underpinnings of Objective-C but is written in previous languages.

## Workshop

### Quiz

- 1. How do you make certain that a message you are sending is valid?
- 2. NSInvocation converts an Objective-C message to what?

### Quiz Answers

- 1. Package it in a selector and test it against the receiver with respondsToSelector.
- 2. NSInvocation converts an Objective-C message to an object.

### Activities

Explore the sample code on developer.apple.com to see how you can use selectors. Good choices are the following:

- Use any of the Xcode storyboard templates on iOS and search for the code that implements bar button items. (Often it is in viewDidLoad.) You'll see how selectors are attached to these buttons.
- Look at the MenuMadness sample code to see how selectors are attached to menu commands on OS X.

## HOUR 13

### Building on the Foundation

## What You'll Learn in This Hour

- Exploring the frameworks that extend Objective-C
- Understanding Foundation policies and paradigms
- Working with mutable classes
- Using class clusters
- Handling notifications

## Exploring the Foundation Framework

This book is about the Objective-C language; the Cocoa and Cocoa Touch frameworks are outside the scope of the book. However, the Foundation framework is relevant. The earliest guide to Objective-C, *Object Oriented Programming: An Evolutionary Approach* by Brad J. Cox (who codeveloped the language with Tom Love) was published in 1986. It describes Objective-C before the NeXT extensions and before the later extensions at Apple that culminated in OS X and iOS. The objects and methods listed in this book for the most part are still part of the language today. They were organized into collections in 1986; today they are organized into *frameworks*, a somewhat different structure, but still an organizing tool for objects.

These classes and methods are part of the language itself: Today, they are part of the Foundation framework (sometimes referred to simply as Foundation). They include the root class, `NSObject`. The `performSelector` method discussed at length in Hour 12, “Routing Messages with Selectors,” for example, is a method of `NSObject` in the Cox book. Today, it has moved from `NSObject` itself to the `NSObject` protocol, but that is a relatively minor change.

The major Cocoa and Cocoa Touch frameworks are AppKit (OS X) and UIKit (iOS). These differ from the Foundation framework in that Foundation has nothing to do with the user interface. Thus, windows, views, and controls are not found anywhere in Foundation. There are a number of other Cocoa frameworks such as Core Data, Address Book, WebKit (only public in OS X), iAd (iOS only), and Preference Panes (OS X only). These are also beyond the scope of this book.
